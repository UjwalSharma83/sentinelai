# SentinelAI — Technical Architecture

## System Overview

SentinelAI is a three-tier application: a Python/FastAPI backend, a Scikit-learn ML pipeline, and a React frontend. All tiers are containerized and deployed to AWS.

---

## Backend — FastAPI

The backend is an async Python application built with FastAPI and asyncpg. Key design decisions:

**Why FastAPI?**
- Native async support — handles WebSocket streams and REST concurrently without blocking
- Automatic OpenAPI docs generation
- Pydantic models for strict input validation (critical for a security tool)
- Python ecosystem means sharing data types directly with the ML pipeline

**Core services:**

`ThreatIngestionService` — receives raw network log batches (syslog, JSON, pcap metadata), runs them through the feature extraction pipeline, invokes the ML model, and writes threat events to PostgreSQL.

`WebSocketManager` — maintains active dashboard connections and broadcasts new threat events in real time using FastAPI's WebSocket support.

`GeoEnrichmentService` — wraps the MaxMind GeoLite2 database to add country, ASN, and risk-score metadata to attacking IPs.

`BlocklistService` — auto-blacklists IP addresses when their threat score exceeds a configurable threshold; integrates with AWS WAF via boto3.

---

## ML Pipeline — Scikit-learn

The ML layer uses a two-model ensemble:

### Model 1: Isolation Forest (Unsupervised)

Used for anomaly detection on never-before-seen traffic patterns. Isolation Forest works by randomly partitioning the feature space — anomalous points (threats) are isolated in fewer splits, producing a low anomaly score.

**Training:** Trained on 30 days of "clean" baseline traffic. No labels needed.

**Inference:** Runs on every new log batch. Produces a continuous anomaly score in [-1, 1]. Scores below -0.3 are flagged for the classifier.

### Model 2: Random Forest Classifier (Supervised)

Used to categorize flagged events into threat types: Brute Force, SQL Injection, Port Scan, Malware, DDoS, Phishing.

**Training:** Trained on a labeled dataset of 500K log events (mix of public datasets: CICIDS2017, NSL-KDD, custom synthetic).

**Features (14 total):**

| Feature | Extraction | Why It Matters |
|---------|-----------|---------------|
| bytes_per_second | Rolling 60s window | DDoS/exfil indicator |
| packet_size_variance | Standard deviation | Flood vs normal |
| port_entropy | Shannon entropy over 60s | Port scan signature |
| failed_auth_count | Event count, 5min window | Brute force |
| unique_dst_ports | Distinct ports, 60s | Horizontal scan |
| payload_entropy | Shannon on payload bytes | Encrypted malware |
| geo_risk_score | MaxMind lookup | Country-level risk |
| time_of_day_z | Z-score vs historical mean | Off-hours anomaly |
| src_ip_frequency | Requests/min from source | Rate abuse |
| protocol_anomaly | Boolean: expected protocol? | Protocol tunneling |
| ttl_variation | TTL delta vs baseline | Spoofing indicator |
| syn_ack_ratio | SYN without ACK ratio | SYN flood |
| dns_query_frequency | DNS requests/min | DNS tunneling |
| user_agent_entropy | UA string entropy | Scanner tools |

---

## Database — PostgreSQL

Single PostgreSQL 16 instance with the following key tables:

```sql
-- Core events table (partitioned by day for query performance)
CREATE TABLE threat_events (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    src_ip      INET NOT NULL,
    dst_ip      INET,
    src_port    INTEGER,
    dst_port    INTEGER,
    protocol    VARCHAR(10),
    severity    VARCHAR(10) NOT NULL,  -- critical, high, medium, low
    category    VARCHAR(30) NOT NULL,  -- brute_force, malware, etc.
    anomaly_score FLOAT NOT NULL,
    confidence  FLOAT NOT NULL,
    country_code CHAR(2),
    geo_risk    FLOAT,
    raw_features JSONB,
    resolved    BOOLEAN DEFAULT FALSE
) PARTITION BY RANGE (created_at);

-- Blocklist
CREATE TABLE ip_blocklist (
    ip          INET PRIMARY KEY,
    added_at    TIMESTAMPTZ DEFAULT now(),
    reason      TEXT,
    expires_at  TIMESTAMPTZ,
    auto_added  BOOLEAN DEFAULT TRUE
);

-- Model performance tracking
CREATE TABLE model_runs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    run_at      TIMESTAMPTZ DEFAULT now(),
    precision   FLOAT,
    recall      FLOAT,
    f1          FLOAT,
    auc_roc     FLOAT,
    sample_size INTEGER
);
```

---

## Frontend — React

The dashboard is a single-page React application. Key components:

- `ThreatTimeline` — Chart.js line chart, reads from REST API for historical data and updates via WebSocket for real-time
- `AlertFeed` — WebSocket subscriber, renders incoming events with severity-coded styling
- `GeoTable` — Top attacking IPs with MaxMind-enriched country data
- `ModelMetrics` — Polls `/api/model/metrics` every 60s to display ML model health
- `useWebSocket` — Custom hook that manages WebSocket lifecycle, reconnection backoff, and message queue

---

## Deployment — AWS

```
Route 53 (DNS)
     │
Application Load Balancer (HTTPS)
     ├── EC2 t3.medium — FastAPI + ML inference (Docker)
     │   └── Redis (ElastiCache) — event cache & rate limiting
     └── RDS PostgreSQL db.t3.medium (Multi-AZ)

CloudWatch → Alarm → SNS → Email on critical threat surge
```

All infrastructure is defined in Terraform (`infrastructure/main.tf`). Deployment is a single `terraform apply`.

---

## Security Considerations

- JWT tokens for dashboard authentication (HS256, 1h expiry)
- API rate limiting: 100 req/min per IP via Redis token bucket
- All database queries use parameterized statements (no ORM raw SQL injection)
- HTTPS enforced via ALB + ACM certificate
- Network logs never stored in plaintext beyond the processing window
- AWS IAM roles follow least-privilege principle

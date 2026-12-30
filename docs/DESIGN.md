# StreamCart Flash Sale Infrastructure Design — Software & Infrastructure Design Document

| | |
|---|---|
| **Status** | Target architecture redesign (brownfield AWS migration) |
| **Region** | `us-east-1` (single-region, Multi-AZ across `us-east-1a` & `us-east-1b`) |
| **Last updated** | 2026-12-30 |

## 1. Executive Summary & Goals

StreamCart is a flash-sale marketplace serving 800,000 monthly active customers across React web, iOS, and Android apps. Four scheduled sales per month generate a large share of revenue in their first fifteen minutes. The current single-AZ, two-instance EC2 deployment saturates during every sale, suffers 11-second p95 latency and 7.4% checkout failure rates, blocks the Node.js event loop for synchronous SMTP email sends, and exposes private data ports.

This document specifies a brownfield AWS redesign using managed services suited to a **six-person engineering team with no dedicated operations engineer**.

### Design Goals & Non-Functional Requirements

| Dimension | Requirement / Target |
|---|---|
| **Peak load** | 12,000 req/min (**200 RPS**) within 5 minutes of sale open (~90% reads / 180 RPS, ~10% writes / 20 RPS) |
| **Baseline load** | 6–9 RPS outside sale windows; compute must contract automatically to cut idle spend |
| **Latency** | Dynamic API p95 **< 800 ms** at peak (read path ~180–260 ms p95; checkout write ~350–500 ms p95) |
| **Availability & failover** | Single-region Multi-AZ (`us-east-1a`, `us-east-1b`); AZ loss write unavailability **< 60 seconds** |
| **Data growth** | Relational DB: 320 GB (+18 GB/mo); Product images: 180 GB (+12 GB/mo, 2.4 TB/mo egress) |
| **Backups & retention** | Automated DB backups with **35-day PITR**; verified restore test; **24-month online order retention** |
| **Email offloading** | Move all 248,317+ sale notification emails completely off the API request path |
| **Network & security** | Only edge/ALB tiers accept internet traffic; private subnets, KMS, Secrets Manager, IAM boundaries |
| **Team & scope** | Favor managed services for a 6-person team; **no active-active multi-region** (out of scope/cost) |

---

## 2. Current System Summary & Diagnosed Flaws

### 2.1 Current Footprint

The existing production environment runs in `us-east-1a` behind Route 53 pointing directly to an Elastic IP:

- **Compute**: Two `m5.4xlarge` EC2 instances (API host + self-managed PostgreSQL host) in the default VPC.
- **API host**: Terminates TLS with nginx, runs the Node.js API, co-locates Redis (`127.0.0.1:6379`), stores uploaded product images on local EBS (`/srv/images`), and runs `node-cron` (`src/emailCron.ts`) inside the API event loop.
- **Database host**: Self-managed PostgreSQL writing nightly `pg_dump` archives to an attached EBS volume (`src/nightlyBackup.ts`), never restore-tested.
- **Ops & spend**: Console-managed changes, SSH/`htop` debugging, **~$1,190/month** fixed spend despite ~6% baseline CPU.

### 2.2 Diagnosed Production Flaws & Code-Level Evidence

| Flaw | Production Impact | Repository Evidence |
|---|---|---|
| **Single-AZ SPOF** | Loss of `us-east-1a` takes down API, Redis, images, DB, and backups | `src/config.ts`: `availabilityZone: 'us-east-1a'` |
| **API CPU saturation** | 100% CPU within 4 min of sale; p95 jumped 600 ms → **11 s**; **7.4%** checkout timeout/5xx | Single `m5.4xlarge` EC2 running nginx + Node + Redis + images |
| **Event-loop blocking email** | **3+ s** event-loop lag and >10 s checkouts during 248,317-recipient runs | `src/emailCron.ts`: calls `spawnSync('/usr/bin/curl', ...)` in a loop with 15 s timeout |
| **Local EBS image storage** | Disk hit 100% during upload, crashing the API for **40 minutes** | `src/imageStore.ts`: `multer.diskStorage` writing to `/srv/images` |
| **Permissive security group** | PostgreSQL reachable from the public internet for **17 minutes** | `src/config.ts`: `securityGroupSource: '0.0.0.0/0'`, ports `[22, 80, 443, 5432, 6379]` |
| **Missing TLS & hardcoded secrets** | Unencrypted DB/Redis traffic; weak fallback creds in source | `src/config.ts`: `DB_SSL=false`, fallback `DB_PASSWORD`, `CRON_TOKEN`, `SMTP_PASSWORD` |
| **Unindexed hot queries & no idempotency** | Full scans at scale; retry double-charge risk; lock contention | `src/db.ts`: no secondary indexes, no `Idempotency-Key`, no `lock_timeout` |
| **Untested local backups** | Zero verified RPO/RTO; backup lives on DB host EBS | `src/nightlyBackup.ts`: local `/var/backups` `pg_dump`, never restored |

---

## 3. Target Architecture

The redesigned architecture decouples static assets, stateless compute, stateful data stores, and asynchronous email delivery into managed, Multi-AZ AWS services with strict VPC subnet isolation and infrastructure-as-code (Terraform/CDK).

### 3.1 Architecture Diagram

```mermaid
flowchart LR
    clients["Web, iOS and Android Clients"]
    r53["Route 53 DNS"]
    waf_cf["AWS WAF (CloudFront)"]
    cf["CloudFront CDN"]
    s3_img[("S3 Product Images (OAC)")]
    waf_alb["AWS WAF (ALB)"]
    alb["Application Load Balancer (TLS 1.3)"]

    subgraph vpc["VPC 10.0.0.0/16 (us-east-1a and us-east-1b)"]
        subgraph pub["Public Subnets"]
            nat["NAT Gateways (2 AZs)"]
        end
        subgraph app["Private App Subnets"]
            ecs["ECS Fargate API (2 baseline, 6-12 sale)"]
            disp["Dispatcher Lambda"]
            worker["Email Worker Lambda"]
        end
        subgraph data["Private Data Subnets"]
            redis[("ElastiCache Redis (Multi-AZ)")]
            proxy["RDS Proxy (optional)"]
            rds[("RDS PostgreSQL Multi-AZ")]
            idem[("DynamoDB Email Idempotency")]
        end
    end

    eb["EventBridge Scheduler"]
    sqs["SQS Standard Queue (SSE-KMS)"]
    dlq["SQS Dead-Letter Queue"]
    ses["Amazon SES"]
    sec["Secrets Manager and KMS"]
    obs["CloudWatch and X-Ray"]
    bkp["AWS Backup (35-day PITR)"]

    clients --> r53
    r53 --> waf_cf
    waf_cf --> cf
    cf --> s3_img

    r53 --> waf_alb
    waf_alb --> alb
    alb --> ecs

    ecs --> redis
    ecs --> proxy
    proxy --> rds
    ecs --> rds
    ecs --> s3_img
    ecs --> sec
    ecs --> obs

    eb --> disp
    disp --> rds
    disp --> sqs
    sqs --> worker
    sqs -. "maxReceiveCount=3" .-> dlq
    worker --> idem
    worker --> ses
    worker --> sec
    worker --> obs

    rds --> bkp
```

> **Note:** `RDS Proxy` is shown as an optional add-on. With `max = 12` Fargate tasks at 10 connections each (120 connections total), RDS PostgreSQL `db.m6g.large` / `db.r6g.large` handles connections directly without proxy overhead; enable RDS Proxy if task count grows beyond ~30 or if faster failover connection draining (<15 s) is later required.

---

## 4. Resource & Service Choices

| Layer | AWS Service & Choice | Why Chosen Over Alternatives | Benefit for 6-Person Team |
|---|---|---|---|
| **DNS** | Route 53 (Alias records) | Health-checked alias routing to CloudFront and ALB with zero IP management | Managed, 100% SLA |
| **Edge / Static Media** | CloudFront + S3 (OAC) | Offloads 180 GB corpus and 2.4 TB/mo egress; prevents API disk exhaustion | Zero patch/scaling work |
| **Edge Security** | AWS WAF (CloudFront & ALB) | Managed OWASP/IP-reputation rules + rate limiting at sale open | Protects API without custom nginx Lua |
| **Load Balancing** | ALB (TLS 1.3 via ACM) | Native ECS target registration, health checks, auto-renewing certificates | Replaces self-managed nginx |
| **API Compute** | ECS Fargate (ARM64 Graviton) | Fast scheduled pre-warming, predictable cost contraction (~20% cheaper than x86); simpler than EKS | Zero EC2/node-group patching |
| **Sessions & Hot Cache** | ElastiCache for Redis (Multi-AZ) | Sub-millisecond sessions + hot SKU caching with automatic failover | Replaces co-located Redis process |
| **Relational DB** | RDS PostgreSQL Multi-AZ | ACID inventory/order transactions, sync standby (<60 s), 35-day PITR | Eliminates self-managed PG + `pg_dump` |
| **Email Scheduling** | EventBridge Scheduler | Serverless cron trigger for 4 monthly sales with retry/DLQ | Removes `node-cron` from API loop |
| **Email Fan-out** | Dispatcher Lambda → SQS → Worker Lambda | Decouples recipient pagination from SES delivery; smooth backpressure | Fully serverless, pay-per-run |
| **Email Idempotency** | DynamoDB (or PG unique table) | Conditional writes prevent duplicate emails on SQS retries | Zero-ops key-value store |
| **Email Delivery** | Amazon SES | High-throughput HTTPS API replacing synchronous `curl` SMTP | No SMTP socket/subprocess blocking |
| **Secrets & Keys** | Secrets Manager + KMS | Rotating credentials, SSE-KMS for RDS/S3/SQS/Redis | Removes hardcoded defaults |
| **Observability** | CloudWatch + Container Insights + X-Ray | Managed metrics, structured logs, traces, alarms, synthetic canaries | Replaces SSH + `htop` debugging |
| **Backups** | RDS automated snapshots + AWS Backup | Continuous WAL PITR (35 days) + automated restore verification | Replaces untested EBS `pg_dump` |

---

## 5. Request-Path Latency Budget & Capacity Plan

### 5.1 Peak Latency Budget (Target: p95 < 800 ms)

Both dynamic reads and checkout writes stay comfortably below the 800 ms p95 ceiling at 200 RPS (180 reads/s, 20 writes/s).

| Hop / Tier | Dynamic Read p95 (`GET /v1/products`) | Checkout Write p95 (`POST /v1/checkout`) |
|---|---|---|
| Client TLS + Route 53 + WAF + ALB | 35 ms | 35 ms |
| ECS Fargate API routing, auth validation | 15 ms | 20 ms |
| ElastiCache Redis session lookup | 5 ms | 5 ms |
| Cache lookup (hit ~85–90% / miss) | 5 ms (hit) / 60 ms (miss) | N/A |
| External payment gateway auth (outside DB lock) | N/A | 220 ms |
| RDS PostgreSQL query / short commit tx | 20 ms (fallback) | 85 ms (hot-SKU lock + write) |
| Serialization + response egress | 15 ms | 15 ms |
| **Total Expected p95** | **~75–150 ms** (cold miss **~180–260 ms**) | **~350–500 ms** |
| **Headroom below 800 ms SLA** | **540–725 ms** | **300–450 ms** |

> Static product images bypass the API entirely via CloudFront edge POPs (~15–40 ms p95), eliminating origin egress load.

### 5.2 Compute, Cache & Database Capacity Plan

| Tier | Baseline (6–9 RPS) | Sale Peak (200 RPS) | Max Burst Ceiling | Sizing Notes |
|---|---|---|---|---|
| **ECS Fargate API** | **2 tasks** (1 per AZ) | **6 tasks** (3 per AZ) | **12 tasks** (6 per AZ) | **1 vCPU / 2 GB RAM** per task; ~33 RPS/task at 6 tasks leaves >40% CPU headroom |
| **ElastiCache Redis** | `cache.t4g.medium` (2 vCPU, 3.09 GiB) Multi-AZ | Same (primary + 1 replica) | Vertical upgrade to `cache.r6g.large` if needed | 800k sessions (~300 B each ≈ 240 MB) + hot catalog cache + burst headroom fits comfortably in 3.09 GiB |
| **RDS PostgreSQL** | `db.m6g.large` (2 vCPU, 8 GB) Multi-AZ | Same (optionally `db.r6g.large` 16 GB RAM for working set) | Scale instance class pre-sale if read-miss latency rises | **500 GB gp3** (3,000 IOPS baseline, 125 MB/s) storage autoscaling to **1,000 GB** (handles 320 GB + 18 GB/mo for >3 years) |
| **Email Worker Lambda** | 0 concurrent (idle) | Reserved concurrency **10–25** | Bounded by SES account send rate | 248,317 emails @ 50–100/s finishes in **~40–80 min** (or faster with higher SES quota) |

### 5.3 PostgreSQL Connection Pool Math

The current codebase sets `DB_POOL_SIZE` to `30` per process (`src/config.ts`). Across 12 Fargate tasks, `12 × 30 = 360` connections risks exhausting RDS memory during burst scaling.

- **RDS `db.m6g.large` (8 GB RAM)** default `max_connections` ≈ `~800` (formula `DBInstanceClassMemory / 9531392`), safe active limit **~200–250**.
- **Target API `DB_POOL_SIZE`**: Reduce from `30` to **`10` per task** (with `idleTimeoutMillis: 30_000`, `connectionTimeoutMillis: 3_000`).
  - Baseline (2 tasks): `2 × 10 = 20` connections.
  - Pre-warmed peak (6 tasks): `6 × 10 = 60` connections.
  - Max burst (12 tasks): `12 × 10 = 120` connections.
  - Reserve **~40 connections** for Dispatcher Lambda, migrations, monitoring, and admin tasks → **160 peak total**, well under safe limit even without RDS Proxy.

---

## 6. Data, Application & Consistency Redesign

Each change below maps directly to the existing repository files.

### 6.1 Idempotency & Double-Payment Prevention (`src/routes.ts`, `src/db.ts`)

Currently, `POST /v1/checkout` creates a new `orderId` and `paymentId` on every retry (`src/db.ts`), causing double charges when clients retry timed-out requests.

- **Contract**: Clients send an `Idempotency-Key` UUID header on every `POST /v1/checkout`.
- **Schema addition**:
  ```sql
  ALTER TABLE orders
    ADD COLUMN idempotency_key text,
    ADD COLUMN request_hash text;

  CREATE UNIQUE INDEX CONCURRENTLY idx_orders_user_idempotency
    ON orders (user_id, idempotency_key)
    WHERE idempotency_key IS NOT NULL;
  ```
- **Flow (payment call kept outside DB lock)**:
  1. Compute SHA-256 `request_hash` over normalized `(items, paymentTokenFingerprint, expectedPriceCents)`.
  2. Insert or look up `(user_id, idempotency_key)` record in `pending` state.
     - If existing with matching `request_hash` and `committed`: replay the stored `201` response immediately without re-charging.
     - If existing with different `request_hash`: return **`409 Conflict`** (key reuse with mutated payload).
     - If existing and `in_progress`: return `409 Conflict` with `Retry-After: 1`.
  3. Authorize/capture payment with the external gateway **outside** the PostgreSQL inventory transaction so a 200+ ms network call never holds row locks.
  4. Open the short inventory transaction (below), persist `orders` + `payments`, mark idempotency row `committed`. If inventory fails after auth, issue an asynchronous void/refund.

### 6.2 Hot-SKU Inventory Locking (`src/db.ts`)

The existing `lockProducts()` uses `ORDER BY p.id FOR UPDATE OF i` (which avoids deadlocks via deterministic ordering) followed by a loop of per-item `UPDATE` statements with no timeouts.

- Keep deterministic `product_id` ordering.
- Replace the read-then-loop-update with an atomic conditional update per SKU:
  ```sql
  UPDATE inventory
     SET available_quantity = available_quantity - $1,
         updated_at = now()
   WHERE product_id = $2
     AND available_quantity >= $1
  RETURNING available_quantity;
  ```
- Apply per-transaction guardrails so one blocked hot SKU cannot tie up the connection pool:
  ```sql
  SET LOCAL lock_timeout = '2s';
  SET LOCAL statement_timeout = '5s';
  ```
- Return **`409 Conflict`** (insufficient stock) or **`503 Service Unavailable`** with jittered retry on lock timeout (`55P03`).

### 6.3 Database Hot-Key Indexing (`src/db.ts`)

Currently, `src/db.ts` defines no secondary indexes beyond PKs and `UNIQUE` constraints on `users(email)` and `products(sku)`. Add these using `CREATE INDEX CONCURRENTLY` outside a transaction block:

```sql
-- Hot catalog listing: GET /v1/products (WHERE active = true ORDER BY created_at DESC)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_products_active_created_at
  ON products (active, created_at DESC);

-- Case-insensitive login: findUserByEmail (WHERE lower(email) = lower($1))
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_lower_email
  ON users (lower(email));

-- Customer order history (24-month online retention)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user_created_at
  ON orders (user_id, created_at DESC);

-- Payment reconciliation & refund lookups
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_payments_order_id
  ON payments (order_id);

-- Keyset-paginated email dispatcher (partial index skips opted-out users)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_users_sale_email_created_at
  ON users (created_at, id)
  WHERE sale_email_enabled = true;
```

### 6.4 Hot-Product Caching & Price Consistency (`src/routes.ts`, `src/sessionStore.ts`)

At 180 read RPS on `GET /v1/products`, Redis caching dramatically lowers RDS load—but **naive long or sliding TTLs are dangerous during flash sales** because a sliding TTL can keep stale pre-discount or expired flash-sale prices alive indefinitely under hot traffic.

- **Split cache layers**:
  - Static metadata (`id`, `sku`, `name`, `description`, `imageKey`): longer TTL (**5 min**) + CloudFront/S3 for images.
  - Volatile sale state (`price_cents`, `available_quantity`, `price_version`): **short fixed TTL (10–30 s) with ±20% random jitter** (no sliding expiration).
- **Stampede protection**: In-process singleflight (coalescing concurrent misses for the same key per task) plus short Redis mutex (`SET lock:product:<id> 1 NX PX 2000`) so only one miss queries PostgreSQL.
- **Prevent delete-then-read stale overwrite race**: Track a monotonic `price_version` column on `products`. When populating Redis after a DB read, execute an atomic Lua compare-and-set script that only writes if the cached `price_version` is missing or strictly older:
  ```lua
  -- KEYS[1] = cache key, ARGV[1] = incoming version, ARGV[2] = json payload, ARGV[3] = ttl seconds
  local cur = redis.call('HGET', KEYS[1], 'version')
  if (not cur) or (tonumber(ARGV[1]) >= tonumber(cur)) then
    redis.call('HSET', KEYS[1], 'version', ARGV[1], 'data', ARGV[2])
    redis.call('EXPIRE', KEYS[1], tonumber(ARGV[3]))
    return 1
  end
  return 0
  ```
- **Authoritative checkout price**: `POST /v1/checkout` **always** reads `price_cents` from PostgreSQL inside the transaction (never trusting cached or client-supplied prices). Support an optional `expectedPriceCents` field; if the authoritative DB price differs, return **`409 Conflict`** with the updated price so the client confirms before charging.

### 6.5 Async Email Pipeline (`src/emailCron.ts` replacement)

Moving `node-cron` to a single separate EC2 cron script is **insufficient** because a sequential 248,317-email loop still lacks parallelism, retry isolation, poison-message handling, duplicate protection, and horizontal backpressure—and leaves an idle server running all month.

Target serverless pipeline:

1. **EventBridge Scheduler**: Fires at the start of each scheduled sale (4×/month).
2. **Dispatcher Lambda**: Streams recipients via **keyset pagination** (`WHERE sale_email_enabled = true AND (created_at, id) > ($1, $2) ORDER BY created_at, id LIMIT 1000`) using `idx_users_sale_email_created_at`—never loading 248k rows into memory—and enqueues messages in batches of 10 (`SendMessageBatch`) to SQS with `{ campaignId, userId, email, displayName }`.
3. **SQS Standard Queue**: SSE-KMS encrypted, `VisibilityTimeout` ≥ 6× Worker Lambda timeout, redrive policy `maxReceiveCount = 3` → **SQS Dead-Letter Queue (DLQ)**.
4. **Worker Lambda**: Triggered by SQS with `ReportBatchItemFailures` and reserved concurrency (`10–25`) to respect Amazon SES rate limits.
5. **Idempotent delivery**: Before calling `ses:SendEmail`, perform a conditional `PutItem` on DynamoDB key `(campaign_id, user_id)` (`attribute_not_exists`). If already recorded as `sent`, skip and ack the SQS message.
6. **Hardening**: Remove `POST /internal/sale-email` and the static `CRON_TOKEN` from `src/routes.ts`.

### 6.6 Image Uploads & Application Hardening (`src/imageStore.ts`, `src/config.ts`, `src/routes.ts`)

- **`src/imageStore.ts`**: Replace `multer.diskStorage` (`/srv/images`) with presigned S3 `PUT` URLs generated by `POST /v1/admin/images` (or direct server-side streaming to S3 with size/MIME checks). Serve images strictly via CloudFront OAC URLs.
- **Role check on admin route**: Add RBAC check to `POST /v1/admin/images` (currently `src/routes.ts` only checks `requireSession`).
- **`src/config.ts`**: Remove all hardcoded credential fallbacks (`DB_PASSWORD`, `CRON_TOKEN`, `SMTP_PASSWORD`). Fail fast on startup if required secrets from Secrets Manager are missing.
- **Strict TLS**: Set `DB_SSL=true` with `rejectUnauthorized: true` using the AWS RDS global CA bundle (`src/db.ts`), and connect Redis over `rediss://` with auth token enabled (`src/sessionStore.ts`).

---

## 7. Network & Security Boundaries

### 7.1 VPC Subnet Layout (`10.0.0.0/16`)

| Subnet Tier | `us-east-1a` CIDR | `us-east-1b` CIDR | Route / Internet Exposure | Hosted Resources |
|---|---|---|---|---|
| **Public** | `10.0.1.0/24` | `10.0.2.0/24` | IGW route (`0.0.0.0/0` → IGW) | ALB, NAT Gateways (1 per AZ) |
| **Private App** | `10.0.11.0/24` | `10.0.12.0/24` | NAT Gateway egress only; no public IPs | ECS Fargate API, VPC-attached Lambdas |
| **Private Data** | `10.0.21.0/24` | `10.0.22.0/24` | Local VPC only; **no internet route** | RDS PostgreSQL Multi-AZ, ElastiCache Redis |

### 7.2 Security Group Rules (Zero `0.0.0.0/0` on 22 / 5432 / 6379)

| Security Group | Inbound Allowed | Source | Outbound Allowed |
|---|---|---|---|
| `sg-alb` | TCP `443` | `0.0.0.0/0` (HTTPS only; optional CloudFront/WAF prefix list) | TCP `3000` → `sg-ecs` |
| `sg-ecs` | TCP `3000` | `sg-alb` only | TCP `5432` → `sg-rds`; TCP `6379` → `sg-redis`; TCP `443` → VPC endpoints / NAT |
| `sg-lambda` | None | — | TCP `5432` → `sg-rds`; TCP `443` → VPC endpoints / NAT (SQS, SES, DynamoDB, Secrets) |
| `sg-redis` | TCP `6379` (TLS) | `sg-ecs` only | None |
| `sg-rds` | TCP `5432` (TLS) | `sg-ecs`, `sg-lambda` (and `sg-proxy` if enabled) | None |

> **SSH (port 22) is completely eliminated.** Operational debugging uses ECS Exec (IAM-controlled) and CloudWatch logs.

### 7.3 IAM, Encryption & Edge Controls

- **S3 Origin Access Control (OAC)**: Product images bucket blocks all public access; only CloudFront distribution ARN can `s3:GetObject`.
- **WAF**: Managed rule groups (`AWSManagedRulesCommonRuleSet`, `AWSManagedRulesKnownBadInputsRuleSet`, `AWSManagedRulesAmazonIpReputationList`) + rate-based rule (e.g., 1,000 req/5 min per IP on `/v1/auth/login` and `/v1/checkout`).
- **Encryption at rest (KMS)**: CMK or AWS-managed KMS keys for RDS, ElastiCache, S3, SQS, Secrets Manager, and CloudWatch Logs.
- **Encryption in transit**: TLS 1.3 on CloudFront & ALB; `DB_SSL=true` with verified CA for RDS; TLS (`rediss://`) + AUTH token for ElastiCache.
- **Least-privilege IAM Task Roles**: ECS task role grants only specific `secretsmanager:GetSecretValue`, `s3:PutObject` (admin prefix), and `kms:Decrypt`.

---

## 8. Scaling & Availability Plan

### 8.1 Scheduled Pre-Warming & Cost Contraction

Because flash sales are scheduled **4 times per month**, reactive CPU autoscaling alone lags behind a 0 → 200 RPS spike within 5 minutes. Combine **EventBridge/Application Auto Scaling scheduled actions** with **target tracking**:

| Window | Action | Desired / Min Tasks | Max Tasks |
|---|---|---|---|
| **T − 10 min before sale** | Pre-warm scale-out | `min = 6` (3 per AZ) | `12` |
| **During sale (T0 → T+45 min)** | Target tracking active | `min = 6` | `12` |
| **T + 45 min after peak** | Relax floor to contract cost | `min = 2` (1 per AZ) | `12` |

### 8.2 Target Tracking Policies

- **CPU utilization**: Target **60%**, scale-out cooldown 60 s, scale-in cooldown 300 s.
- **Request count**: `ALBRequestCountPerTarget` target **~35 RPS/task** (≈2,100 req/min/task) for fast reaction to traffic spikes before CPU climbs.

### 8.3 High Availability (Multi-AZ)

- **ALB & ECS**: Deployed evenly across `us-east-1a` and `us-east-1b`; ALB drains unhealthy targets automatically.
- **ElastiCache Redis**: Replication group across 2 AZs with **Multi-AZ + Automatic Failover** enabled; primary DNS endpoint updates automatically.
- **RDS PostgreSQL**: Multi-AZ instance with synchronous physical standby in the second AZ; automated failover completes in **< 60 seconds** (typically 30–60 s).

---

## 9. Failure Modes, Backup & DR Matrix

### 9.1 Failure Mode Matrix

| Failure Scenario | Detection | Automated Mitigation / Recovery | Residual Impact |
|---|---|---|---|
| **AZ loss (`us-east-1a` down)** | ALB/RDS/Redis health checks | ALB routes to `us-east-1b`; ECS maintains tasks; Redis & RDS auto-failover to standby | Writes paused **< 60 s**; reads served from surviving AZ + cache |
| **Primary DB crash** | RDS health check | Multi-AZ standby promotion; app retries idempotent requests with backoff | **< 60 s** write outage; zero committed data loss (sync replication) |
| **Redis failover** | Client errors / latency alarm | Multi-AZ promotion; API falls back to RDS for product reads (briefly rate-limited) | Temporary elevated latency; active checkouts unaffected |
| **Cache stampede** | Redis miss spike + RDS CPU | Singleflight per task + Redis NX mutex; short jittered TTLs prevent aligned expiry | Bounded single DB query per hot key |
| **Duplicate checkout retries** | `Idempotency-Key` match | Replay cached `201` result; reject payload mismatch with `409 Conflict` | Zero double charges or double inventory decrements |
| **Duplicate SQS message** | DynamoDB conditional write | Skip `ses:SendEmail` if `(campaign_id, user_id)` already exists | Zero duplicate customer emails |
| **Poisoned email message** | `maxReceiveCount = 3` | Routed to SQS DLQ; CloudWatch alarm notifies on-call | Other recipients continue unaffected |
| **SQS backlog / SES throttle** | `ApproximateAgeOfOldestMessage` | Reserved Lambda concurrency paces SES; exponential retry backoff | Email campaign finishes slightly later; API unaffected |
| **Bad price update** | Price audit / `expectedPriceCents` | Atomic `price_version` Lua CAS overwrites stale cache; checkout uses DB price | Zero stale-price charges |
| **S3 image upload failure** | Client HTTP error / S3 5xx | Direct presigned PUT returns error cleanly without touching API disk | Zero API downtime |

### 9.2 Backup, Retention & Restore Verification

- **RPO**: **0 seconds** for AZ failure (synchronous Multi-AZ); **≤ 5 minutes** for logical/corruption recovery (continuous RDS WAL archiving).
- **RTO**: **< 60 seconds** for AZ failover; **≤ 30 minutes** for full PITR restore to a new DB instance.
- **Automated PITR**: RDS automated backups + AWS Backup vault with **35-day retention** (encrypted with KMS).
- **Online Order Retention**: Keep `orders` and `payments` online in PostgreSQL for **≥ 24 months** (partition by quarter/year after year 2 only if table exceeds operational maintenance thresholds; archive >24 months to S3 Glacier).
- **Quarterly Restore Test Procedure**:
  1. Restore the latest RDS snapshot (or random PITR timestamp within 35 days) into an isolated private subnet test instance (`db.m6g.large`).
  2. Run automated SQL verification script checking row counts, latest order timestamp, `orders`/`payments` referential integrity, and index presence.
  3. Record actual restore duration (must satisfy RTO ≤ 30 min) in an ops ticket, then terminate the test instance to avoid ongoing cost.

---

## 10. Observability & Pre-Sale Readiness Checklist

### 10.1 Observability Stack

- **Metrics & Container Insights**: ECS CPU/memory, task count, ALB 4xx/5xx/TargetResponseTime p50/p95/p99, RDS CPU/FreeableMemory/DatabaseConnections/ReadIOPS/WriteIOPS, Redis CacheHitRate/Evictions, SQS `ApproximateNumberOfMessagesVisible` & `ApproximateAgeOfOldestMessage`.
- **Logging**: Structured JSON logs (`pino`) shipped via `awslogs` to CloudWatch Log Groups (30-day retention hot, optional S3 export).
- **Tracing**: AWS X-Ray (or OpenTelemetry) end-to-end traces across ALB → ECS → Redis → RDS / payment gateway.
- **Synthetic Canary**: CloudWatch Synthetics heartbeat hitting `GET /health` and `GET /v1/products?limit=5` every 5 minutes.

### 10.2 Critical CloudWatch Alarms

| Alarm | Threshold | Action |
|---|---|---|
| ALB p95 Latency | **> 800 ms** for 2 × 1 min | Page on-call |
| ALB 5xx Rate | **> 1%** for 2 × 1 min | Page on-call |
| ECS Task Count (during sale) | `< 6` | Page on-call (pre-warm failed) |
| RDS CPU / Connections | CPU **> 80%** or Connections **> 180** | Page on-call |
| RDS Free Storage | **< 20%** | Alert engineering |
| Redis Cache Hit Rate | **< 80%** during sale | Alert engineering |
| SQS DLQ Visible Messages | **≥ 1** | Alert engineering |
| SQS Oldest Message Age | **> 30 min** | Alert engineering |

### 10.3 Pre-Sale Readiness Checklist

- [ ] Confirm scheduled ECS pre-warming rule fires at `T − 10 min` (`min = 6` tasks).
- [ ] Run staging k6/Artillery load test at **250 RPS** (25% headroom over 200 RPS peak) verifying p95 < 800 ms and 0 double-charges under concurrent retries.
- [ ] Verify latest automated RDS snapshot & PITR window covers full 35 days; confirm quarterly restore test is current.
- [ ] Confirm SES production quota, verified domain (SPF/DKIM/DMARC), and DLQ alarm wired.
- [ ] Validate active flash-sale `price_cents`, `price_version`, and `inventory.available_quantity` rows in PostgreSQL.
- [ ] Verify WAF rate-limit rules are in Block mode (not Count) and CloudWatch dashboard is open for the 15-minute launch window.

---

## 11. Monthly Cost Estimate

All pricing below is audited against current public AWS **`us-east-1` On-Demand rates** (730 hrs/month). Assumptions: 800,000 MAU, ~25M total API/edge requests/month (baseline ~7.5 RPS × 724 hrs + 4 scheduled flash-sale bursts × 1 hr + buffer = **6 peak hrs/month**), 320 GB relational DB (+18 GB/mo), 180 GB S3 images (+12 GB/mo, 2.4 TB = 2,457 GB/mo egress), and ~993,268 sale emails/month (248,317 × 4 sales).

### 11.1 Executive Summary (vs. Current ~$1,190/mo Single-AZ Stack)

| Scenario | Monthly Cost | Delta vs. $1,190/mo |
|---|---|---|
| **Current System** (2× `m5.4xlarge` + EBS, Single-AZ) | **~$1,190.00** | Baseline |
| **Month 1 On-Demand — Recommended (with 1 TB CloudFront Free Tier)** | **$917.99** | **−$272.01 (−22.9%)** |
| **Month 1 On-Demand — Conservative (NO CloudFront Free Tier)** | **$1,005.03** | **−$184.97 (−15.5%)** |
| **Month 1 On-Demand + Optional RDS Proxy (2 vCPU, no CF FT)** | **$1,026.93** | **−$163.07 (−13.7%)** |
| **Month 1 On-Demand — Large DB/Cache Tier** (`db.r6g.large` + `cache.r6g.large`, no CF FT) | **$1,269.00** | **+$79.00 (+6.6%)** |
| **Month 24 Projected On-Demand** (storage growth only, no CF FT) | **$1,081.32** | **−$108.68 (−9.1%)** |
| **Month 1 with 1-Yr Savings Plans / RIs** (with 1 TB CF Free Tier) | **$795.95** | **−$394.05 (−33.1%)** |
| **Month 1 with 1-Yr Savings Plans / RIs** (NO CF Free Tier) | **$882.99** | **−$307.01 (−25.8%)** |

> **Cost Contraction Highlight:** Steady-state compute (2× Fargate ARM64 tasks) costs just **$57.17/month** (<6% of the bill). Bursting from 2 to 6 tasks for 6 peak hours/month adds only **$0.95/month** (`4 extra tasks × 6 hrs = 24 task-hrs × $0.039492/hr`).

### 11.2 Month 1 On-Demand Itemized Cost Table (`us-east-1`)

| Service | Configuration / Assumption | Unit Price (`us-east-1`) | Monthly Cost ($) |
|---|---|---|---|
| **Route 53** | 1 public hosted zone | $0.50 / zone-month | $0.50 |
| **Route 53** | 30M standard DNS queries (alias queries free) | $0.40 / 1M queries | $12.00 |
| **Route 53** | 1 AWS endpoint health check | $0.50 / check-month | $0.50 |
| **CloudFront (Egress)** | 2.4 TB = 2,457 GB out (**no Free Tier** baseline) | $0.085 / GB | $208.85 |
| *(CloudFront w/ Free Tier)* | *(Less 1 TB = 1,024 GB Always Free Tier → 1,433 GB billed)* | *$0.085 / GB* | *($121.81; −$87.04)* |
| **CloudFront (Requests)** | 25M HTTPS requests (API + cached images) | $0.0100 / 10K HTTPS req | $25.00 |
| **AWS WAF** | 1 Web ACL + 4 managed rule groups (25M req inspected)\* | $5 ACL + $1/rule + $0.60/1M req | $24.00 |
| **Amazon S3 (Storage)** | 180 GB Standard + ~10% versioning overhead (18 GB) | $0.023 / GB-month | $4.55 |
| **Amazon S3 (Requests)** | PUT/GET origin-fill & uploads (allowance) | $0.005/1K PUT, $0.0004/1K GET | $2.00 |
| **ALB (Fixed)** | 1 Application Load Balancer × 730 hrs | $0.0225 / hour | $16.43 |
| **ALB (LCU)** | ~1.0 LCU average × 730 hrs | $0.008 / LCU-hour | $5.84 |
| **ECS Fargate (ARM64)** | 1 vCPU / 2 GB RAM: 2 tasks × 724 hrs + 6 tasks × 6 hrs = **1,484 task-hrs** | $0.03238/vCPU-hr + $0.003556/GB-hr (`$0.039492/task-hr`) | $58.61 |
| **ElastiCache (Redis)** | **Multi-AZ: 2× `cache.t4g.medium`** (2 vCPU, 3.09 GiB) × 730 hrs | $0.065 / node-hour | $94.90 |
| **RDS PostgreSQL 16 (Compute)** | **Multi-AZ: `db.m6g.large`** (2 vCPU, 8 GiB) × 730 hrs | $0.159/hr × 2 (Multi-AZ) = $0.318/hr | $232.14 |
| **RDS PostgreSQL 16 (Storage)** | **500 GB `gp3` Multi-AZ** (3,000 IOPS / 125 MB/s incl.) | $0.23 / GB-month (Multi-AZ) | $115.00 |
| **RDS Automated Backups** | 35-day retention within 500 GB free allowance | $0.00 up to allocated; $0.095/GB excess | $0.00 |
| **NAT Gateways (Fixed)** | 2× NAT Gateways (1 per AZ) × 730 hrs | $0.045 / hour each | $65.70 |
| **NAT Gateways (Data)** | ~150 GB/mo processed (S3 Gateway Endpoint is **$0**) | $0.045 / GB | $6.75 |
| **EventBridge Scheduler** | 4 scheduled flash-sale triggers/month | Free tier (14M/mo) | $0.00 |
| **SQS Standard + DLQ** | ~3M API requests (Send+Recv+Del for ~1M emails); 1M free → 2M billed | $0.40 / 1M requests | $0.80 |
| **AWS Lambda (Dispatcher + Worker)** | ~1M invocations, 512 MB, 200 ms = 100,000 GB-s (ARM64; no free tier) | $0.20/1M req + $0.0000133334/GB-s | $1.53 |
| **Amazon SES** | ~993,268 emails/mo (248,317 × 4 sales, à la carte) | $0.10 / 1,000 emails | $99.33 |
| **Secrets Manager** | 5 secrets + 200K `GetSecretValue` calls | $0.40/secret + $0.05/10K calls | $3.00 |
| **AWS KMS** | 2 CMKs + 500K symmetric API requests | $1.00/key + $0.03/10K calls | $3.50 |
| **CloudWatch Logs** | 25 GB ingested + 25 GB stored | $0.50/GB ingest + $0.03/GB stored | $13.25 |
| **CloudWatch Metrics & Alarms** | 10 extra custom metrics + 15 std alarms (10 of each free) | $0.30/metric + $0.10/alarm | $3.50 |
| **AWS X-Ray** | 5% sampling of 25M reqs = 1.25M traces | $5.00 / 1M traces | $6.25 |
| **AWS Backup / Restore Test** | Monthly ~1 hr restore test (`db.m6g.large`) + ~10 GB vault | $0.159/hr + $0.095/GB | $1.11 |
| **TOTAL (NO CF Free Tier)** | **Baseline Month 1 On-Demand (Core HA Stack)** | | **$1,005.03** |
| **TOTAL (WITH 1 TB CF Free Tier)** | **Effective Month 1 Bill w/ Always Free Tier** | | **$917.99** |

*\*WAF note: Rule-based pricing ($5 ACL + $4 rules + $15 requests) applies through Jan 31, 2027; starting Feb 1, 2027, per-protected-resource pricing (~$7.30/mo + $0.60/1M req) brings this line to ~$22.30/mo.*

### 11.3 Optional Upgrades, Growth Sensitivity & 1-Year Commitments

- **Optional Upgrades (not in $1,005.03 base):**
  - **RDS Proxy (2 vCPU min):** **+$21.90/mo** (`2 vCPU × 730 hrs × $0.015`).
  - **Fargate x86 instead of ARM64:** **+$14.66/mo** (`$73.27` vs. `$58.61`).
  - **RDS `db.r6g.large` Multi-AZ** (16 GiB RAM): **+$118.26/mo** (`$350.40` vs. `$232.14`).
  - **ElastiCache `cache.r6g.large` Multi-AZ** (13.07 GiB): **+$145.71/mo** (`$240.61` vs. `$94.90`).
  - **Excess RDS Backup Storage:** `$0.095/GB-month` beyond the 500 GB allocated storage allowance (e.g., +50 GB = **+$4.75/mo**).
  - **Why 2× NAT Gateways over Interface VPC Endpoints:** 4–5 Interface Endpoints across 2 AZs cost **$58.40–$73.00/mo fixed** before data processing, offering minimal savings vs. 2× NAT Gateways ($65.70 fixed) paired with the free S3 Gateway Endpoint.
  - **SES plan caution:** Standard à la carte is `$0.10/1K` ($99.33/mo); avoid Essentials tier (`$0.16/1K` = $158.92/mo).
- **Month 24 Storage Projection (flat traffic, no CF Free Tier):**
  - RDS grows 320 GB → 752 GB (+18 GB/mo × 24) → **800 GB `gp3` Multi-AZ** (`$184.00/mo`, **+$69.00**).
  - S3 grows 180 GB → 468 GB (+12 GB/mo × 24) + ~10% versioning (`$13.84/mo`, **+$7.29**).
  - **Projected Month 24 Total:** **$1,081.32/mo** (**~$994.28/mo** with 1 TB CF Free Tier).
  - Traffic sensitivity: **+1 TB** image egress = **+$87.04/mo**; **+10M** API requests = **+$16.00/mo**.
- **1-Year No-Upfront Savings Plans / RIs (steady-state only):**
  - Fargate baseline (~28% off `$57.17`): **−$16.01/mo**
  - RDS `db.m6g.large` Multi-AZ compute (~33% off `$232.14`): **−$76.61/mo**
  - ElastiCache 2× `cache.t4g.medium` (~31% off `$94.90`): **−$29.42/mo**
  - **Total commitment savings:** **−$122.04/mo ($1,464.48/yr)** → **$882.99/mo** (no CF FT) or **$795.95/mo** (with 1 TB CF FT).

---

## 12. Glossary

- **Multi-AZ** — A deployment that places redundant resources in separate availability zones so one zone can fail without losing the service.
- **RTO** — Recovery Time Objective, the maximum acceptable time required to restore a service after a failure.
- **RPO** — Recovery Point Objective, the maximum acceptable amount of data that may be lost when recovering.
- **Dead-letter queue (DLQ)** — A queue that isolates messages that could not be processed successfully after the configured retry policy.
- **Target tracking** — An autoscaling policy that adjusts capacity to keep a measured utilization or request metric near a configured target.
- **Idempotency key** — A client-generated unique token sent with a mutating request (such as checkout) so retries return the original result instead of executing the operation twice.
- **Cache stampede** — A thundering-herd condition where many concurrent requests miss a recently expired hot cache key and overwhelm the database simultaneously.
- **OAC (Origin Access Control)** — An AWS CloudFront security mechanism that restricts S3 bucket reads strictly to authorized CloudFront distributions, keeping the bucket completely private.
- **PITR (Point-in-Time Recovery)** — Continuous backup (transaction log archiving) that lets a database be restored to any second within the retention window.

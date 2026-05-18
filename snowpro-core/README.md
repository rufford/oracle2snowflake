# SnowPro Core Prep — From an Oracle ADW Background

**Prepared for**: Rufford Jean-Philippe
**Date**: 2026-05-18
**Target cert**: SnowPro Core (SNOWFLAKE-COF-C02)
**Estimated timeline**: 2-3 weeks aggressive, 4-5 weeks comfortable

---

## 1. Why Snowflake over Databricks (for your profile)

Your Oracle ADW background is a near-perfect Snowflake migration archetype. Every enterprise moving off Exadata/ADW/Teradata is buying Snowflake migration help — you'd walk in as a credible expert, not a learner.

### Skill-match matrix

| Dimension | Snowflake | Databricks |
|---|---|---|
| SQL-centric warehouse | Direct ADW analog | Secondary |
| DBA/admin muscle (RBAC, resource mgmt, sharing) | Direct from ADW | Different model |
| Python | Helpful (Snowpark) | Core (PySpark) |
| Spark / distributed compute | Not needed | In your stated gap list |
| Semantic/BI layer (OAC analog) | Snowflake + Cortex | Less direct |
| ML/MLflow (Stanford ML cert) | Cortex, lighter | Strong fit |
| Migration-from-Oracle narrative | Huge tailwind | Weaker story |

### NY metro marketability

- **Snowflake**: deep in financial services (Capital One, JPM, MS, Goldman). Staff/Architect/Advisory titles abundant. Snowflake's own SE/SA org pays $250-400k+ and hires people exactly like you.
- **Databricks**: also big in finance, but role mix tilts toward Data Eng / ML Platform Eng, less Advisory.

For a Staff/Advisory/VP cloud data platform target, Snowflake opens more doors.

### MS angle

Morgan Stanley has a large Snowflake footprint at the enterprise data layer. If your MS resume is in flight, leaning Snowflake gives a stronger talking point on day one.

---

## 2. SnowPro Core Cert — Logistics

| Item | Value |
|---|---|
| Exam code | SNOWFLAKE-COF-C02 |
| Format | 100 questions, multiple choice / select-all |
| Time | 115 minutes |
| Cost | $175 |
| Delivery | Online proctored or test center |
| Passing | ~750 / 1000 scaled |
| Prereqs | None |

### Minimum study stack

1. **Snowflake free trial** ($400 credit, 30 days) — provision a warehouse, run real workloads
2. **Official SnowPro Core Study Guide** — free PDF, ~150 pages
3. **Nikolai Schuler course on Udemy** — ~$15 on sale; consensus best prep
4. **Practice exams** — Whizlabs or official Snowflake practice exam ($50). Take under timed conditions.
5. **Snowflake docs** for the 5 deep-dive topics below

### Recommended path (effort estimates)

1. **SnowPro Core cert** — 4-6 weeks at ~10 hrs/week
2. **Build one migration POC** — port a small ADW schema to a Snowflake trial; 2 weekends
3. **SnowPro Advanced Architect** — 6-8 weeks after Core
4. **Optional**: dabble Databricks at "I can read a notebook and have an opinion" level — ~20 hrs total

**Total to materially-more-marketable: ~3 months part-time.**

---

## 3. The 7 Topics That Are Genuinely New (Mapped to ADW)

For each: ADW analog, what's different, and the gotcha that shows up on exam questions.

### 3.1 Virtual Warehouses (compute layer)

- **ADW analog**: ADW compute (OCPUs/ECPUs), auto-scaling
- **What's different**: Compute is fully decoupled from storage. N independent warehouses can run on the same data, each with its own size (XS - 6XL) and result cache. Warehouses suspend after idle, resume in ~1 sec. Billing is per-second after a 60-sec minimum.
- **Multi-cluster != scale-up**: Scale-up (bigger size) handles complex queries; multi-cluster (more clusters of same size) handles concurrency.
- **Gotcha**: Auto-suspend / auto-resume settings, credit math, when to use multi-cluster vs. scale-up. Exam favorite: "user complains queries are slow during peak hours" -> multi-cluster, not bigger warehouse.

### 3.2 Micro-partitions & Clustering Keys

- **ADW analog**: Exadata storage cells + smart scan; manual partitioning via `PARTITION BY RANGE/LIST`
- **What's different**: Snowflake auto-partitions every ~50-500 MB on ingestion. You **never define partitions**. Clustering keys are *advisory* — they tell Snowflake "please keep these micro-partitions co-located on column X." Re-clustering is automatic and serverless (billed).
- **Gotcha**: Define a clustering key only on tables > ~1 TB, and only on columns frequently used in range filters or joins. Memorize `SYSTEM$CLUSTERING_INFORMATION` and clustering depth.

### 3.3 Time Travel & Fail-safe

- **ADW analog**: Flashback Query (`AS OF SCN/TIMESTAMP`), Flashback Drop, RMAN backups
- **What's different**:
  - **Time Travel**: user-accessible, 1 day (Standard) to 90 days (Enterprise+), configurable per table via `DATA_RETENTION_TIME_IN_DAYS`
  - **Fail-safe**: 7-day Snowflake-managed recovery *after* Time Travel expires — only Snowflake support can restore from it
  - **UNDROP TABLE / SCHEMA / DATABASE** is a first-class command
- **Gotcha**: Transient and temporary tables have **0-1 day** max Time Travel and **no Fail-safe**. Time Travel storage is billed.

### 3.4 Snowpipe & COPY INTO (ingestion)

- **ADW analog**: `DBMS_CLOUD.COPY_DATA`, External Tables, `DBMS_CLOUD_PIPELINE`
- **What's different**:
  - `COPY INTO` = bulk load, runs on your warehouse, you pay warehouse credits
  - **Snowpipe** = continuous, serverless, event-driven from S3/Azure/GCS notifications, per-file billing (no warehouse)
  - **Snowpipe Streaming** = row-level streaming via SDK, sub-second latency
- **Gotcha**: Snowpipe is *not* a warehouse — you can't tune it. Exam asks "lowest-latency ingestion for many small files" -> Snowpipe. "One massive nightly file" -> COPY INTO on a warehouse.

### 3.5 Streams & Tasks (CDC + orchestration)

- **ADW analog**: Materialized View Logs + `DBMS_SCHEDULER`; GoldenGate for true CDC
- **What's different**:
  - **Stream**: per-table change-tracking object. Records inserts/updates/deletes since the last consumer read. Consuming a stream advances its offset.
  - **Task**: SQL-based scheduled job, can be chained into DAGs, can run serverless or on a warehouse
  - Standard pattern: Snowpipe -> raw table -> Stream -> Task -> curated table
- **Gotcha**: Stream offset semantics (a stream is "consumed" when read inside a DML), and serverless tasks vs. warehouse tasks billing.

### 3.6 Secure Data Sharing & Marketplace

- **ADW analog**: ADW Data Studio sharing; historically DB links, object storage exports
- **What's different**: **Zero-copy** sharing. Provider grants a "share" object pointing at tables/views; consumer queries it from their own account. No ETL, no egress, near-real-time.
  - **Reader Accounts**: consumer doesn't have Snowflake; provider creates an account for them
  - **Data Marketplace**: public/private listings
- **Gotcha**: Cross-region or cross-cloud sharing triggers **auto-fulfillment** (replication), which has cost. Same-region shares are free.

### 3.7 RBAC model

- **ADW analog**: Oracle roles + system/object privileges
- **What's different**: Every session has a *current role*. `USE ROLE` to switch. Roles form a hierarchy (`GRANT ROLE child TO ROLE parent`). System roles: `ACCOUNTADMIN`, `SECURITYADMIN`, `USERADMIN`, `SYSADMIN`, `PUBLIC`.
- **Future grants**: `GRANT SELECT ON FUTURE TABLES IN SCHEMA X TO ROLE Y` — applies to objects not yet created. Heavily tested.
- **Gotcha**: `OWNERSHIP` is transferable and singular per object. Managed access schemas restrict grant rights to schema owners.

---

## 4. Hands-On Lab: "Tick-to-Trade-Mart"

**Scenario**: Ingest raw trade ticks, transform them into a daily OHLCV mart, share the mart to a downstream "research" account, all with proper RBAC and recovery patterns.

**Touches all 7 topics**: Warehouses, Micro-partitions/Clustering, Time Travel, Snowpipe + COPY, Streams + Tasks, Data Sharing, RBAC.

**Duration**: 6-8 focused hours over a weekend. Trial credit cost: < $5 if warehouses are suspended promptly.

### Phase 0 — Setup (15 min)

1. Sign up for Snowflake trial at signup.snowflake.com. **Pick Enterprise edition** (needed for 90-day Time Travel and Multi-cluster). Pick AWS, us-east-1.
2. Log in to Snowsight. Open a new SQL worksheet.
3. Switch to `ACCOUNTADMIN`:

```sql
USE ROLE ACCOUNTADMIN;
```

### Phase 1 — RBAC scaffold (30 min)

```sql
-- Custom roles
CREATE ROLE IF NOT EXISTS DATA_ENGINEER;
CREATE ROLE IF NOT EXISTS ANALYST;
CREATE ROLE IF NOT EXISTS PIPELINE_OPERATOR;

-- Role hierarchy: DATA_ENGINEER inherits PIPELINE_OPERATOR
GRANT ROLE PIPELINE_OPERATOR TO ROLE DATA_ENGINEER;
GRANT ROLE DATA_ENGINEER TO ROLE SYSADMIN;
GRANT ROLE ANALYST TO ROLE SYSADMIN;

-- Grant your user the engineer role
GRANT ROLE DATA_ENGINEER TO USER <your_username>;

-- Switch roles to see inheritance
USE ROLE DATA_ENGINEER;
SELECT CURRENT_ROLE(), CURRENT_AVAILABLE_ROLES();
```

**What to notice**: `CURRENT_AVAILABLE_ROLES()` shows the inherited tree. No Oracle equivalent.

### Phase 2 — Storage layout (15 min)

```sql
USE ROLE SYSADMIN;
CREATE DATABASE IF NOT EXISTS MARKETS;
CREATE SCHEMA IF NOT EXISTS MARKETS.RAW;
CREATE SCHEMA IF NOT EXISTS MARKETS.CURATED;
CREATE SCHEMA IF NOT EXISTS MARKETS.SHARED;

GRANT USAGE ON DATABASE MARKETS TO ROLE DATA_ENGINEER;
GRANT USAGE ON ALL SCHEMAS IN DATABASE MARKETS TO ROLE DATA_ENGINEER;
GRANT ALL ON SCHEMA MARKETS.RAW TO ROLE DATA_ENGINEER;
GRANT ALL ON SCHEMA MARKETS.CURATED TO ROLE DATA_ENGINEER;

-- Future grants — the exam favorite
GRANT SELECT ON FUTURE TABLES IN SCHEMA MARKETS.CURATED TO ROLE ANALYST;
GRANT SELECT ON FUTURE VIEWS IN SCHEMA MARKETS.SHARED TO ROLE ANALYST;
```

### Phase 3 — Warehouses (20 min)

```sql
USE ROLE SYSADMIN;

-- Ingestion: small, bursty
CREATE WAREHOUSE IF NOT EXISTS WH_INGEST
  WAREHOUSE_SIZE = XSMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- Transformation: medium, longer running
CREATE WAREHOUSE IF NOT EXISTS WH_TRANSFORM
  WAREHOUSE_SIZE = SMALL
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

-- Analyst BI: multi-cluster for concurrency
CREATE WAREHOUSE IF NOT EXISTS WH_BI
  WAREHOUSE_SIZE = XSMALL
  MIN_CLUSTER_COUNT = 1
  MAX_CLUSTER_COUNT = 3
  SCALING_POLICY = STANDARD
  AUTO_SUSPEND = 60
  AUTO_RESUME = TRUE
  INITIALLY_SUSPENDED = TRUE;

GRANT USAGE ON WAREHOUSE WH_INGEST TO ROLE DATA_ENGINEER;
GRANT USAGE ON WAREHOUSE WH_TRANSFORM TO ROLE DATA_ENGINEER;
GRANT USAGE ON WAREHOUSE WH_BI TO ROLE ANALYST;
```

**What to notice**: `WH_BI` spins up additional clusters under concurrency load — that's the multi-cluster knob. `WH_TRANSFORM` scales up (size), not out (count).

### Phase 4 — Ingestion: COPY INTO + Snowpipe (60 min)

#### 4a. Raw table + internal stage

```sql
USE ROLE DATA_ENGINEER;
USE WAREHOUSE WH_INGEST;
USE SCHEMA MARKETS.RAW;

CREATE OR REPLACE TABLE TICKS (
  ticker      STRING,
  ts          TIMESTAMP_NTZ,
  price       NUMBER(12,4),
  volume      NUMBER(18,0),
  src_file    STRING,
  load_ts     TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP()
);

CREATE OR REPLACE STAGE TICK_STAGE
  FILE_FORMAT = (TYPE = CSV FIELD_OPTIONALLY_ENCLOSED_BY = '"' SKIP_HEADER = 1);
```

#### 4b. Generate + upload synthetic data

Create `ticks_001.csv` on your laptop:

```
ticker,ts,price,volume
AAPL,2026-05-15 09:30:00,189.42,1200
AAPL,2026-05-15 09:30:01,189.45,800
MSFT,2026-05-15 09:30:00,422.10,500
NVDA,2026-05-15 09:30:00,1102.55,2100
```

Make 3-4 files with different timestamps/tickers. Upload via SnowSQL or Snowsight:

```sql
-- From SnowSQL CLI:
-- PUT file://C:/temp/ticks_*.csv @MARKETS.RAW.TICK_STAGE AUTO_COMPRESS=TRUE;
LIST @MARKETS.RAW.TICK_STAGE;
```

#### 4c. Bulk load via COPY INTO

```sql
COPY INTO MARKETS.RAW.TICKS (ticker, ts, price, volume, src_file)
FROM (
  SELECT $1, $2, $3, $4, METADATA$FILENAME
  FROM @MARKETS.RAW.TICK_STAGE
)
PATTERN = '.*ticks_.*[.]csv[.]gz'
ON_ERROR = CONTINUE;

SELECT COUNT(*), MIN(ts), MAX(ts) FROM MARKETS.RAW.TICKS;
```

#### 4d. Define a Snowpipe

```sql
CREATE OR REPLACE PIPE MARKETS.RAW.TICK_PIPE
  AUTO_INGEST = FALSE   -- TRUE requires external S3 stage + SQS
AS
COPY INTO MARKETS.RAW.TICKS (ticker, ts, price, volume, src_file)
FROM (
  SELECT $1, $2, $3, $4, METADATA$FILENAME
  FROM @MARKETS.RAW.TICK_STAGE
)
PATTERN = '.*ticks_.*[.]csv[.]gz';

SHOW PIPES;
DESC PIPE MARKETS.RAW.TICK_PIPE;
```

**What to notice**: `DESC PIPE` shows a `notification_channel` (real SQS ARN with auto-ingest). Pipe runs **serverless** — no warehouse, billed per file.

### Phase 5 — Streams + Tasks (60 min)

#### 5a. Curated table + clustering key

```sql
USE SCHEMA MARKETS.CURATED;
USE WAREHOUSE WH_TRANSFORM;

CREATE OR REPLACE TABLE DAILY_OHLCV (
  ticker      STRING,
  trade_date  DATE,
  open_px     NUMBER(12,4),
  high_px     NUMBER(12,4),
  low_px      NUMBER(12,4),
  close_px    NUMBER(12,4),
  volume      NUMBER(18,0),
  updated_ts  TIMESTAMP_LTZ DEFAULT CURRENT_TIMESTAMP()
)
CLUSTER BY (trade_date, ticker);
```

#### 5b. Stream on raw ticks

```sql
CREATE OR REPLACE STREAM MARKETS.RAW.TICKS_STREAM
  ON TABLE MARKETS.RAW.TICKS
  APPEND_ONLY = TRUE
  SHOW_INITIAL_ROWS = TRUE;

SELECT COUNT(*) FROM MARKETS.RAW.TICKS_STREAM;
```

#### 5c. Task to consume the stream

```sql
CREATE OR REPLACE TASK MARKETS.CURATED.BUILD_OHLCV
  WAREHOUSE = WH_TRANSFORM
  SCHEDULE = '1 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('MARKETS.RAW.TICKS_STREAM')
AS
MERGE INTO MARKETS.CURATED.DAILY_OHLCV t
USING (
  SELECT
    ticker,
    DATE(ts)                                 AS trade_date,
    MIN_BY(price, ts)                        AS open_px,
    MAX(price)                               AS high_px,
    MIN(price)                               AS low_px,
    MAX_BY(price, ts)                        AS close_px,
    SUM(volume)                              AS volume
  FROM MARKETS.RAW.TICKS_STREAM
  GROUP BY ticker, DATE(ts)
) s
ON t.ticker = s.ticker AND t.trade_date = s.trade_date
WHEN MATCHED THEN UPDATE SET
  high_px    = GREATEST(t.high_px, s.high_px),
  low_px     = LEAST(t.low_px, s.low_px),
  close_px   = s.close_px,
  volume     = t.volume + s.volume,
  updated_ts = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN INSERT
  (ticker, trade_date, open_px, high_px, low_px, close_px, volume)
VALUES
  (s.ticker, s.trade_date, s.open_px, s.high_px, s.low_px, s.close_px, s.volume);

-- Tasks are created SUSPENDED — must resume
ALTER TASK MARKETS.CURATED.BUILD_OHLCV RESUME;

EXECUTE TASK MARKETS.CURATED.BUILD_OHLCV;

SELECT * FROM MARKETS.CURATED.DAILY_OHLCV ORDER BY ticker, trade_date;
SELECT COUNT(*) FROM MARKETS.RAW.TICKS_STREAM;  -- should be 0
```

**What to notice**:
- Stream offset advanced after the MERGE consumed it.
- `WHEN SYSTEM$STREAM_HAS_DATA(...)` makes the task a no-op when empty — no wasted credits.

### Phase 6 — Clustering & micro-partitions (30 min)

Force a bigger dataset to see clustering behavior:

```sql
INSERT INTO MARKETS.RAW.TICKS (ticker, ts, price, volume, src_file)
SELECT
  CASE UNIFORM(1, 5, RANDOM()) WHEN 1 THEN 'AAPL' WHEN 2 THEN 'MSFT'
       WHEN 3 THEN 'NVDA' WHEN 4 THEN 'GOOGL' ELSE 'AMZN' END,
  DATEADD(SECOND, UNIFORM(0, 86400, RANDOM()),
          DATEADD(DAY, -UNIFORM(0, 365, RANDOM()), CURRENT_TIMESTAMP())),
  UNIFORM(50, 1500, RANDOM())::NUMBER(12,4),
  UNIFORM(100, 5000, RANDOM()),
  'synthetic'
FROM TABLE(GENERATOR(ROWCOUNT => 5000000));

EXECUTE TASK MARKETS.CURATED.BUILD_OHLCV;

SELECT SYSTEM$CLUSTERING_INFORMATION('MARKETS.CURATED.DAILY_OHLCV', '(trade_date, ticker)');
```

**What to notice**: The JSON output shows `average_overlaps`, `average_depth`, partition counts. Lower depth = better clustering.

### Phase 7 — Time Travel & UNDROP (20 min)

```sql
-- Capture current state
SELECT COUNT(*) FROM MARKETS.CURATED.DAILY_OHLCV;
SET t0 = (SELECT CURRENT_TIMESTAMP());

-- "Accidentally" wipe data
DELETE FROM MARKETS.CURATED.DAILY_OHLCV WHERE ticker = 'AAPL';
SELECT COUNT(*) FROM MARKETS.CURATED.DAILY_OHLCV WHERE ticker = 'AAPL';  -- 0

-- Recover via Time Travel
SELECT COUNT(*) FROM MARKETS.CURATED.DAILY_OHLCV AT(TIMESTAMP => $t0) WHERE ticker = 'AAPL';

-- Restore
INSERT INTO MARKETS.CURATED.DAILY_OHLCV
SELECT * FROM MARKETS.CURATED.DAILY_OHLCV AT(TIMESTAMP => $t0) WHERE ticker = 'AAPL';

-- Now drop the whole table and undrop
DROP TABLE MARKETS.CURATED.DAILY_OHLCV;
SHOW TABLES HISTORY IN SCHEMA MARKETS.CURATED;
UNDROP TABLE MARKETS.CURATED.DAILY_OHLCV;
SELECT COUNT(*) FROM MARKETS.CURATED.DAILY_OHLCV;
```

**What to notice**: `SHOW TABLES HISTORY` reveals the dropped-but-recoverable table. After `DATA_RETENTION_TIME_IN_DAYS` elapses, only Fail-safe (Snowflake support) can restore it.

### Phase 8 — Secure Data Sharing (30 min)

```sql
USE ROLE ACCOUNTADMIN;
USE SCHEMA MARKETS.SHARED;

-- Secure view to expose
CREATE OR REPLACE SECURE VIEW V_DAILY_OHLCV AS
SELECT ticker, trade_date, open_px, high_px, low_px, close_px, volume
FROM MARKETS.CURATED.DAILY_OHLCV;

CREATE SHARE IF NOT EXISTS MARKETS_SHARE;
GRANT USAGE ON DATABASE MARKETS TO SHARE MARKETS_SHARE;
GRANT USAGE ON SCHEMA MARKETS.SHARED TO SHARE MARKETS_SHARE;
GRANT SELECT ON VIEW MARKETS.SHARED.V_DAILY_OHLCV TO SHARE MARKETS_SHARE;

SHOW SHARES;

-- Create reader account (billed under your account)
CREATE MANAGED ACCOUNT RESEARCH_READER
  ADMIN_NAME = 'reader_admin',
  ADMIN_PASSWORD = '<StrongPassword!2026>',
  TYPE = READER;

SHOW MANAGED ACCOUNTS;

-- Grab the account locator, then:
ALTER SHARE MARKETS_SHARE ADD ACCOUNTS = <reader_account_locator>;
```

In the reader account as `reader_admin`:

```sql
CREATE DATABASE MARKETS_FROM_PROVIDER FROM SHARE <provider_account>.MARKETS_SHARE;
GRANT IMPORTED PRIVILEGES ON DATABASE MARKETS_FROM_PROVIDER TO ROLE PUBLIC;
SELECT * FROM MARKETS_FROM_PROVIDER.SHARED.V_DAILY_OHLCV LIMIT 10;
```

**What to notice**: Zero data movement. Reader queries against producer's micro-partitions directly. Same region = free.

### Phase 9 — Cleanup (5 min)

```sql
USE ROLE ACCOUNTADMIN;
DROP MANAGED ACCOUNT RESEARCH_READER;
DROP SHARE MARKETS_SHARE;
ALTER TASK MARKETS.CURATED.BUILD_OHLCV SUSPEND;
ALTER WAREHOUSE WH_INGEST SUSPEND;
ALTER WAREHOUSE WH_TRANSFORM SUSPEND;
ALTER WAREHOUSE WH_BI SUSPEND;
-- DROP DATABASE MARKETS;  -- uncomment when done
```

---

## 5. After-Lab Self-Check

If you can explain these out loud to a whiteboard, you're SnowPro Core-ready on these topics:

- [ ] When to scale-up a warehouse vs. add clusters, and how billing differs
- [ ] What a stream offset is and what advances it
- [ ] How `SYSTEM$STREAM_HAS_DATA` saves credits in a scheduled task
- [ ] What `FUTURE GRANT` covers and what it doesn't (existing objects)
- [ ] Why `SECURE VIEW` matters for sharing (vs. regular view)
- [ ] What happens to data after Time Travel expires but before Fail-safe expires
- [ ] Why `AUTO_INGEST = TRUE` needs an external (S3/Azure/GCS) stage
- [ ] What `CLUSTER BY` does and does *not* do (it's not a partition definition)

After this, run a practice exam cold and you'll see which of the remaining 30% you need to drill.

---

## 6. Two-Week Study Sprint

| Day | Focus |
|---|---|
| 1-3 | Warehouses + RBAC. Provision trial, run multi-cluster experiments, build role hierarchy. |
| 4-6 | Micro-partitions + clustering + Time Travel. Load 100M-row table, query with/without clustering, do an UNDROP. |
| 7-9 | Snowpipe + Streams + Tasks. Build a CDC pipeline: S3 -> Snowpipe -> Stream -> Task -> curated table. |
| 10-11 | Secure Data Sharing + Marketplace. Set up a share between two accounts (trial + reader account). |
| 12 | First practice exam cold. |
| 13-14 | Drill weak areas, second practice exam, book the real test. |

---

## 7. Exam Deep Dive — Sorted by Domain & Weight

### Exam Logistics

| Item | Value |
|---|---|
| Questions | 100 |
| Time | 115 minutes |
| Passing score | ~750 / 1000 (approx. 70-75%) |
| Question types | Multiple choice, multi-select |

### Domain Weights

| # | Domain | Weight | Key Topics |
|---|---|---|---|
| 1 | Snowflake AI Data Cloud Features | 25-30% | Architecture, editions, objects, data types |
| 2 | Account Access & Security | 20-25% | RBAC, network policies, MFA, encryption |
| 3 | Performance Concepts | 10-15% | Warehouses, caching, clustering, Query Profile |
| 4 | Data Loading & Unloading | 10-15% | Stages, COPY INTO, Snowpipe, file formats |
| 5 | Data Transformations | 15-20% | SQL, semi-structured, views, UDFs, stored procs |
| 6 | Data Protection & Sharing | 10-15% | Time Travel, fail-safe, cloning, shares |

**Study allocation guidance**: Spend ~50% of total prep time on Domains 1 and 2 (combined 45-55% of exam). Domains 3, 4, 6 are lighter weight but high-yield — concepts are concrete and questions are predictable. Domain 5 is broad; SQL fluency from your background carries most of it.

---

### Domain 1 — Snowflake AI Data Cloud Features (25-30%)

#### 1.1 Three-Layer Architecture

| Layer | Responsibility |
|---|---|
| **Cloud Services** | Authentication, metadata, query optimization, transaction mgmt, security, infrastructure. Stateful brain of Snowflake. |
| **Query Processing (Compute)** | Virtual warehouses (MPP clusters). Each warehouse is independent. |
| **Database Storage** | Micro-partitioned, columnar, compressed, encrypted; stored in cloud object storage (S3/Azure Blob/GCS). |

**Key trait**: Hybrid shared-disk + shared-nothing. Storage is centralized (all warehouses see the same data), compute is distributed and isolated per warehouse.

**Cloud Services layer is "free"** in the sense that it's bundled — but if Cloud Services consumption exceeds 10% of daily warehouse credits, you start paying for the excess.

#### 1.2 Editions

| Edition | What you get on top of the previous |
|---|---|
| **Standard** | Core: full SQL, encryption, Time Travel 0-1 day, Secure Data Sharing |
| **Enterprise** | Multi-cluster warehouses, 90-day Time Travel, Materialized Views, Search Optimization, Column-level Security, Dynamic Data Masking, Object Tagging, External Tokenization, Row Access Policies |
| **Business Critical** | HIPAA/PCI/FedRAMP, Tri-Secret Secure (customer-managed key), AWS PrivateLink / Azure Private Link, Database Failover/Failback |
| **VPS (Virtual Private Snowflake)** | Dedicated metadata store, fully isolated environment |

**Exam trap**: 90-day Time Travel requires **Enterprise+** AND **permanent** tables. Standard edition is capped at 1 day regardless.

#### 1.3 Object Hierarchy

```
Organization
 └── Account (per cloud + region)
      ├── Users, Roles, Warehouses, Resource Monitors, Network Policies, Shares  (account-level)
      └── Database
           └── Schema
                └── Tables, Views, Stages, Pipes, Streams, Tasks, Sequences, Functions, Procedures, File Formats
```

- Fully qualified name: `DATABASE.SCHEMA.OBJECT`
- Quoted identifiers (`"My Table"`) are case-sensitive; unquoted are folded to UPPER

#### 1.4 Table Types

| Type | Time Travel | Fail-safe | Use case |
|---|---|---|---|
| **Permanent** | 0-90 days | 7 days | Production |
| **Transient** | 0-1 day | None | Working/staging data; cheaper |
| **Temporary** | 0-1 day | None | Session-scoped; dropped at session end |
| **External** | None | None | Read-only over cloud storage |
| **Iceberg** (newer) | Depends on catalog | N/A | Open-table format, bring-own-storage |

#### 1.5 View Types

- **Standard view** — definition stored, evaluated at query time
- **Secure view** — definition hidden; no internal optimization details leak to consumer; required for most data sharing scenarios
- **Materialized view** (Enterprise+) — result is stored and auto-maintained; restricted (single table, limited aggregations, no joins)

#### 1.6 Data Types

| Category | Types |
|---|---|
| Numeric | `NUMBER(38,0)` default, `DECIMAL`, `INT`, `BIGINT`, `FLOAT`, `DOUBLE` |
| String/Binary | `VARCHAR` (16 MB max), `STRING`, `TEXT`, `BINARY`, `VARBINARY` |
| Date/Time | `DATE`, `TIME`, `TIMESTAMP_NTZ`, `TIMESTAMP_LTZ`, `TIMESTAMP_TZ` |
| Semi-structured | `VARIANT` (any JSON-like, 16 MB), `OBJECT`, `ARRAY` |
| Geospatial | `GEOGRAPHY`, `GEOMETRY` |
| Vector (AI) | `VECTOR(FLOAT, n)` for embeddings |

**Trap**: All `NUMBER` variants are stored identically — `INT`, `BIGINT`, etc. are just aliases for `NUMBER(38,0)`. No storage difference.

#### 1.7 AI / Cortex Features (newer; appearing on exam)

- **Cortex AI Functions**: `SNOWFLAKE.CORTEX.COMPLETE`, `SUMMARIZE`, `SENTIMENT`, `TRANSLATE`, `EXTRACT_ANSWER`, `EMBED_TEXT_768`
- **Cortex Search** — managed vector search service
- **Cortex Analyst** — natural language to SQL
- **Document AI** — extract structured data from docs
- **Snowflake Copilot** — in-Snowsight AI assistant
- **Snowpark Container Services** — run containers in Snowflake

**Common exam traps for Domain 1**:
- Edition feature mix-ups (Materialized Views = Enterprise; Tri-Secret = Business Critical)
- Transient tables having Fail-safe (they don't)
- Multi-cluster vs scale-up confusion (covered in Domain 3)

---

### Domain 2 — Account Access & Security (20-25%)

#### 2.1 Authentication Methods

| Method | Notes |
|---|---|
| Username/password | Default; can be disabled |
| MFA (Duo) | Built-in Duo integration; self-enrolled or admin-enforced |
| SSO / SAML 2.0 | Okta, Azure AD, ADFS, OneLogin, Ping, custom IdP |
| Federated auth | Via SAML or OAuth |
| Key pair auth | RSA key pairs; ideal for service accounts and connectors |
| OAuth | Snowflake OAuth or external (Okta, Azure AD) |
| SCIM | User/group provisioning from IdP |

**Trap**: MFA is provided by Duo Security and is included free. It can be made mandatory at the account or user level.

#### 2.2 Network Policies

- IP allowlists/blocklists using CIDR
- Applied at three levels: **Account**, **User**, **Security Integration**
- **Most specific wins**: user-level policy overrides account-level
- **AWS/Azure Private Link** (Business Critical+) for private network connectivity
- IPv4 only (historically); IPv6 in preview

#### 2.3 System Roles

| Role | Purpose |
|---|---|
| **ORGADMIN** | Org-level operations across accounts; create accounts |
| **ACCOUNTADMIN** | Top of account; should be limited to 2-3 users; cannot be revoked from itself |
| **SECURITYADMIN** | Manages users, roles, grants; can modify any grant via MANAGE GRANTS |
| **USERADMIN** | Subset of SECURITYADMIN: CREATE USER, CREATE ROLE |
| **SYSADMIN** | Create databases, warehouses; recommended parent for custom roles |
| **PUBLIC** | Implicit role for every user; default grants visible to all |

**Best practice**: Custom roles roll up to `SYSADMIN` so SYSADMIN can manage anything; `ACCOUNTADMIN` should never own production objects.

#### 2.4 RBAC Mechanics

- Privileges are granted to **roles**, never directly to users
- Users activate one role at a time via `USE ROLE`
- Roles form a **DAG** (typically tree)
- Inheritance: `GRANT ROLE child TO ROLE parent` — parent gets all child privileges
- `GRANT ROLE <role> TO USER <user>` — gives user ability to switch to it

**Privilege types**:

| Scope | Examples |
|---|---|
| Global / account | `CREATE DATABASE`, `CREATE WAREHOUSE`, `CREATE USER`, `MANAGE GRANTS`, `MONITOR USAGE` |
| Database | `USAGE`, `CREATE SCHEMA`, `MODIFY`, `MONITOR` |
| Schema | `USAGE`, `CREATE TABLE`, `CREATE VIEW`, `CREATE STAGE`, etc. |
| Object | `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `OWNERSHIP` |

#### 2.5 Future Grants

```sql
GRANT SELECT ON FUTURE TABLES IN SCHEMA X TO ROLE Y;
GRANT SELECT ON FUTURE VIEWS IN DATABASE D TO ROLE Y;
```

- Applies to objects **created after** the grant
- Does NOT retroactively apply to existing objects (use `ALL` for that)
- Heavily tested

#### 2.6 Ownership

- One owner per object (a role, not a user)
- Includes implicit `GRANT` rights
- Transferable: `GRANT OWNERSHIP ON <obj> TO ROLE <new_owner> REVOKE CURRENT GRANTS;`

#### 2.7 Managed Access Schemas

```sql
CREATE SCHEMA my_schema WITH MANAGED ACCESS;
```

- Only the schema owner (or roles with MANAGE GRANTS) can grant privileges on objects in the schema
- Prevents object owners from over-sharing

#### 2.8 Column-Level Security (Enterprise+)

- **Dynamic Data Masking**: a policy function returns masked value based on `CURRENT_ROLE()`, `INVOKER_ROLE()`, etc.
  ```sql
  CREATE MASKING POLICY mask_ssn AS (val STRING) RETURNS STRING ->
    CASE WHEN CURRENT_ROLE() IN ('PII_VIEWER') THEN val
         ELSE REGEXP_REPLACE(val, '.', '*') END;
  ALTER TABLE customers MODIFY COLUMN ssn SET MASKING POLICY mask_ssn;
  ```
- **External Tokenization** — call out to detokenization service

#### 2.9 Row Access Policies (Enterprise+)

```sql
CREATE ROW ACCESS POLICY rap_region AS (region STRING) RETURNS BOOLEAN ->
  EXISTS (SELECT 1 FROM user_region_map m
          WHERE m.user_name = CURRENT_USER() AND m.region = region);
```

- Filters rows based on session context
- Applied to tables/views

#### 2.10 Object Tagging (Enterprise+)

- Tags can be applied to almost any object
- Used for governance, cost allocation, and as policy inputs (masking based on tag)

#### 2.11 Encryption

- **AES-256** end-to-end (in-transit TLS, at-rest)
- **Hierarchical key model**: root key → account master key → table master key → file keys
- Automatic key rotation every **30 days** for active keys
- Annual rekeying of older data (Enterprise+)
- **Tri-Secret Secure** (Business Critical+): customer-managed key in cloud KMS combined with Snowflake-managed keys; Snowflake cannot decrypt without customer KMS

#### 2.12 Account-Level Parameters Worth Knowing

| Parameter | Purpose |
|---|---|
| `MIN_DATA_RETENTION_TIME_IN_DAYS` | Account floor for Time Travel |
| `STATEMENT_TIMEOUT_IN_SECONDS` | Auto-cancel long queries |
| `STATEMENT_QUEUED_TIMEOUT_IN_SECONDS` | Auto-cancel queued queries |
| `CLIENT_SESSION_KEEP_ALIVE` | Sessions persist past 4h idle |
| `DATA_RETENTION_TIME_IN_DAYS` | Default for new objects |

**Common exam traps for Domain 2**:
- ACCOUNTADMIN can be revoked — false; it can't be removed from itself
- Network policies can blocklist a specific user — true, at user level
- Mandatory MFA is per-user or per-account — both, via parameter
- Future grants apply to existing objects — false

---

### Domain 3 — Performance Concepts (10-15%)

#### 3.1 Warehouse Sizing

| Size | Servers | Credits/hr |
|---|---|---|
| XSMALL | 1 | 1 |
| SMALL | 2 | 2 |
| MEDIUM | 4 | 4 |
| LARGE | 8 | 8 |
| XLARGE | 16 | 16 |
| 2XLARGE | 32 | 32 |
| ... up to 6XLARGE | 512 | 512 |

**Doubling rule**: each size up doubles servers, doubles cost, roughly halves query time (for parallelizable work).

#### 3.2 Billing Model

- **Per-second** billing, **60-second minimum** on resume
- Suspended warehouses cost $0 (storage only)
- Auto-suspend recommendation: 60s for interactive, 300-600s for batch with frequent runs

#### 3.3 Scale-Up vs Multi-Cluster

| Need | Lever | Notes |
|---|---|---|
| One slow query | **Scale up** (bigger size) | More servers for one query |
| Many concurrent users | **Multi-cluster** (more clusters) | Each cluster runs queries independently |

**Multi-cluster (Enterprise+)**:
- `MIN_CLUSTER_COUNT`, `MAX_CLUSTER_COUNT`
- `SCALING_POLICY = STANDARD` (eager, adds clusters fast) or `ECONOMY` (waits 6 min before adding)

#### 3.4 Caching Layers (Top to Bottom = Fast to Slow)

| Layer | TTL | Lost when | Scope |
|---|---|---|---|
| **Result cache** | 24 hours (extended to 31 days if reused) | Underlying data changes; non-deterministic functions in query | Account-wide |
| **Local disk (warehouse SSD)** | Until warehouse suspends | Warehouse suspends/resizes | Per-warehouse |
| **Remote (storage)** | Persistent | Never | Account-wide |

**Result cache disqualifiers**: `CURRENT_TIMESTAMP()`, `CURRENT_DATE()`, `RANDOM()`, `UUID_STRING()`, sequences, external functions, masking policy / row access policy in play.

#### 3.5 Pruning & Clustering

- **Pruning** happens automatically based on micro-partition metadata (min/max per column)
- A query that filters on a well-clustered column scans far fewer partitions
- **Clustering key** is *not* a partition definition — it's a hint for auto-clustering
- Useful only for tables > ~1 TB

```sql
SELECT SYSTEM$CLUSTERING_INFORMATION('table', '(col1, col2)');
```

Look at `average_depth` — lower is better (1.0 = perfect).

#### 3.6 Search Optimization Service (Enterprise+)

- Per-table service for point lookups / `LIKE '%substring%'` / equality on high-cardinality columns
- Serverless billing
- Add: `ALTER TABLE t ADD SEARCH OPTIMIZATION;`

#### 3.7 Materialized Views (Enterprise+)

- Auto-maintained; serverless refresh credits
- Snowflake optimizer can transparently rewrite queries to use them
- Restricted: single base table, limited aggregation, no UDFs

#### 3.8 Query Profile

In Snowsight: History → click query → Query Profile

**Diagnostic signals**:
- **Bytes scanned** vs total — pruning effectiveness
- **Partitions scanned** vs total
- **Bytes spilled to local storage** — warehouse RAM too small (scale up)
- **Bytes spilled to remote storage** — much worse; warehouse way too small
- **Most expensive operator** — usually a join or scan
- **Exploding joins** — bad join cardinality

#### 3.9 Resource Monitors

```sql
CREATE RESOURCE MONITOR rm_prod
  WITH CREDIT_QUOTA = 1000
       FREQUENCY = MONTHLY
       START_TIMESTAMP = IMMEDIATELY
  TRIGGERS
    ON 75 PERCENT DO NOTIFY
    ON 100 PERCENT DO SUSPEND
    ON 110 PERCENT DO SUSPEND_IMMEDIATE;
```

- **NOTIFY** sends email to account admins (no action)
- **SUSPEND** stops new queries; running queries finish
- **SUSPEND_IMMEDIATE** aborts running queries
- Frequencies: DAILY, WEEKLY, MONTHLY, YEARLY, NEVER

**Common exam traps for Domain 3**:
- Result cache is per-warehouse — false, it's account-wide (Cloud Services layer)
- Local disk cache survives suspend — false, it's lost
- Clustering keys partition the table — false, they hint to auto-clustering
- Multi-cluster makes one query faster — false, it adds concurrency

---

### Domain 4 — Data Loading & Unloading (10-15%)

#### 4.1 Stage Types

| Type | Syntax | Use case |
|---|---|---|
| **User stage** | `@~` | Per-user, personal files |
| **Table stage** | `@%table_name` | Tied to specific table; can't be altered |
| **Named internal stage** | `@stage_name` | Reusable; supports file formats and copy options |
| **External stage** | `@stage_name` pointing to S3/Azure/GCS | Bring-your-own cloud storage |

#### 4.2 Storage Integrations

Recommended over inline credentials. Creates a trust relationship between Snowflake and your cloud IAM:

```sql
CREATE STORAGE INTEGRATION s3_int
  TYPE = EXTERNAL_STAGE
  STORAGE_PROVIDER = 'S3'
  ENABLED = TRUE
  STORAGE_AWS_ROLE_ARN = 'arn:aws:iam::123:role/snowflake_role'
  STORAGE_ALLOWED_LOCATIONS = ('s3://my-bucket/');
```

#### 4.3 File Formats

| Format | Notes |
|---|---|
| CSV | Default; configurable delimiter, encoding, escape |
| JSON | Loaded into `VARIANT`; supports `strip_outer_array` |
| Avro | Schema embedded |
| ORC | Columnar |
| Parquet | Columnar; `INFER_SCHEMA` supported |
| XML | Loaded into `VARIANT` |

**Compression**: gzip, bzip2, brotli, deflate, raw_deflate, zstd — auto-detected by extension.

#### 4.4 COPY INTO `<table>`

```sql
COPY INTO mytable (col1, col2)
FROM (
  SELECT $1, UPPER($2)
  FROM @stage/path/
)
FILE_FORMAT = (FORMAT_NAME = my_csv)
PATTERN = '.*[.]csv[.]gz'
ON_ERROR = CONTINUE   -- ABORT_STATEMENT (default), CONTINUE, SKIP_FILE, SKIP_FILE_n%
PURGE = FALSE          -- delete source after load
FORCE = FALSE          -- reload even if previously loaded
VALIDATION_MODE = RETURN_ERRORS;  -- dry-run
```

#### 4.5 Load History

- Snowflake tracks loaded files by name in metadata for **64 days**
- Re-running COPY skips files already loaded (unless `FORCE = TRUE`)
- View: `INFORMATION_SCHEMA.LOAD_HISTORY`, `SNOWFLAKE.ACCOUNT_USAGE.LOAD_HISTORY` (365 days)
- For Snowpipe: `SNOWFLAKE.ACCOUNT_USAGE.COPY_HISTORY`

#### 4.6 COPY INTO `<location>` (Unload)

```sql
COPY INTO @my_stage/exports/
FROM mytable
FILE_FORMAT = (TYPE = PARQUET)
MAX_FILE_SIZE = 100000000   -- 100 MB; max 5 GB
HEADER = TRUE
SINGLE = FALSE;             -- split into multiple files
```

#### 4.7 Snowpipe

**Auto-ingest** (recommended): cloud notification triggers ingestion.

```sql
CREATE PIPE my_pipe
  AUTO_INGEST = TRUE
  AS
  COPY INTO mytable FROM @ext_stage;
```

Then subscribe the pipe's `notification_channel` to S3 event notifications.

**REST API**: explicit `insertFiles` calls via the Snowpipe API.

**Billing**: serverless; per-file overhead charge + per-credit compute.

#### 4.8 Snowpipe Streaming

- Java SDK; row-level ingestion (no files)
- Sub-second latency
- Charged per row + per compute time

#### 4.9 File Sizing Best Practices

- **100-250 MB compressed** per file is optimal
- Avoid millions of tiny files (Snowpipe overhead dominates)
- Split files in parallel to maximize warehouse threads (one thread per file)

#### 4.10 Querying Files in Stages

```sql
SELECT $1::STRING AS ticker, $2::FLOAT AS price, METADATA$FILENAME, METADATA$FILE_ROW_NUMBER
FROM @stage/path/file.csv.gz
(FILE_FORMAT => my_csv);
```

`INFER_SCHEMA` works for Parquet, Avro, ORC.

#### 4.11 External Tables & Iceberg

- **External table**: read-only view over cloud storage; auto-refresh via notifications
- **Iceberg tables**: open-format; can be Snowflake-managed or externally-managed (e.g., Glue catalog)

**Common exam traps for Domain 4**:
- COPY INTO works without a warehouse — false (Snowpipe is serverless; COPY needs a warehouse)
- A user stage requires creation — false (`@~` exists automatically per user)
- `FORCE = TRUE` re-loads everything ignoring history — true
- Max file size for unload — 5 GB

---

### Domain 5 — Data Transformations (15-20%)

#### 5.1 Standard SQL

ANSI SQL compliant + Snowflake extensions:
- CTEs and recursive CTEs (`WITH RECURSIVE`)
- Window functions (`OVER (PARTITION BY ... ORDER BY ...)`)
- `QUALIFY` — filter on window function results
- `LATERAL` joins
- `PIVOT` / `UNPIVOT`
- `MERGE` for upserts

```sql
SELECT ticker, price, ROW_NUMBER() OVER (PARTITION BY ticker ORDER BY ts DESC) AS rn
FROM ticks
QUALIFY rn = 1;
```

#### 5.2 Semi-Structured Data (VARIANT)

```sql
SELECT
  data:user.name::STRING       AS user_name,
  data:user.email::STRING      AS email,
  data:events[0].type::STRING  AS first_event,
  ARRAY_SIZE(data:events)      AS event_count
FROM raw_json;
```

**FLATTEN**:

```sql
SELECT t.id, f.value:type::STRING AS event_type, f.value:ts::TIMESTAMP AS event_ts
FROM raw_json t,
     LATERAL FLATTEN(input => t.data:events) f;
```

**Functions**: `PARSE_JSON`, `TO_VARIANT`, `OBJECT_CONSTRUCT`, `ARRAY_CONSTRUCT`, `OBJECT_KEYS`, `GET_PATH`.

#### 5.3 Views vs Materialized Views

| Type | Stored | Refresh | Limits |
|---|---|---|---|
| Standard view | No | N/A (eval each time) | None |
| Secure view | No | N/A | None; definition hidden |
| Materialized view | Yes | Auto, serverless | Single table; restricted aggregations; no joins |

#### 5.4 UDFs (User-Defined Functions)

| Language | Notes |
|---|---|
| SQL | Scalar or table (UDTF); inline |
| JavaScript | Sandboxed |
| Python | Snowpark; up to 3.11 |
| Java | JAR uploaded to stage |
| Scala | Snowpark |

```sql
CREATE FUNCTION add_tax(price FLOAT, rate FLOAT)
RETURNS FLOAT
LANGUAGE SQL
AS $$ price * (1 + rate) $$;
```

- **Secure UDF** — hides definition; required for sharing
- **External Functions** — HTTP callout to AWS Lambda / Azure Function / GCP via API integration

#### 5.5 Stored Procedures

- Languages: **SQL Scripting**, JavaScript, Python, Java, Scala
- Can execute DDL/DML (UDFs cannot)
- **Caller's rights** vs **Owner's rights** — defines whose privileges are used at runtime
- Return scalar; can return tables via Snowpark

```sql
CREATE PROCEDURE refresh_mart()
RETURNS STRING
LANGUAGE SQL
EXECUTE AS OWNER
AS
$$
BEGIN
  TRUNCATE TABLE mart;
  INSERT INTO mart SELECT * FROM staging;
  RETURN 'OK';
END;
$$;
```

#### 5.6 Snowpark

- Client API in Python / Java / Scala
- DataFrame operations push down to Snowflake (no data movement)
- Snowpark UDFs, UDTFs, stored procedures
- **Snowpark Pandas** — pandas API on Snowflake
- **Snowpark Container Services** — run containerized workloads

#### 5.7 Streams (CDC)

| Stream Type | Tracks |
|---|---|
| Standard | Inserts, updates, deletes |
| Append-only | Inserts only (efficient on append-heavy tables) |
| Insert-only | For external tables |

- Stream offset advances when consumed inside a DML
- Multiple streams can exist on same table with independent offsets

#### 5.8 Tasks

- SQL-based scheduled jobs; CRON or `SCHEDULE = 'N MINUTE'`
- Standalone or **DAG** (`AFTER predecessor_task`)
- **Serverless tasks** (no warehouse needed; `USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE`)
- `SYSTEM$STREAM_HAS_DATA('stream')` predicate avoids no-op runs

```sql
CREATE TASK refresh_mart
  WAREHOUSE = wh_etl
  SCHEDULE = '5 MINUTE'
  AFTER ingest_task
WHEN SYSTEM$STREAM_HAS_DATA('my_stream')
AS
  CALL refresh_mart();
```

#### 5.9 Dynamic Tables (newer)

Declarative pipelines — specify target lag, Snowflake manages refresh:

```sql
CREATE DYNAMIC TABLE daily_ohlcv
  TARGET_LAG = '1 minute'
  WAREHOUSE = wh_transform
AS
SELECT ticker, DATE(ts) AS d, MAX(price) AS high, MIN(price) AS low
FROM raw.ticks GROUP BY 1, 2;
```

Replaces many Stream + Task patterns.

#### 5.10 Sequences

```sql
CREATE SEQUENCE seq1 START = 1 INCREMENT = 1;
SELECT seq1.NEXTVAL;
```

Not transactional; gaps are possible.

**Common exam traps for Domain 5**:
- UDFs can execute DDL — false (stored procs can; UDFs cannot)
- Materialized view supports joins — false
- Secure views can leak query plans — false (that's the whole point)
- Streams are physical copies of changed rows — false; they're metadata pointers + offset

---

### Domain 6 — Data Protection & Sharing (10-15%)

#### 6.1 Time Travel

| Edition | Max retention | Default |
|---|---|---|
| Standard | 1 day | 1 day |
| Enterprise+ | 90 days | 1 day |

Per object via `DATA_RETENTION_TIME_IN_DAYS`:

```sql
ALTER TABLE t SET DATA_RETENTION_TIME_IN_DAYS = 30;
```

Query syntax:

```sql
SELECT * FROM t AT(TIMESTAMP => '2026-05-15 10:00:00'::TIMESTAMP);
SELECT * FROM t AT(OFFSET => -60*5);  -- 5 minutes ago
SELECT * FROM t AT(STATEMENT => '<query_id>');
SELECT * FROM t BEFORE(STATEMENT => '<query_id>');

UNDROP TABLE t;
UNDROP SCHEMA s;
UNDROP DATABASE d;
```

#### 6.2 Fail-Safe

- **7 days**, non-configurable, starts after Time Travel expires
- Only **Snowflake support** can restore
- **Permanent tables only** — transient and temporary have no Fail-safe
- Billed as storage

#### 6.3 Zero-Copy Cloning

```sql
CREATE TABLE t_clone CLONE t;
CREATE TABLE t_clone CLONE t AT(TIMESTAMP => '2026-05-15 10:00'::TIMESTAMP);
CREATE DATABASE prod_clone CLONE prod;
```

- **Metadata-only** at clone time — zero additional storage
- **Copy-on-write**: storage grows when clone diverges from source
- Clone-able: database, schema, table, stage, stream, sequence, file format, task, pipe
- Stream clones don't carry the offset
- Can combine with Time Travel to clone a past state

#### 6.4 Replication & Failover (Business Critical+)

- **Database replication**: granular, near-real-time
- **Account replication**: replicates users, roles, warehouses, shares, etc.
- **Failover/Failback**: connection URLs update automatically when failover initiated
- Cross-region and cross-cloud supported

#### 6.5 Secure Data Sharing

**Mechanics**:
1. Provider creates a `SHARE` and grants `USAGE` / `SELECT` on objects to the share
2. Provider adds consumer account(s) to the share
3. Consumer creates a database **FROM SHARE** in their account
4. Consumer queries — data stays in provider's storage

```sql
-- Provider
CREATE SHARE my_share;
GRANT USAGE ON DATABASE marketdb TO SHARE my_share;
GRANT USAGE ON SCHEMA marketdb.public TO SHARE my_share;
GRANT SELECT ON VIEW marketdb.public.v_daily TO SHARE my_share;
ALTER SHARE my_share ADD ACCOUNTS = consumer_account_locator;

-- Consumer
CREATE DATABASE marketdb_shared FROM SHARE provider_account.my_share;
```

**Key facts**:
- Zero data copy; near-real-time
- Same region/cloud: free
- Cross-region/cloud: **auto-fulfillment** (replication) with cost
- Provider can revoke at any time
- Consumer cannot modify shared data

#### 6.6 Reader Accounts

- For consumers who don't have Snowflake
- Provider creates a managed account; provider pays for consumer's compute
- `CREATE MANAGED ACCOUNT ... TYPE = READER;`

#### 6.7 Marketplace & Listings

| Type | Visibility |
|---|---|
| **Public listing** | Discoverable in Marketplace; free or paid |
| **Private listing** | Targeted to specific consumers; common for B2B partnerships |
| **Direct share** | Between two specific Snowflake accounts; no listing |

#### 6.8 Data Clean Rooms (newer)

- Privacy-preserving collaboration
- Multiple parties analyze each other's data without raw access
- Built on shares + secure UDFs + masking

**Common exam traps for Domain 6**:
- Fail-safe is configurable — false
- Transient tables have Fail-safe — false
- Cloning copies storage — false (zero-copy)
- Consumer can write to a shared database — false (read-only)
- Cross-region share happens automatically and free — false (auto-fulfillment costs)

---

## 8. Last-Mile Exam Tips

- **Time budget**: 100 questions / 115 min = ~69 sec/question. Don't burn 3 min on one — flag and move on.
- **Multi-select**: how many to pick is stated. Read carefully.
- **Negative phrasing**: "which is NOT true" / "which CANNOT" — slow down.
- **Edition gating**: half the wrong answers are "this feature exists but not in this edition."
- **Defaults matter**: know defaults for `DATA_RETENTION_TIME_IN_DAYS` (1), `AUTO_SUSPEND` (600 in UI, varies via SQL), `ON_ERROR` (ABORT_STATEMENT).
- **Numeric thresholds**: 16 MB VARIANT/VARCHAR cap, 5 GB unload file max, 64-day load history, 7-day Fail-safe, 30-day key rotation, 24-hr result cache, 90-day Time Travel ceiling.

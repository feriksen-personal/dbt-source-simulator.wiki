# Use Cases & Platforms

This package acts as a **control plane** for managing demo and POC source data across multiple platforms, enabling various development, testing, and demonstration scenarios.

---

## Platform Overview

| Platform | Primary Use Case | Change Tracking | Lakeflow Connect | Asset Bundles | Cost |
|----------|------------------|:---------------:|:----------------:|:-------------:|:----:|
| **DuckDB (local)** | Local dev, CI/CD testing | ❌ | ❌ | ❌ | **Free** |
| **MotherDuck** | Collaborative dev, Asset Bundle testing | ❌ | ❌ | ✅ | Low |
| **Azure SQL** | CDC patterns, Lakeflow demos | ✅ | ✅ | ✅ | $$$ |

---

## Use Case 1: Local Development (DuckDB)

### Overview
Run complete dbt development workflows on your local machine with zero cloud dependencies.

### Key Benefits
- ✅ **Instant feedback** - No network latency, in-process database
- ✅ **Zero cloud costs** - No warehouse charges for development
- ✅ **Works offline** - Develop on planes, trains, coffee shops
- ✅ **Complete isolation** - Each developer has their own database

### Workflow
```bash
# Install package
dbt deps

# Load baseline data locally
dbt run-operation demo_load_baseline --profile demo_source

# Develop your dbt models against local DuckDB sources
dbt run --profile your_project

# Apply deltas to simulate business changes
dbt run-operation demo_apply_delta --args '{day: 1}' --profile demo_source
dbt run --profile your_project  # Test incremental models

# Reset when needed
dbt run-operation demo_reset --profile demo_source
```

### Profile Configuration
```yaml
# profiles.yml
demo_source:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: 'demo_source.duckdb'
```

### Best For
- Individual developer workflow
- Model development and iteration
- Quick prototyping
- Learning dbt patterns

---

## Use Case 2: CI/CD Pipeline Testing (DuckDB) 💰

### Overview
Run comprehensive test suites in CI/CD pipelines **without burning cloud credits**.

### The Problem with Cloud Testing
**Traditional approach (expensive):**
```
Developer pushes PR
  ↓
CI/CD spins up cloud warehouse  💰 $$$
  ↓
Runs dbt tests (5-10 minutes)  💰 $$$
  ↓
Tears down warehouse
  ↓
Repeats for every PR commit  💰 💰 💰
```

**Cost example:**
- 50 PRs/month × 10 min test runs × $2/hr warehouse = **$16.67/month**
- Scales linearly with team size and test frequency
- Annual waste: **$200+** for a small team

### The DuckDB Solution (free)
```
Developer pushes PR
  ↓
CI/CD uses DuckDB in-process  ✅ FREE
  ↓
Runs full test suite (2-3 minutes)  ✅ FREE
  ↓
Validates all models, tests, snapshots  ✅ FREE
  ↓
Only production deployment uses cloud  💰 (actual work)
```

### GitHub Actions Example
```yaml
# .github/workflows/dbt-test.yml
name: dbt Tests

on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install dbt
        run: |
          pip install dbt-core dbt-duckdb

      - name: Install dependencies
        run: dbt deps

      - name: Load demo source data
        run: dbt run-operation demo_load_baseline --profile demo_source

      - name: Run dbt models
        run: dbt run --profile your_project

      - name: Run dbt tests
        run: dbt test --profile your_project

      - name: Test incremental loads
        run: |
          dbt run-operation demo_apply_delta --args '{day: 1}' --profile demo_source
          dbt run --profile your_project --select state:modified+
          dbt test --profile your_project
```

### Benefits
- ✅ **Zero cloud costs** for testing
- ✅ **Faster execution** (no network overhead)
- ✅ **Consistent environment** (same DuckDB version every run)
- ✅ **No credentials management** (no cloud auth in CI)
- ✅ **Parallel test jobs** (no warehouse contention)

### Pattern: Dev → Test Locally → Deploy to Cloud
```
Development (local DuckDB)
  ↓
Pull Request → CI/CD tests (local DuckDB)  ✅ FREE
  ↓
Merge to main
  ↓
Deploy to production (cloud warehouse)  💰 Only when shipping
```

### Best For
- Cost-conscious teams
- Frequent PR testing
- Pre-production validation
- Open source dbt projects (limited CI budgets)

---

## Use Case 3: Collaborative Cloud Development (MotherDuck)

### Overview
Share cloud-based DuckDB databases across your team while maintaining DuckDB's simplicity and performance.

### Key Benefits
- ✅ **Shared databases** - Team collaboration without local sync issues
- ✅ **Cloud-based** - Access from anywhere
- ✅ **DuckDB compatibility** - Same queries, same adapter
- ✅ **Asset Bundle compatible** - Databricks can read from MotherDuck
- ✅ **Affordable** - Cheaper than full cloud warehouse

### Workflow
```bash
# Load baseline to shared MotherDuck database
dbt run-operation demo_load_baseline --profile demo_source_md

# Team members work against same data
dbt run --profile your_project_md

# Apply deltas visible to entire team
dbt run-operation demo_apply_delta --args '{day: 1}' --profile demo_source_md
```

### Profile Configuration
```yaml
# profiles.yml
demo_source_md:
  target: dev
  outputs:
    dev:
      type: duckdb
      path: 'md:my_database'  # MotherDuck connection
      token: "{{ env_var('MOTHERDUCK_TOKEN') }}"
```

### Databricks Asset Bundle Integration
```yaml
# databricks.yml
resources:
  pipelines:
    demo_ingestion:
      source: WORKSPACE
      catalog: main
      target: demo_sources
      libraries:
        - notebook:
            path: /Workspace/notebooks/ingest_from_motherduck.py
```

**Notebook example:**
```python
# Databricks notebook: ingest_from_motherduck.py
import duckdb

# Connect to MotherDuck
con = duckdb.connect('md:my_database')

# Read data
df = con.sql("SELECT * FROM jaffle_shop.customers").df()

# Write to Unity Catalog
spark.createDataFrame(df).write.mode("overwrite").saveAsTable("main.demo_sources.customers")
```

### Best For
- Distributed teams
- Databricks Asset Bundle testing
- Shared demo environments
- Training workshops (shared datasets)

---

## Use Case 4: Production Patterns & CDC (Azure SQL)

### Overview
Demonstrate production-grade patterns with Change Data Capture, incremental loads, and SCD Type 2 using Azure SQL with Change Tracking.

### Key Benefits
- ✅ **Change Tracking enabled** - Real CDC/incremental load patterns
- ✅ **Lakeflow Connect compatible** - Databricks native ingestion
- ✅ **Production-like** - Azure SQL mimics enterprise source systems
- ✅ **SCD Type 2 ready** - Track dimensional changes over time
- ✅ **POC environments** - Demonstrate full cloud integration

### Workflow
```bash
# Load baseline to Azure SQL
dbt run-operation demo_load_baseline --profile demo_source_azure

# Initial full load from Azure SQL
dbt run --profile your_project_azure

# Apply delta (simulates business activity)
dbt run-operation demo_apply_delta --args '{day: 1}' --profile demo_source_azure

# Incremental load captures only changes
dbt run --profile your_project_azure --select state:modified+
```

### Change Tracking Example
```sql
-- Azure SQL automatically tracks changes
SELECT
    ct.customer_id,
    c.first_name,
    c.last_name,
    ct.SYS_CHANGE_OPERATION  -- 'I' = Insert, 'U' = Update, 'D' = Delete
FROM CHANGETABLE(CHANGES jaffle_shop.customers, @last_sync_version) AS ct
LEFT JOIN jaffle_shop.customers c ON ct.customer_id = c.customer_id
WHERE ct.SYS_CHANGE_VERSION > @last_sync_version;
```

### Databricks Lakeflow Connect Integration
```python
# Databricks Lakeflow Connect configuration
from databricks import lakeflow

# Create connection to Azure SQL
lakeflow.create_connection(
    name="jaffle_shop_source",
    connection_type="sqlserver",
    properties={
        "host": "your-server.database.windows.net",
        "database": "master",
        "user": "sqladmin",
        "password_secret_scope": "demo-secrets",
        "password_secret_key": "azure-sql-password"
    }
)

# Create pipeline with CDC
lakeflow.create_pipeline(
    name="jaffle_shop_ingestion",
    source_connection="jaffle_shop_source",
    target_catalog="main",
    target_schema="bronze",
    tables=[
        {"source_table": "jaffle_shop.customers", "mode": "incremental"},
        {"source_table": "jaffle_shop.orders", "mode": "incremental"},
    ],
    enable_change_tracking=True
)
```

### Profile Configuration
```yaml
# profiles.yml
demo_source_azure:
  target: dev
  outputs:
    dev:
      type: sqlserver
      host: "{{ env_var('DEMO_SQL_SERVER') }}.database.windows.net"
      database: master
      user: "{{ env_var('DEMO_SQL_USER') }}"
      password: "{{ env_var('DEMO_SQL_PASSWORD') }}"
      schema: jaffle_shop
      encrypt: true
      trust_cert: false
```

### Best For
- CDC/incremental load demos
- SCD Type 2 workshops
- Lakeflow Connect demonstrations
- Enterprise POCs
- Customer presentations (cloud integration)

---

## Decision Guide: Which Platform Should I Use?

### Quick Decision Tree

**Q: Is this for local development only?**
- ✅ Yes → **DuckDB (local)**

**Q: Is this for CI/CD testing in GitHub Actions?**
- ✅ Yes → **DuckDB (local)** 💰 Save money!

**Q: Do you need team collaboration or Asset Bundles?**
- ✅ Yes, team collaboration → **MotherDuck**
- ✅ Yes, Asset Bundles only → **MotherDuck** or **Azure SQL**

**Q: Do you need to demonstrate CDC or Lakeflow Connect?**
- ✅ Yes → **Azure SQL**

**Q: Is cost a primary concern?**
- ✅ Yes → **DuckDB (local)** (free) or **MotherDuck** (low cost)
- ❌ No → **Azure SQL** (full features, higher cost)

### Platform Comparison by Feature

| Feature | DuckDB | MotherDuck | Azure SQL |
|---------|:------:|:----------:|:---------:|
| **Local development** | ✅ | ❌ | ❌ |
| **CI/CD testing** | ✅ | ⚠️ | ❌ |
| **Team collaboration** | ❌ | ✅ | ✅ |
| **Change Tracking** | ❌ | ❌ | ✅ |
| **Lakeflow Connect** | ❌ | ❌ | ✅ |
| **Asset Bundles** | ❌ | ✅ | ✅ |
| **Cost** | Free | $ | $$$ |
| **Setup complexity** | Easy | Medium | Hard |
| **Requires cloud** | No | Yes | Yes |

---

## Multi-Platform Workflows

### Example: Full Development Lifecycle

**Phase 1: Development (DuckDB)**
```bash
# Local iteration
dbt run-operation demo_load_baseline --profile demo_source_local
dbt run --profile my_project_local
dbt test --profile my_project_local
```

**Phase 2: CI/CD Validation (DuckDB)**
```yaml
# GitHub Actions runs automatically
# Uses DuckDB for cost-free testing
# See "Use Case 2" above for full example
```

**Phase 3: Team Review (MotherDuck)**
```bash
# Share demo with team
dbt run-operation demo_load_baseline --profile demo_source_md
dbt run --profile my_project_md
# Team accesses via shared MotherDuck connection
```

**Phase 4: Customer Demo (Azure SQL)**
```bash
# Production-like demo for customer
dbt run-operation demo_load_baseline --profile demo_source_azure
dbt run --profile my_project_azure
# Demonstrate CDC, Lakeflow Connect, full cloud integration
```

### Example: Cost-Optimized Testing Strategy

```
Development: DuckDB (local)        💰 $0
   ↓
PR Testing: DuckDB (CI/CD)         💰 $0
   ↓
Integration: MotherDuck (shared)   💰 $10/month
   ↓
Production: Cloud Warehouse        💰 Only for real workloads
```

**Savings:** 70-90% reduction in development/testing costs

---

## Platform-Specific Setup Guides

### DuckDB (Local)
See: [Getting Started](Getting-Started#duckdb-setup)

### MotherDuck
See: [Getting Started](Getting-Started#motherduck-setup) *(coming soon)*

### Azure SQL
See: [Getting Started](Getting-Started#azure-sql-setup) *(coming soon)*

---

## Frequently Asked Questions

### Can I use the same package for multiple platforms?
Yes! The same package works across all platforms. Just configure different profiles in your `profiles.yml`.

### Can I mix platforms in one workflow?
Yes! For example: develop locally (DuckDB), test in CI/CD (DuckDB), demo to customers (Azure SQL).

### Do the deltas work the same across platforms?
Yes. The same baseline and delta SQL files work identically on DuckDB, MotherDuck, and Azure SQL (when implemented).

### Which platform should I use for learning dbt?
**DuckDB (local)** - It's free, fast, and requires no setup beyond installing dbt-duckdb.

### Which platform saves the most money?
**DuckDB (local)** for development and testing. Only use cloud platforms when you need their specific features (CDC, Lakeflow, etc.).

---

## Next Steps

- **Ready to start?** → [Getting Started](Getting-Started)
- **Need operational details?** → [Operations Guide](Operations-Guide)
- **Want to see the data?** → [Data Schemas](Data-Schemas)
- **Need CI/CD examples?** → [CI/CD Integration](CI-CD-Integration) *(coming soon)*

---

**Back to [Home](Home)**

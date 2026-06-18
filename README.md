---
name: pgt-gold-program
description: >-
  Master orchestrator for PGT Gold Program skills. Routes to the correct sub-skill based on user intent.
  Covers new reports, enhancements, bug fixes, troubleshooting, schema evolution, optimization, and deployment.
  Trigger when user mentions PGT gold, PGT program, new PGT report, modify PGT, enhance PGT, fix PGT,
  PGT bug, PGT troubleshoot, add column PGT, PGT deploy, PGT optimize, PGT end to end, PGT lifecycle.
---

# 🏗️ PGT Gold Program — Master Orchestrator

> **This file is the entry point for ALL PGT Gold tasks.** It routes requests, enforces safety, defines execution order, and coordinates the 8 specialized sub-skills.

---

## 📐 Architecture

### Files in this skill

| File | Purpose |
|------|---------|
| `SKILL.md` | This file — master orchestrator and router |
| `parameters.md` | Environment config (NonProd/Prod), auto-resolved |
| `prompt_handbook.md` | 50+ ready-to-use sample prompts |

### Sub-skills (8 total)

| Skill | What It Does |
|-------|-------------|
| Model Generator | DDL, STTM, schema design |
| PySpark Code Generator | Build or modify notebooks |
| DQ Rule Builder | Data quality validation rules |
| Test Case Generator | Unit and regression tests |
| Documentation Autofill | Auto-generate pipeline docs |
| Deployment Manager | Deploy, promote, rollback |
| SQL Optimizer | Performance tuning |
| Impact Analyzer | Dependency tracing, troubleshooting |

### Output folders

| Folder | Contents |
|--------|----------|
| `Output/PGT_Gold_Models/` | DDL + STTM files |
| `Output/PGT_Notebooks/` | Production notebook (.py) |
| `Output/PGT_DQ_Rules/` | DQ validation notebooks |
| `Output/UnitTesting/` | Unit test notebooks |

---

## 🔄 How It Works

```mermaid
flowchart TD
    A[Session Start] -->|Copilot asks NonProd or Prod| B[Environment Locked]
    B --> C[User Prompt — natural language]
    C --> D{SKILL.md Router}
    D -->|New Report| E[Model → Code → DQ → Tests]
    D -->|Enhancement| F[Impact Analyzer → Code → Tests]
    D -->|Bug Fix| G[Impact Analyzer → Fix → Validate]
    D -->|Optimize| H[SQL Optimizer → Tests]
    E --> I[Load parameters.md]
    F --> I
    G --> I
    H --> I
    I --> J[Verify sources via MCP]
    J --> K{Missing info?}
    K -->|Yes| L[Copilot asks user]
    L --> J
    K -->|No| M[Generate output files]

    style A fill:#1e88e5,stroke:#1565c0,color:#fff
    style B fill:#1e88e5,stroke:#1565c0,color:#fff
    style C fill:#43a047,stroke:#2e7d32,color:#fff
    style D fill:#ff8f00,stroke:#e65100,color:#fff
    style E fill:#7b1fa2,stroke:#4a148c,color:#fff
    style F fill:#7b1fa2,stroke:#4a148c,color:#fff
    style G fill:#7b1fa2,stroke:#4a148c,color:#fff
    style H fill:#7b1fa2,stroke:#4a148c,color:#fff
    style I fill:#546e7a,stroke:#37474f,color:#fff
    style J fill:#00897b,stroke:#00695c,color:#fff
    style K fill:#ff8f00,stroke:#e65100,color:#fff
    style L fill:#e53935,stroke:#b71c1c,color:#fff
    style M fill:#43a047,stroke:#2e7d32,color:#fff
```

---

## 🎯 What User Provides vs. What Copilot Resolves

| | Who | What | When |
|---|---|---|---|
| 🟢 **Auto-resolved** | Copilot | Catalog, schema, ADLS path, CLI profile, MCP tool | From session profile (NonProd/Prod) |
| 🟡 **User provides** | User | Report name, source tables, columns, strategy | In prompt or when asked |
| 🔴 **User MUST provide** | User | SystemId, ReportingUnitId (Txn + Config), Source System Name | Always asked — NO defaults |
| 🔵 **Copilot discovers** | Copilot | Source table columns, data types, schema | Via `DESCRIBE TABLE` through MCP |

---

## 🔐 Safety Guardrails

| Action | Confirmation Required? |
|--------|----------------------|
| 🟢 `SELECT` / `DESCRIBE` / `SHOW` queries | No — read-only, auto-execute |
| 🟢 Export notebook to local | No — non-destructive |
| 🟢 Generate code/tests/docs to `Output/` | No — local files only |
| 🔴 `RESTORE TABLE ... TO VERSION AS OF` | **YES — always ask** |
| 🔴 `databricks workspace import --overwrite` | **YES — always ask** |
| 🔴 `DROP TABLE` / `DROP VIEW` | **YES — always ask** |
| 🔴 `databricks jobs run-now` (Prod) | **YES — always ask** |
| 🔴 `DELETE FROM` / `TRUNCATE TABLE` | **YES — always ask** |
| 🔴 Change merge strategy | **YES — requires business approval** |

> **Rule**: When in doubt, show what will happen and ask *"Shall I proceed?"*

---

## 📦 Skill Suite — Execution Order

### 🆕 New Report

```
① Model Generator → ② Code Generator → ③ DQ Rules → ④ Tests → ⑤ Docs → ⑥ Deploy
```

### 🔧 Enhancement / Change Request

```
① Impact Analyzer → ② Code Generator (modify) → ③ DQ (before/after) → ④ Tests (regression) → ⑤ Docs (update) → ⑥ Deploy
```

### 🐛 Bug Fix

```
① Impact Analyzer (troubleshoot) → ② Code Generator (fix) → ③ Tests (regression) → ④ DQ (validate) → ⑤ Deploy (hotfix)
```

### ⚡ Performance Optimization

```
① SQL Optimizer → ② Tests (equivalence) → ③ Deploy
```

### 🔄 Upstream Schema Change

```
① Impact Analyzer (trace) → ② Model Generator (evolve) → ③ Code Generator (modify) → ④ Tests (regression) → ⑤ Deploy
```

---

## 🗂️ Skill Reference

| # | Skill | Purpose | Triggers |
|---|-------|---------|----------|
| 🔍 1 | **pgt-impact-analyzer** | Blast radius, troubleshoot, dependencies | `impact`, `what uses`, `blast radius`, `troubleshoot`, `down` |
| 🔨 2 | **pgt-gold-model-generator** | DDL, STTM, ALTER TABLE | `model`, `DDL`, `schema`, `alter table`, `add column to table` |
| 💻 3 | **pgt-pyspark-code-generator** | New/modify/fix notebooks | `notebook`, `code`, `modify`, `add column`, `change filter`, `fix` |
| ✅ 4 | **pgt-dq-rule-builder** | DQ validation, before/after | `DQ`, `data quality`, `validate`, `before after` |
| 🧪 5 | **pgt-test-case-generator** | Unit tests, regression tests | `test`, `unit test`, `regression`, `test my change` |
| 📄 6 | **pgt-documentation-autofill** | Generate/update docs | `doc`, `document`, `update doc` |
| 🚀 7 | **pgt-deployment-manager** | Deploy, promote, rollback, hotfix | `deploy`, `promote`, `rollback`, `hotfix`, `register table` |
| ⚡ 8 | **pgt-sql-optimizer** | Optimize SQL performance | `optimize`, `slow`, `performance`, `timeout` |

---

## 🧭 Quick Router

| User Says | Workflow | Start With |
|-----------|----------|------------|
| "Build a new gold report" | 🆕 New | 🔨 Model Generator |
| "Add a column to Shipment History" | 🔧 Enhance | 🔍 Impact Analyzer |
| "Change the filter logic" | 🔧 Enhance | 💻 Code Generator |
| "Report showing 0 rows" | 🐛 Bug Fix | 🔍 Impact Analyzer |
| "Wrong numbers in freshness" | 🐛 Bug Fix | 🔍 Impact Analyzer |
| "Report is too slow" | ⚡ Optimize | ⚡ SQL Optimizer |
| "Silver column was renamed" | 🔄 Upstream | 🔍 Impact Analyzer |
| "Add a new source table" | 🔧 Enhance | 🔍 Impact Analyzer |
| "Create unit tests" | Any | 🧪 Test Generator |
| "Document this notebook" | Any | 📄 Documentation |
| "Deploy to Prod" | Any | 🚀 Deployment Manager |
| "What tables use this source?" | Any | 🔍 Impact Analyzer |

---

## ⚙️ Parameters

**Environment values** → auto-resolved from [`parameters.md`](pgt-gold-program/parameters.md):

| Parameter | Resolved From |
|-----------|---------------|
| `{GOLD_CATALOG}` | Session profile (NonProd/Prod) |
| `{GOLD_SCHEMA}` | Session profile |
| `{GOLD_VIEWS_SCHEMA}` | Session profile |
| `{SILVER_CATALOG}` | Session profile |
| `{ADLS_CONTAINER}` | Session profile |
| `{ADLS_FQDN}` | Session profile |
| `{ADLS_BASE_PATH}` | Session profile |
| `{WORKSPACE_PATH}` | Session profile |
| `{CLI_PROFILE}` | Session profile |
| `{MCP_TOOL}` | Session profile |

**Source system values** → 🔴 ALWAYS ask user (no defaults):

| Parameter | Must Come From User |
|-----------|-------------------|
| `{SYSTEM_ID}` | XTNDFSystemId |
| `{REPORTING_UNIT_TXN}` | XTNDFReportingUnitId (transactional) |
| `{REPORTING_UNIT_CFG}` | XTNDFReportingUnitId (config/master) |
| `{SOURCE_SYSTEM_NAME}` | Human-readable name |

---

## 📊 How Copilot Discovers Source Table Schema

When user mentions a table name (e.g., `xtnbusinessaddress`):

```
Step 1: Build path → {SILVER_CATALOG}.fdn_{domain}_view.{table_name}
        (If domain unknown → ask user or try common domains via MCP)

Step 2: Run → DESCRIBE TABLE {full_path}
        (Returns columns + data types)

Step 3: Use real schema in generated code
        (Never guesses columns)
```

---

## 📋 Sample Existing PGT Gold Reports(BY)

| Report | Table | Strategy |
|--------|-------|----------|
| Web Report Shipment History | `Web_Report_Shipment_History` | Overwrite |
| Inventory Holds Snapshot | `Inventory_Holds_Snapshot` | Overwrite + Archive |
| Web Report Handling Rates | `Web_Report_Handling_Rates` | Overwrite |
| Web Report Daily Transactions | `Web_Report_Daily_Transactions` | Overwrite |
| Trailer Activity Snapshot | `Trailer_activity_snapshot` | Overwrite + Archive |
| Trailer Safety Checks | `Trailer_Safety_Checks_Snapshot` | Overwrite |
| Hold Duration Snapshot | `Hold_Duration_Snapshot` | Append |
| National Inbound Snapshot | `NationalInboundSnapshot` | Overwrite |
| Cut Report | `Cut_Report` | Overwrite |
| SIR Load | `sir_loads` + `stranded_inventory` | Overwrite + Archive |
| RISK Load | `timing_risk` | Overwrite + Archive |
| STEP 8 (Freshness Score) | `freshness_score` | Append |
| Detention Charges | `Detention_Charges_Report` | Overwrite |
| ORDER RECON | `ORDER_RECON` | Overwrite |

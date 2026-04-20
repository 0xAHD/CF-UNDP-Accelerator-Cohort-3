# Cohort 3: Onchain Activity Dashboard

**SDG Blockchain Accelerator · Cardano Foundation × UNDP**

Prepared for: Cardano Foundation Leadership & Senior Stakeholders
Date: April 2026

---

## 1. Purpose

This proposal defines a **measurement layer** for the SDG Blockchain Accelerator's third cohort. It is not a generic analytics dashboard.

The objective is narrow and specific: determine whether accelerator projects are generating **real onchain activity on Cardano** (smart contract execution, token lifecycle events, and metadata-anchored actions) as opposed to passive wallet creation or simple ADA transfers.

Three questions drive the design:

1. **Are projects deploying and executing smart contracts?**
2. **Are real-world actions being recorded onchain?**
3. **Which projects are active, and which have stalled?**

If we cannot answer these cleanly, we cannot credibly report adoption to the Foundation, to UNDP, or to the broader ecosystem.

---

## 2. What We Measure (and What We Don't)

The dashboard deliberately excludes common vanity metrics. Wallet counts and ADA balances tell us almost nothing about whether a project is delivering utility.

| **We Track** | **We Ignore** |
|---|---|
| Smart contract executions (Plutus/Aiken) | Wallet creation counts |
| Mint and burn events (policy-level) | ADA balances or holdings |
| Metadata-tagged transactions | Simple ADA transfers |
| Failed transaction rates | Number of addresses |
| Settlement-like activity (composite KPI) | Social or off-chain metrics |

### Settlement-Like Activity: the Core KPI

This is a custom metric. A transaction qualifies as "settlement-like" when it includes **at least one** of:

- A smart contract execution (script witness present)
- A mint or burn event under a known policy ID
- A metadata entry under a project-registered metadata key

This composite signal approximates **real-world utility**: moments where something meaningful happened onchain, not just value movement. It is the primary indicator of project health.

---

## 3. Dashboard Structure

Seven sections. Each answers a specific question.

### Overview
Cohort-wide KPIs at a glance: total settlement-like transactions, active projects, contract calls this period, mint/burn volume.

### Project Performance
Per-project breakdown. Side-by-side comparison of contract activity, token events, and settlement counts. Sortable by time period.

### Contract Activity
Execution counts per script hash. Success vs. failure rates. Trend lines per project.

### Token Activity
Mint and burn events per policy ID. Net supply changes. Activity frequency.

### Settlement-Like Activity
The composite KPI view. Daily/weekly aggregation. Per-project contribution to total settlement volume.

### Health Status
Binary classification: **Active** (≥1 settlement-like tx in the trailing 30 days) vs. **Inactive**. Flag projects that have gone silent.

### Time to Mainnet
Days from cohort start date to first settlement-like transaction on mainnet. The core accelerator metric. This is what the program is designed to shorten.

---

## 4. Dashboard Mock (Textual)

```
┌─────────────────────────────────────────────────────────────────┐
│  COHORT 3 | ONCHAIN ACTIVITY DASHBOARD                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ SETTL TX │  │ ACTIVE   │  │ CONTRACT │  │ AVG DAYS │       │
│  │  1,284   │  │  7 / 10  │  │  CALLS   │  │ TO MAIN- │       │
│  │ (+12% ▲) │  │ PROJECTS │  │   843    │  │ NET: 47  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│                                                                 │
│  ── PROJECT PERFORMANCE ──────────────────────────────────────  │
│                                                                 │
│  Project          │ Contracts │ Mints │ Settl. TX │ Status     │
│  ─────────────────┼───────────┼───────┼───────────┼──────────  │
│  AgriTrace        │      312  │   89  │      401  │ ● Active   │
│  HealthChain      │      198  │  214  │      412  │ ● Active   │
│  EduCred          │        -  │  138  │      179  │ ● Active   │
│  LandRegistry     │      292  │    -  │      292  │ ● Active   │
│  SupplyVerify     │        0  │    0  │        0  │ ○ Inactive │
│  ...              │           │       │           │            │
│                                                                 │
│  ── SETTLEMENT-LIKE ACTIVITY (30d) ───────────────────────────  │
│                                                                 │
│  ▓▓▓▓▓▓▓▓▓▓▓▓░░░░░▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  daily bars │
│                                                                 │
│  ── CONTRACT HEALTH ──────────────────────────────────────────  │
│                                                                 │
│  Success rate: 94.2%    Failed TX this period: 52              │
│  Most active script: AgriTrace validator (312 calls)           │
│                                                                 │
│  ── TIME TO MAINNET ──────────────────────────────────────────  │
│                                                                 │
│  AgriTrace: 31d  HealthChain: 38d  EduCred: 52d               │
│  LandRegistry: 44d  SupplyVerify: -                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Requirements from Projects

Each project must provide data before dashboard inclusion. The settlement definition is always required. For onchain identifiers, **at least one** of the three below must be provided, but projects should register all that apply.

### 5.1 Script Hash

**What:** The hash(es) of deployed Plutus/Aiken validator scripts.
**Why:** The only way to attribute contract executions on Cardano to a specific project. Without it, we see activity but cannot identify whose it is.
**Format:** `script_hash`, 56-character hex string. Multiple hashes accepted.
**Required if:** The project uses smart contracts.

### 5.2 Policy ID

**What:** The minting policy ID(s) for any tokens the project creates.
**Why:** Required to track mint/burn events. Multiple policy IDs are common; all must be registered.
**Format:** `policy_id`, 56-character hex string. Multiple IDs accepted.
**Required if:** The project mints or burns tokens.

### 5.3 Metadata Key

**What:** The integer key(s) the project uses in transaction metadata.
**Why:** Some projects anchor data via metadata rather than (or in addition to) smart contracts. This lets us capture that activity.
**Format:** Integer key + brief description of the schema. (Stored as varchar on Dune.)
**Example:** Key `1904`, JSON payload containing `{"action": "certificate_issued", "id": "..."}`.
**Required if:** The project writes structured data to transaction metadata.

### 5.4 Settlement Definition (Always Mandatory)

**What:** A plain-language definition of what counts as a "settlement" for this project.
**Why:** Settlement-like activity is our primary KPI. Each project's real-world action looks different: a land title registration, a credential issuance, a supply chain checkpoint. We need the project to define it so we count correctly.
**Example:** *"A settlement occurs when a new land parcel certificate is minted and the validator confirms boundary coordinates."*

### 5.5 Intake Process

Data collection happens during Week 1 of implementation. The process:

1. Each project receives a structured intake form (shared Google Sheet or YAML template) requesting their script hashes, policy IDs, metadata keys, and settlement definition.
2. The accelerator program lead is responsible for distribution and follow-up.
3. Submissions are validated by the data lead: script hashes are checked against mainnet via Blockfrost, policy IDs are confirmed against known mint events.
4. Projects that do not respond within 5 business days are marked as "Pending intake" and excluded from the dashboard until resolved.
5. When a project redeploys a validator or introduces a new policy ID post-launch, they submit an update through the same form. The registry table is updated and queries automatically pick up the new identifiers.

No data, no dashboard entry. This is communicated to projects at cohort kickoff.

---

## 6. Worked Example: AgriTrace

To make the framework concrete, here is how a single project flows through the system.

**Intake:** AgriTrace registers two script hashes (`SCRIPT_HASH_1A` for their land validator, `SCRIPT_HASH_1B` for their dispute resolution contract), one policy ID (`POLICY_ID_1` for parcel certificates), and metadata key `1904`. Their settlement definition: *"A settlement occurs when a new land parcel certificate is minted and the validator confirms boundary coordinates."*

**Day 31 post-cohort start:** A farmer in rural Kenya registers a land parcel. The transaction hits mainnet:
- The land validator (`SCRIPT_HASH_1A`) executes successfully (appears in `cardano.transaction_scripts` with `purpose = 'spend'`)
- A parcel certificate NFT is minted under `POLICY_ID_1` (appears in `cardano.asset_mint`)
- Metadata key `1904` carries the parcel coordinates (appears in `cardano.transaction_metadata`)

**Dashboard impact:**
- **Overview:** Settlement count increments by 1. Contract calls increment by 1. Mint events increment by 1.
- **Project Performance:** AgriTrace row updates across all three columns.
- **Settlement-Like Activity:** This single transaction fires all three signal types. After deduplication, it counts as 1 settlement with signals `['contract_execution', 'mint_burn', 'metadata_event']`.
- **Health Status:** AgriTrace remains Active.
- **Time to Mainnet:** Locked at 31 days (first settlement already recorded).

This is what real adoption looks like in the data: a verifiable, multi-signal transaction tied to a specific real-world action.

---

## 7. Architecture Note

```
  ┌─────────────────┐                     ┌──────────────────┐
  │   Cardano        │  indexed directly   │   Dune Analytics  │
  │   Mainnet        │────────────────────▶│   (reporting)     │
  └─────────────────┘                     └──────────────────┘

  ┌─────────────────┐     ┌─────────────────────┐
  │   Cardano        │     │   Blockfrost /       │
  │   Testnet        │────▶│   Custom Indexer     │
  │   (preview/      │     │   (dev tracking      │
  │    preprod)      │     │    only - not in     │
  └─────────────────┘     │    official KPIs)    │
                          └─────────────────────┘
```

**Dune Analytics** operates exclusively on Cardano mainnet data. This is the production reporting layer. All KPIs, trends, and project comparisons run here.

**Testnet activity** (pre-mainnet, preview, preprod) is tracked via Blockfrost API or a lightweight custom indexer. This is useful during project development but does not feed into the official dashboard.

**Why this matters:** Projects still in testnet will appear as "Inactive" on the dashboard. This is intentional. It creates a clear signal for when projects cross from development to real-world deployment.

---

## 8. Technical Appendix

All queries below use DuneSQL syntax against Cardano tables available on Dune. Placeholder values (`PROJECT_1`, `SCRIPT_HASH_1`, etc.) should be replaced with actual registered data. Table and column names are based on the current Dune Cardano schema (`cardano.transaction`, `cardano.transaction_scripts`, `cardano.asset_mint`, `cardano.transaction_metadata`).

### 7.1 Project Registry Tables

Projects typically deploy multiple contracts and use multiple policy IDs. The registry is normalized: one row per identifier, not per project.

```sql
-- Core project table
CREATE OR REPLACE TABLE dune.sdg_accelerator.cohort3_projects AS
SELECT * FROM (
    VALUES
        ('PROJECT_1', 'AgriTrace',    DATE '2026-02-01'),
        ('PROJECT_2', 'HealthChain',  DATE '2026-02-01'),
        ('PROJECT_3', 'EduCred',      DATE '2026-02-01'),
        ('PROJECT_4', 'LandRegistry', DATE '2026-02-01')
) AS t(project_id, project_name, cohort_start_date)
```

```sql
-- Onchain identifiers: one row per identifier per project
CREATE OR REPLACE TABLE dune.sdg_accelerator.cohort3_identifiers AS
SELECT * FROM (
    VALUES
        ('PROJECT_1', 'script_hash',  'SCRIPT_HASH_1A'),
        ('PROJECT_1', 'script_hash',  'SCRIPT_HASH_1B'),
        ('PROJECT_1', 'policy_id',    'POLICY_ID_1'),
        ('PROJECT_1', 'metadata_key', '1904'),
        ('PROJECT_2', 'script_hash',  'SCRIPT_HASH_2'),
        ('PROJECT_2', 'policy_id',    'POLICY_ID_2A'),
        ('PROJECT_2', 'policy_id',    'POLICY_ID_2B'),
        ('PROJECT_2', 'metadata_key', '1905'),
        ('PROJECT_3', 'policy_id',    'POLICY_ID_3'),
        ('PROJECT_3', 'metadata_key', '1906'),
        ('PROJECT_4', 'script_hash',  'SCRIPT_HASH_4'),
        ('PROJECT_4', 'metadata_key', '1907')
) AS t(project_id, identifier_type, identifier_value)
```

Note: EduCred has no script hash (metadata + mint only). LandRegistry has no policy ID (contract + metadata only). Both are valid configurations.

**Script versioning:** When a project redeploys a validator (new script hash) or introduces a new policy ID, a new row is added to the identifiers table. Old identifiers are kept so historical activity remains attributed. The intake process (Section 5.5) covers how updates are submitted.

### 7.2 Smart Contract Activity

```sql
-- Contract executions per project, daily
-- Filters to purpose = 'spend' to avoid double-counting minting policy scripts
SELECT
    p.project_name,
    DATE_TRUNC('day', t.block_time)      AS activity_date,
    COUNT(*)                              AS execution_count,
    SUM(CASE WHEN NOT t.is_invalid THEN 1 ELSE 0 END) AS successful,
    SUM(CASE WHEN t.is_invalid THEN 1 ELSE 0 END)     AS failed
FROM cardano.transaction t
INNER JOIN cardano.transaction_scripts ts
    ON t.tx_hash = ts.tx_hash
INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
    ON ts.script_hash = i.identifier_value
    AND i.identifier_type = 'script_hash'
INNER JOIN dune.sdg_accelerator.cohort3_projects p
    ON i.project_id = p.project_id
WHERE ts.purpose = 'spend'
    AND t.block_time >= DATE '2026-01-01'
GROUP BY p.project_name, DATE_TRUNC('day', t.block_time)
ORDER BY activity_date DESC
```

### 7.3 Mint / Burn Tracking

```sql
-- Token mint and burn events per project
SELECT
    p.project_name,
    DATE_TRUNC('week', am.block_time)    AS activity_week,
    SUM(CASE WHEN am.quantity > 0 THEN 1 ELSE 0 END)  AS mint_count,
    SUM(CASE WHEN am.quantity < 0 THEN 1 ELSE 0 END)  AS burn_count,
    SUM(am.quantity)                      AS net_supply_change
FROM cardano.asset_mint am
INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
    ON am.policy_id = i.identifier_value
    AND i.identifier_type = 'policy_id'
INNER JOIN dune.sdg_accelerator.cohort3_projects p
    ON i.project_id = p.project_id
WHERE am.block_time >= DATE '2026-01-01'
GROUP BY p.project_name, DATE_TRUNC('week', am.block_time)
ORDER BY activity_week DESC
```

### 7.4 Failed Transactions

```sql
-- Failed contract calls. Signals integration issues or bugs
-- Note: on Cardano, Phase-2 failures consume collateral, not the standard fee
SELECT
    p.project_name,
    t.tx_hash,
    t.block_time,
    t.fee_lovelace / 1e6                  AS proposed_fee_ada,
    t.total_collateral_lovelace / 1e6     AS collateral_consumed_ada
FROM cardano.transaction t
INNER JOIN cardano.transaction_scripts ts
    ON t.tx_hash = ts.tx_hash
INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
    ON ts.script_hash = i.identifier_value
    AND i.identifier_type = 'script_hash'
INNER JOIN dune.sdg_accelerator.cohort3_projects p
    ON i.project_id = p.project_id
WHERE t.is_invalid = TRUE
    AND ts.purpose = 'spend'
    AND t.block_time >= DATE '2026-01-01'
ORDER BY t.block_time DESC
LIMIT 100
```

### 7.5 Settlement-Like Activity (Composite KPI)

```sql
-- Union of all signals that qualify as settlement-like activity
WITH contract_settlements AS (
    SELECT
        p.project_name,
        t.tx_hash,
        t.block_time,
        'contract_execution' AS signal_type
    FROM cardano.transaction t
    INNER JOIN cardano.transaction_scripts ts
        ON t.tx_hash = ts.tx_hash
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON ts.script_hash = i.identifier_value
        AND i.identifier_type = 'script_hash'
    INNER JOIN dune.sdg_accelerator.cohort3_projects p
        ON i.project_id = p.project_id
    WHERE t.is_invalid = FALSE
        AND ts.purpose = 'spend'
        AND t.block_time >= DATE '2026-01-01'
),

mint_settlements AS (
    SELECT
        p.project_name,
        am.tx_hash,
        am.block_time,
        'mint_burn' AS signal_type
    FROM cardano.asset_mint am
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON am.policy_id = i.identifier_value
        AND i.identifier_type = 'policy_id'
    INNER JOIN dune.sdg_accelerator.cohort3_projects p
        ON i.project_id = p.project_id
    WHERE am.block_time >= DATE '2026-01-01'
),

metadata_settlements AS (
    SELECT
        p.project_name,
        tm.tx_hash,
        tm.block_time,
        'metadata_event' AS signal_type
    FROM cardano.transaction_metadata tm
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON tm.metadata_key = i.identifier_value
        AND i.identifier_type = 'metadata_key'
    INNER JOIN dune.sdg_accelerator.cohort3_projects p
        ON i.project_id = p.project_id
    WHERE tm.block_time >= DATE '2026-01-01'
)

-- Deduplicate: a single tx may fire multiple signals
SELECT
    project_name,
    tx_hash,
    block_time,
    ARRAY_AGG(DISTINCT signal_type) AS signals,
    DATE_TRUNC('day', block_time)   AS settlement_date
FROM (
    SELECT * FROM contract_settlements
    UNION ALL
    SELECT * FROM mint_settlements
    UNION ALL
    SELECT * FROM metadata_settlements
) combined
GROUP BY project_name, tx_hash, block_time
ORDER BY block_time DESC
```

### 7.6 Project Health Classification

```sql
-- Active vs Inactive, based on trailing 30-day settlement activity
-- Uses the full composite signal (contracts + mints + metadata)
WITH all_signals AS (
    SELECT i.project_id, t.tx_hash
    FROM cardano.transaction t
    INNER JOIN cardano.transaction_scripts ts ON t.tx_hash = ts.tx_hash
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON ts.script_hash = i.identifier_value AND i.identifier_type = 'script_hash'
    WHERE t.is_invalid = FALSE
        AND ts.purpose = 'spend'
        AND t.block_time >= CURRENT_DATE - INTERVAL '30' DAY

    UNION

    SELECT i.project_id, am.tx_hash
    FROM cardano.asset_mint am
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON am.policy_id = i.identifier_value AND i.identifier_type = 'policy_id'
    WHERE am.block_time >= CURRENT_DATE - INTERVAL '30' DAY

    UNION

    SELECT i.project_id, tm.tx_hash
    FROM cardano.transaction_metadata tm
    INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
        ON tm.metadata_key = i.identifier_value AND i.identifier_type = 'metadata_key'
    WHERE tm.block_time >= CURRENT_DATE - INTERVAL '30' DAY
),

settlement_counts AS (
    SELECT project_id, COUNT(DISTINCT tx_hash) AS settlement_tx_count
    FROM all_signals
    GROUP BY project_id
)

SELECT
    p.project_name,
    COALESCE(sc.settlement_tx_count, 0) AS settlements_30d,
    CASE
        WHEN COALESCE(sc.settlement_tx_count, 0) > 0 THEN 'Active'
        ELSE 'Inactive'
    END AS health_status
FROM dune.sdg_accelerator.cohort3_projects p
LEFT JOIN settlement_counts sc
    ON p.project_id = sc.project_id
ORDER BY settlements_30d DESC
```

### 7.7 Time to Mainnet

```sql
-- Days from cohort start to first settlement-like transaction
WITH first_settlement AS (
    SELECT
        signals.project_id,
        p.project_name,
        p.cohort_start_date,
        MIN(signals.block_time) AS first_mainnet_tx
    FROM (
        SELECT i.project_id, t.block_time
        FROM cardano.transaction t
        INNER JOIN cardano.transaction_scripts ts ON t.tx_hash = ts.tx_hash
        INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
            ON ts.script_hash = i.identifier_value AND i.identifier_type = 'script_hash'
        WHERE t.is_invalid = FALSE AND ts.purpose = 'spend'

        UNION

        SELECT i.project_id, am.block_time
        FROM cardano.asset_mint am
        INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
            ON am.policy_id = i.identifier_value AND i.identifier_type = 'policy_id'

        UNION

        SELECT i.project_id, tm.block_time
        FROM cardano.transaction_metadata tm
        INNER JOIN dune.sdg_accelerator.cohort3_identifiers i
            ON tm.metadata_key = i.identifier_value AND i.identifier_type = 'metadata_key'
    ) signals
    INNER JOIN dune.sdg_accelerator.cohort3_projects p
        ON signals.project_id = p.project_id
    GROUP BY signals.project_id, p.project_name, p.cohort_start_date
)
SELECT
    project_name,
    cohort_start_date,
    first_mainnet_tx,
    DATE_DIFF('day', cohort_start_date, CAST(first_mainnet_tx AS DATE)) AS days_to_mainnet
FROM first_settlement
ORDER BY days_to_mainnet ASC
```

---

## 9. Implementation Sequence

| Phase | Scope | Duration |
|---|---|---|
| **1. Registry** | Collect script hashes, policy IDs, metadata keys from all Cohort 3 projects. Build registry table. | Week 1 |
| **2. Core Queries** | Deploy contract activity, mint/burn, and metadata queries on Dune. Validate against known transactions. | Week 2 |
| **3. Settlement KPI** | Build composite settlement query. Tune per-project definitions. | Week 3 |
| **4. Dashboard** | Assemble Dune dashboard with all seven sections. Internal review. | Week 4 |
| **5. Handoff** | Share with CF stakeholders. Iterate on presentation. Set up recurring reporting cadence. | Week 5 |

---

## 10. Reporting Cadence & Access

| Cadence | Deliverable | Audience |
|---|---|---|
| **Weekly** | Automated Dune dashboard refresh. No manual effort after setup. | Program team |
| **Biweekly** | Summary snapshot (2-page PDF or Slack post): active/inactive status, top movers, flags. | CF accelerator leads |
| **Monthly** | Full cohort report with trends, time-to-mainnet updates, and project-level commentary. | CF leadership, UNDP partners |
| **Ad hoc** | Deep-dive on any project upon request. All queries are parameterized. | Any stakeholder |

Dashboard access: Dune dashboards are public by default. If restricted access is needed, Dune Teams (paid tier) supports private dashboards with team-level permissions.

**Escalation trigger:** Any project that moves from Active to Inactive between two biweekly snapshots is flagged for program team follow-up.

**Automated alerts (Phase 5 option):** Dune supports query-based alerts that fire when a condition is met (e.g., a project's 7-day settlement count drops to zero). These can push to email or webhook (Slack, Discord). Worth configuring after the dashboard is stable to reduce manual monitoring.

### Cost & Access Tier

Seven parameterized queries running daily refreshes across 10+ projects will exceed Dune's free-tier execution limits. Expected requirements:

| Tier | Monthly Cost (approx.) | What it unlocks |
|---|---|---|
| **Dune Plus** | ~$350/mo | Unlimited executions, faster queries, CSV export |
| **Dune Teams** | ~$500/mo | Above + private dashboards, team permissions, API access |

If the dashboard must be restricted to CF stakeholders only, Teams is required. If public visibility is acceptable (common for ecosystem credibility), Plus is sufficient. Budget should be confirmed before Phase 4.

---

## 11. Limitations & Scope Boundaries

This dashboard measures onchain activity. It does not measure everything, and some gaps are intentional.

| **What this does NOT cover** | **Why** |
|---|---|
| Off-chain impact (users served, lives improved) | Requires separate M&E framework. Onchain data cannot measure social outcomes. |
| Testnet activity | Deliberately excluded. Testnet does not demonstrate production readiness. |
| L2 / sidechain activity | If a project operates on a Cardano sidechain or partner chain, those transactions are not visible on mainnet. Projects must flag this. |
| User-level attribution | Cardano's UTXO model does not map cleanly to "unique users." We track transactions, not individuals. |
| Quality of onchain data | We can verify that a transaction occurred, not that the data within it is accurate. Garbage-in remains possible. |

These boundaries should be stated up front in any presentation to avoid overpromising what the dashboard proves.

---

## 12. Why This Matters 

The accelerator's credibility depends on demonstrating that Cardano is being used, not just held, not just talked about.

Most blockchain ecosystem reports fall back on wallet counts, transaction volume, or TVL. These metrics are easily gamed and tell us nothing about whether real-world problems are being solved onchain.

This dashboard provides something different: **evidence of utility**. When a land title is registered via a smart contract, when a health credential is minted, when a supply chain checkpoint is recorded in metadata. Those are the moments that matter.

this creates:

- **A defensible adoption narrative.** Every claim is backed by onchain data, publicly verifiable.
- **Accountability for accelerator investments.** Projects that deploy and execute are visible. Projects that don't are equally visible.
- **A replicable framework.** The same measurement approach can extend to future cohorts, partner programs, and ecosystem-wide reporting.

Cardano's long-term positioning depends on real usage, not speculative activity. This dashboard is a step toward making that case with data.


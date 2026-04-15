# Regulatory Reporting AI Platform — Project Instructions

## Vision

Build an AI-powered platform that enables business users at a bank to author, manage, and execute regulatory reporting rules — without writing code. Rules are atomic, report-agnostic, and reusable across reports. Rendered report templates are filled automatically by executing rules and replacing embedded tokens.

---

## Core Architecture

### Three-layer model

```
Rule Library (flat, reusable)
        ↓
Token Mapping (rule × weighting factor → token)
        ↓
Template Engine (token substitution → rendered report)
```

**Rules** know nothing about reports. They are pure data filters with an aggregation output.  
**Token mappings** connect a rule's output to a specific cell in a specific report template, applying a transformation factor (run-off rate, haircut, inflow rate).  
**Templates** are the regulator's forms with embedded tokens like `<LCR_INFLOW_10_weighted>`. The engine replaces each token with the rule's computed value at render time.

---

## Module 1 — Rule Authoring Copilot

### Purpose
Allow business users (non-developers) to define reporting rules through natural language or a visual condition builder, with AI interpretation, ambiguity resolution, and regulatory grounding.

### User flow
1. User describes rule in natural language OR builds conditions visually
2. AI parses intent → produces a structured **Rule Card** (human-readable, not code)
3. AI flags ambiguities and asks for clarification before proceeding
4. User confirms the Rule Card
5. AI compiles to SQL and Python
6. Rule is tested against sample data
7. Conflict checker runs against existing rule library
8. Rule enters maker-checker approval workflow

### Rule Card schema
```json
{
  "rule_id": "RULE-014",
  "name": "Domestic bank receivables — performing",
  "section": "INFLOW",
  "conditions": [
    { "field": "Counterparty type", "op": "is", "value": "Domestic Bank" },
    { "field": "RBI license", "op": "is one of", "value": ["SCB", "SFB"] },
    { "field": "Residual maturity", "op": "less than", "value": 30, "unit": "days" },
    { "field": "Intragroup", "op": "is", "value": false },
    { "field": "Performance status", "op": "is", "value": "Performing" }
  ],
  "aggregation": "SUM(notional)",
  "regulatory_basis": "RBI DOR.STR.REC.11/21.04.098/2023 §4.2.1",
  "status": "DRAFT",
  "effective_from": "2026-04-01"
}
```

### Visual Condition Builder
- AND / OR logic toggle at group level
- Nested sub-groups with independent logic (AND inside OR, etc.)
- Field picker from governed Data Dictionary
- Operators auto-populated by field type (enum → is/is not/is one of; number → less than/greater than/between)
- Natural language preview updates live as conditions change
- Drag-to-reorder rows
- Bidirectional: edit visually or in natural language, both stay in sync

### AI pipeline (under the hood)
```
NL Input → Intent Parser (LLM) → Ambiguity Detector (LLM)
        → Regulatory Linker (RAG over regulatory corpus)
        → Rule Card (structured intermediate format)
        → Code Compiler (LLM → SQL + Python)
        → Conflict Engine (semantic search over rule library)
```

### Key design principles
- AI never jumps to code — Rule Card is always the intermediate confirmation step
- Ambiguities must be resolved before compilation
- Every rule carries a regulatory citation (auto-surfaced via RAG)
- Test sandbox always runs before approval submission

---

## Module 2 — Visual Condition Builder (detail)

### Condition node structure
```
Group {
  logic: AND | OR
  items: [
    Condition { field, operator, value, unit? }
    | Group { logic, items[] }   ← nested sub-group
  ]
}
```

### Supported field types and operators
| Type    | Operators                                      |
|---------|------------------------------------------------|
| Enum    | is, is not, is one of                          |
| Integer | less than, greater than, between, equals       |
| Decimal | less than, greater than, between, equals       |
| Boolean | is, is not                                     |
| String  | is, is not, contains, starts with              |

### Data Dictionary (governed)
Each field has: name, description, type, allowed values (for enums), and source system. The AI can only suggest fields that exist in the Data Dictionary — no free-text field names.

### Conflict checker
Runs on every new or edited rule. Checks:
- Overlap with existing rules (same field conditions, same population)
- Double-counting risk across report rows
- Cross-report consistency (e.g. same exposure treated differently in LCR vs NSFR)

---

## Module 3 — Flat Rule Library

### Design principle
Rules are **report-agnostic**. No rule knows which report, schedule, or row it belongs to. That mapping lives in the Token Registry.

### Rule sections
- `HQLA` — High Quality Liquid Asset rules
- `OUTFLOW` — Cash outflow rules (deposits, wholesale funding, facilities)
- `INFLOW` — Cash inflow rules (bank receivables, corporate, retail, FX)
- `DERIVED` — Formula rules that chain on top of atomic rules (totals, caps, ratios)

### Reuse model
One rule can feed multiple tokens across multiple reports:
```
RULE-014 (Domestic bank receivables)
  → LCR_INFLOW_10_unweighted  (LCR, × 1.00)
  → LCR_INFLOW_10_weighted    (LCR, × 1.00 inflow rate)
  → NSFR_INFLOW_bank_ST       (NSFR, × 1.00)
```

Changing RULE-014 once updates all three tokens across both reports.

### Rule lifecycle
```
DRAFT → SME Review → Data Owner Sign-off → Model Risk Review → PRODUCTION
```
All transitions are versioned with effective dates. Prior versions are retained for audit.

---

## Module 4 — Token Mapping Registry

### Token naming convention
```
<REPORT_SECTION_ROW_COLUMN>
```
Examples:
- `<LCR_HQLA_1_unweighted>` — LCR, HQLA section, row 1, unweighted column
- `<LCR_OUTFLOW_5iii_weighted>` — LCR, outflow section, row 5iii, weighted column
- `<LCR_SUMMARY_15_ratio>` — LCR, summary section, row 15, ratio value

### Column suffixes
- `_unweighted` — total unweighted (gross) amount
- `_weighted` — stress-weighted amount (after run-off rate / haircut / inflow rate)
- `_adjusted` — adjusted value in summary rows
- `_ratio` — computed ratio (percentage)

### Mapping record schema
```json
{
  "token": "LCR_INFLOW_10_weighted",
  "rule_id": "RULE-014",
  "report": "LCR",
  "schedule": "Schedule 2 — Contractual Inflows",
  "row": "10",
  "column": "Weighted Value",
  "factor": 1.00,
  "factor_basis": "100% inflow rate per RBI DOR.2023.114 §4.2.1",
  "aggregation": "SUM",
  "sign": "positive"
}
```

### LCR template — full token list (from RBI disclosure template, Dec 2022)

| Row | Description | Unweighted token | Weighted token |
|-----|-------------|-----------------|----------------|
| 1 | Total HQLA | `LCR_HQLA_1_unweighted` | `LCR_HQLA_1_weighted` |
| 2 | Deposits | `LCR_OUTFLOW_2_unweighted` | `LCR_OUTFLOW_2_weighted` |
| 3 | Unsecured wholesale funding | `LCR_OUTFLOW_3_unweighted` | `LCR_OUTFLOW_3_weighted` |
| 4 | Secured wholesale funding | `LCR_OUTFLOW_4_unweighted` | `LCR_OUTFLOW_4_weighted` |
| 5i | Derivative / collateral outflows | `LCR_OUTFLOW_5i_unweighted` | `LCR_OUTFLOW_5i_weighted` |
| 5ii | Loss of funding on debt | `LCR_OUTFLOW_5ii_unweighted` | `LCR_OUTFLOW_5ii_weighted` |
| 5iii | Credit and liquidity facilities | `LCR_OUTFLOW_5iii_unweighted` | `LCR_OUTFLOW_5iii_weighted` |
| 6 | Other contractual obligations | `LCR_OUTFLOW_6_unweighted` | `LCR_OUTFLOW_6_weighted` |
| 7 | Other contingent obligations | `LCR_OUTFLOW_7_unweighted` | `LCR_OUTFLOW_7_weighted` |
| 8 | **Total cash outflows** | `LCR_OUTFLOW_8_unweighted` | `LCR_OUTFLOW_8_weighted` |
| 9 | Secured lending inflows | `LCR_INFLOW_9_unweighted` | `LCR_INFLOW_9_weighted` |
| 10 | Fully performing exposures | `LCR_INFLOW_10_unweighted` | `LCR_INFLOW_10_weighted` |
| 11 | Other cash inflows | `LCR_INFLOW_11_unweighted` | `LCR_INFLOW_11_weighted` |
| 12 | **Total cash inflows** | `LCR_INFLOW_12_unweighted` | `LCR_INFLOW_12_weighted` |
| 13 | Total HQLA (adjusted) | — | `LCR_SUMMARY_13_adjusted` |
| 14 | Total net cash outflows (adjusted) | — | `LCR_SUMMARY_14_adjusted` |
| 15 | **Liquidity Coverage Ratio (%)** | — | `LCR_SUMMARY_15_ratio` |

---

## Module 5 — Template Token Engine

### How it works
1. The regulator's template is stored as a text/HTML file with `<TOKEN_NAME>` placeholders embedded directly in the cell positions
2. At render time, the engine scans the template for all tokens using regex `/<([A-Za-z0-9_]+)>/g`
3. For each token, it looks up the Token Registry → finds the mapped rule → retrieves the rule's last executed value → applies the factor
4. Token is replaced with the computed value
5. Unresolved tokens remain highlighted (not silently zeroed)
6. Full audit lineage is recorded: token → rule → records → aggregation → value → placement

### Template source example
```
Row 10  Fully performing exposures   <LCR_INFLOW_10_unweighted>   <LCR_INFLOW_10_weighted>
Row 15  LIQUIDITY COVERAGE RATIO     <LCR_SUMMARY_15_ratio>
```

### Token states
- **Resolved** (green) — rule executed, value available
- **Unresolved** (amber) — rule mapped but not yet executed
- **Error** (red) — no rule mapped to this token

### Cell provenance legend
Every rendered cell is marked:
- Green dot = rule-driven
- Blue dot = formula / derived
- Grey dot = manual entry required

---

## Module 6 — Approval Workflow & Audit

### Maker-checker workflow
Every rule and every rendered report submission goes through:
```
Authored (user) → Regulatory SME review → Data Owner sign-off
               → Model Risk Review → Promoted to Production
```

### Audit trail (per token, per submission)
- Rule ID and version executed
- Execution timestamp
- Record count and raw data slice
- Aggregation method applied
- Weighting factor applied
- Cross-validation result
- Placed at: report / schedule / row / column
- Approved by: name + timestamp

### Cross-validations (automated)
- Sub-row ≤ parent row total
- Total outflows > total inflows (before cap)
- LCR ratio ≥ 100% (flag if breached, do not block)
- Inflow cap: weighted inflows ≤ 75% of weighted outflows

---

## AI Injection Points Summary

| Where | What AI does |
|-------|-------------|
| Rule authoring | NL → Rule Card, ambiguity detection, regulatory grounding |
| Condition builder | Field suggestions, operator inference, NL preview |
| Regulatory change | Monitors RBI/BIS publications, maps changes to affected tokens |
| Pre-flight validation | Cross-report consistency, anomaly detection |
| Variance commentary | Auto-drafts "why did this number move?" narrative |
| Regulator query response | Assembles evidence trail from audit lineage |
| Conflict detection | Semantic search over rule library for overlaps |
| Onboarding | Q&A over internal policies and past decisions |

---

## Data Dictionary (minimum viable fields for LCR)

| Field | Type | Description | Source system |
|-------|------|-------------|---------------|
| Counterparty type | Enum | Domestic Bank, Foreign Bank, Corporate, Retail, Sovereign, Central Bank | CRM |
| RBI license type | Enum | SCB, SFB, Payments Bank, Co-op Bank | Reference data |
| Residual maturity | Integer (days) | Days to contractual maturity | Loan / Treasury system |
| Intragroup flag | Boolean | True if counterparty is in same banking group | CRM |
| Notional amount | Decimal (INR) | Face value in reporting currency | Core banking |
| Product type | Enum | Loan, Deposit, Repo, Bond, FX Forward, OTC Derivative | Core banking |
| Currency | String (ISO 4217) | Transaction currency | Core banking |
| Collateral type | Enum | None, Cash, Govt Bond, Equity, Property | Collateral mgmt |
| Performance status | Enum | Performing, Sub-standard, Doubtful, Loss | Credit risk |
| Deposit nature | Enum | Operational, Non-operational | Liability system |
| Facility type | Enum | Committed, Uncommitted | Loan origination |
| Drawn status | Enum | Drawn, Undrawn | Loan origination |
| Encumbered | Boolean | True if pledged as collateral | Collateral mgmt |
| Issuer type | Enum | Sovereign, PSE, MDB, Corporate, Bank | Reference data |
| Risk weight | Enum | 0%, 20%, 50%, 100%, 150% | Risk system |

---

## Technology Considerations

- **Rule storage**: JSON or relational (rule_id, conditions JSONB, metadata)
- **Token registry**: Relational table (token, rule_id, factor, report, row, column)
- **Template storage**: Plain text or HTML files with `<TOKEN>` syntax
- **Rule execution**: Compiled to SQL (run against data warehouse) or Python (pandas)
- **AI layer**: LLM (Claude) for NL parsing, RAG for regulatory grounding, vector search for conflict detection
- **Audit store**: Append-only log (rule_id, token, value, timestamp, approved_by)
- **Model governance**: AI rule models treated same as quantitative models under MRM framework

---

## Build Sequence (suggested)

1. Data Dictionary — governed field catalog with types and allowed values
2. Rule schema and storage — flat rule library with versioning
3. Visual condition builder UI — no NL yet, just the drag-and-drop builder
4. SQL/Python compiler — rule schema → executable query
5. Token registry — token naming convention + mapping table
6. Template engine — scan, resolve, render with audit lineage
7. Test sandbox — run rules against masked sample data
8. NL layer — add AI intent parsing on top of the condition builder
9. Regulatory RAG — citation grounding and change monitoring
10. Approval workflow — maker-checker with effective dating
11. Conflict checker — semantic overlap detection
12. Variance commentary — AI-generated narrative on period-over-period changes


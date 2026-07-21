# Agentic AI for MRO Supply Chain & Asset-Intensive Operations

> **Status:** Documentation-first scaffold. Folder structure, schemas, and skill stubs in place. Logic implemented incrementally.
> **Disclaimer:** Synthetic, generalized design exercise inspired by asset-intensive operations (private fleet logistics). No client names, real data, or confidential material. Intended to communicate workflow and solution-design approach.

---

## Table of Contents

1. [Problem Framing](#1-problem-framing)
2. [Scope: Three Integrated Domains](#2-scope-three-integrated-domains)
3. [Architecture Overview](#3-architecture-overview)
4. [Trigger Flows & Fusion Logic](#4-trigger-flows--fusion-logic)
5. [Use Cases](#5-use-cases)
6. [Repository Structure](#6-repository-structure)
7. [Data Schemas](#7-data-schemas)
8. [Skills & Agent Definitions](#8-skills--agent-definitions)
9. [Human-in-the-Loop Design](#9-human-in-the-loop-design)
10. [Platform / Product Scope Notes](#10-platform--product-scope-notes)
11. [Implementation Roadmap](#11-implementation-roadmap)

---

## 1. Problem Framing

Traditional EAM/SCM platforms (e.g., **IBM Maximo**) manage MRO (Maintenance, Repair, Operations) inventory and asset lifecycles using **static, rule-based logic** — fixed min/max reorder points, threshold-triggered work orders. This is reliable and auditable, but structurally reactive: it cannot anticipate demand shifts driven by asset condition, supplier risk, or seasonal load changes.

This project builds an **AI decision layer** that sits *above* (not replacing) the transactional system of record — fusing signals that traditionally live in separate systems, and generating explainable, human-reviewed recommendations rather than fully autonomous transactions.

**Key principle:** The system of record (EAM/ERP) remains the source of truth for execution, compliance, and financial posting. The AI layer's value is in *decision quality and foresight*, not in replacing transactional integrity.

---

## 2. Scope: Three Integrated Domains

| Domain | System of Record (example) | AI Layer Role |
|---|---|---|
| **EAM — Enterprise Asset Management** | IBM Maximo, SAP PM | Predictive failure detection, PM schedule optimization, work order enrichment |
| **Inventory Management (SCM/MRO)** | Maximo Inventory, SAP MM, Oracle | Demand fusion, reorder recommendation, supplier risk scoring |
| **Field Services (FS)** | Maximo Service Management, ServiceMax | Intelligent dispatch, technician matching, SLA risk alerting, post-close RCA |

All three domains share a common orchestration backbone. Data flows both ways: EAM asset condition feeds inventory demand signals; inventory availability constrains field service scheduling; field service outcomes feed back into asset maintenance history.

---

## 3. Architecture Overview

```
┌─────────────────────────┐     ┌──────────────────────────┐
│  Conversational Layer    │     │  Scheduled / Event-Driven │
│  (human-initiated ask)   │     │  Trigger (no chat needed) │
│  - session/context/memory│     │  - daily/weekly cron      │
│  - dispatch only,        │     │  - sensor/IoT/event signal │
│    no business logic     │     │                            │
└────────────┬─────────────┘     └────────────┬───────────────┘
             │                                 │
             └───────────────┬─────────────────┘
                             ▼
             ┌───────────────────────────────┐
             │   Task Orchestrator            │
             │   (domain routing / fan-out)   │
             │   - decides scale: single pass │
             │     vs. domain-partitioned      │
             └──────┬────────────────┬────────┘
                    │                │
          ┌─────────▼──┐    ┌───────▼────────┐
          │  EAM Agent  │    │  Inventory     │
          │  (asset /   │    │  Agent         │
          │   work order)│   │  (stock / PO)  │
          └──────┬──────┘    └───────┬────────┘
                 │                   │
                 └─────────┬─────────┘
                           │
                 ┌─────────▼──────────┐
                 │  Field Service      │
                 │  Agent             │
                 │  (dispatch / SLA)  │
                 └─────────┬──────────┘
                           ▼
             ┌───────────────────────────────┐
             │   Fusion & Recommendation      │
             │   (confidence-scored, with     │
             │    rationale / evidence)       │
             └───────────────┬────────────────┘
                             ▼
             ┌───────────────────────────────┐
             │   Human-in-the-Loop Approval   │
             │   (threshold-based escalation) │
             └───────────────┬────────────────┘
                             ▼
                  Write-back to System of Record
                  (requisition / work order / PO / dispatch)
```

**Design notes:**
- The Conversational Layer and Scheduled Trigger are peers — either can invoke the same Task Orchestrator and downstream agents. Business logic is never duplicated between paths.
- Domain partitioning (by asset class, site, or part category) is a **scale decision**, not a default — invoked when data volume or domain semantics make single-pass inspection impractical.
- Screening is tiered by cost: cheap deterministic exception detection first; expensive AI reasoning reserved for the flagged subset.

---

## 4. Trigger Flows & Fusion Logic

| Flow | Trigger | Nature |
|---|---|---|
| **Inventory-driven** | Stock level crosses min/max threshold | Deterministic (existing EAM/ERP logic) |
| **Asset-condition-driven** | Predictive maintenance model flags wear/failure trend | Non-deterministic (ML/AI forecast) |
| **Field-service-driven** | Open work orders + technician availability + SLA countdown | Hybrid (rules + optimization) |

Each flow can independently trigger a downstream action — this is the baseline, ensuring nothing is missed.

**The AI value lives in the fusion point:** when inventory shortfall and asset failure forecasts intersect on the same part/asset class, the system produces a forward-looking demand signal that neither flow would produce alone. Supplier lead-time risk is a third modulator that adjusts urgency.

> **Example:** 50 units on-hand looks adequate under static min/max. But the predictive maintenance flow forecasts 80 assets needing the same part in 30 days. The fused signal exposes the shortfall 30 days *before* it surfaces as a stockout — invisible to either flow independently.

---

## 5. Use Cases

| # | Use Case | Domain(s) | Skill File | Status |
|---|---|---|---|---|
| UC-01 | Inventory replenishment fusion | Inventory + EAM | [inventory-replenishment-fusion.md](.claude/skills/inventory-replenishment-fusion.md) | Placeholder |
| UC-02 | Supplier disruption copilot | Inventory + SCM | [supplier-disruption-copilot.md](.claude/skills/supplier-disruption-copilot.md) | Placeholder |
| UC-03 | Predictive maintenance → field service lifecycle | EAM + FS | [predictive-maintenance-field-service.md](.claude/skills/predictive-maintenance-field-service.md) | Placeholder |
| UC-04 | Incident root-cause analysis | EAM + Safety | [incident-root-cause-analysis.md](.claude/skills/incident-root-cause-analysis.md) | Placeholder |
| UC-05 | Cross-site inventory rebalancing (what-if) | Inventory | [cross-site-rebalancing.md](.claude/skills/cross-site-rebalancing.md) | Placeholder |
| UC-06 | Field service intelligent dispatch & SLA risk | FS + Inventory | [field-service-dispatch.md](.claude/skills/field-service-dispatch.md) | Placeholder |

---

## 6. Repository Structure

```
.
├── README.md                              # This file — project overview & index
│
├── .claude/
│   └── skills/                            # Use case skill definitions (Claude Code skills)
│       ├── inventory-replenishment-fusion.md
│       ├── supplier-disruption-copilot.md
│       ├── predictive-maintenance-field-service.md
│       ├── incident-root-cause-analysis.md
│       ├── cross-site-rebalancing.md
│       └── field-service-dispatch.md
│
├── agents/                                # Agent role definitions & tool manifests
│   ├── orchestrator.md                    # Task Orchestrator — routing & fan-out logic
│   ├── eam-agent.md                       # EAM domain agent (assets, work orders, PM)
│   ├── inventory-agent.md                 # Inventory domain agent (stock, PO, supplier)
│   └── field-service-agent.md             # Field service agent (dispatch, SLA, technician)
│
├── data/                                  # Sample schemas & synthetic seed data
│   ├── eam/
│   │   ├── README.md                      # EAM data model notes
│   │   ├── asset.schema.json              # Asset master (Maximo ASSET object)
│   │   ├── work-order.schema.json         # Work order (WORKORDER)
│   │   └── pm-schedule.schema.json        # Preventive maintenance schedule (PM)
│   │
│   ├── inventory/
│   │   ├── README.md                      # Inventory data model notes
│   │   ├── item.schema.json               # Item master (ITEM / INVMASTER)
│   │   ├── stock-balance.schema.json      # Inventory balance (INVBALANCES)
│   │   ├── purchase-requisition.schema.json # PR (PR / PRLINE)
│   │   └── supplier.schema.json           # Supplier / vendor master
│   │
│   └── field-services/
│       ├── README.md                      # Field services data model notes
│       ├── service-request.schema.json    # Service request / ticket
│       ├── technician.schema.json         # Technician profile & skills
│       └── dispatch.schema.json           # Dispatch record & SLA tracking
│
└── docs/
    └── architecture.md                    # Extended architecture & design decisions
```

---

## 7. Data Schemas

Sample schemas are stored in [`data/`](data/) and represent a simplified, Maximo-inspired data model. Each schema is in JSON Schema format with representative fields and synthetic example values.

| Schema | Path | Description |
|---|---|---|
| Asset | [data/eam/asset.schema.json](data/eam/asset.schema.json) | Asset master — ID, class, location, status, condition score |
| Work Order | [data/eam/work-order.schema.json](data/eam/work-order.schema.json) | Work order — type, priority, asset ref, parts, labor |
| PM Schedule | [data/eam/pm-schedule.schema.json](data/eam/pm-schedule.schema.json) | Preventive maintenance schedule & frequency |
| Item Master | [data/inventory/item.schema.json](data/inventory/item.schema.json) | MRO item — SKU, UOM, commodity class, criticality |
| Stock Balance | [data/inventory/stock-balance.schema.json](data/inventory/stock-balance.schema.json) | On-hand, on-order, min/max, reorder point per storeroom |
| Purchase Requisition | [data/inventory/purchase-requisition.schema.json](data/inventory/purchase-requisition.schema.json) | PR header + line, supplier, lead time, urgency flag |
| Supplier | [data/inventory/supplier.schema.json](data/inventory/supplier.schema.json) | Supplier master, lead time, risk score, alternative flag |
| Service Request | [data/field-services/service-request.schema.json](data/field-services/service-request.schema.json) | Inbound service request, asset ref, SLA class, priority |
| Technician | [data/field-services/technician.schema.json](data/field-services/technician.schema.json) | Technician profile, certifications, current location |
| Dispatch | [data/field-services/dispatch.schema.json](data/field-services/dispatch.schema.json) | Dispatch record, ETA, SLA countdown, parts reserved |

---

## 8. Skills & Agent Definitions

### Skills (`.claude/skills/`)
Each file defines the *what* and *how* for a use case: inputs required, decision logic, output format, escalation rules, and the tool calls the agent is expected to make against the EAM/inventory/FS system.

### Agents (`agents/`)
Each agent file defines:
- **Role & responsibilities** — what decisions this agent owns
- **Tools available** — read/write operations against the system of record
- **Context it consumes** — which schemas it reads, which signals it listens to
- **Output contract** — what structured output it produces for the orchestrator or downstream agents

---

## 9. Human-in-the-Loop Design

The AI layer produces a **recommendation with confidence score and rationale**, not a committed transaction. Escalation to human approval is threshold-based:

| Trigger | Escalation path |
|---|---|
| Dollar value above configured limit | Procurement manager approval queue |
| Cross-site inventory transfer | Regional operations lead |
| Low model confidence (< threshold) | AI recommendation flagged, human decides |
| Safety-related work order | Safety lead mandatory review |
| SLA breach risk (field service) | Dispatcher alert with override options |

This preserves auditability and keeps financial/safety commitment decisions with accountable humans — consistent with how EAM/ERP systems operate in regulated, high-value environments.

---

## 10. Platform / Product Scope Notes

- **IBM Maximo** (and similar EAM platforms) are strong for asset-centric MRO inventory and maintenance workflows. They can natively support the full loop: asset management → MRO inventory → procurement → field service.
- High-volume manufacturing inbound/outbound flow and production scheduling are generally outside EAM's native strength — typically handled via ERP/WMS, with EAM in a narrower equipment-reliability role.
- **IBM Sterling** and similar B2B integration platforms handle external trade-partner communication (EDI, ASNs) and are complementary to, not a substitute for, the AI decision layer described here.
- The AI layer is designed to be **platform-agnostic at the decision level** — the orchestration and skill logic does not depend on Maximo-specific APIs. System-of-record integration is isolated in agent tool definitions, making it easier to swap the underlying EAM platform.

---

## 11. Implementation Roadmap

### Phase 0 — Scaffold (current)
- [x] Repository structure and README
- [x] Data schema placeholders (EAM, Inventory, Field Services)
- [x] Skill stubs for all six use cases
- [x] Agent role definitions (Orchestrator, EAM, Inventory, FS)

### Phase 1 — Data Layer
- [ ] Populate JSON schemas with realistic Maximo-inspired fields
- [ ] Generate synthetic seed data (assets, items, work orders, stock balances)
- [ ] Define data relationships and foreign-key conventions across domains

### Phase 2 — Skill Logic
- [ ] Implement UC-01: Inventory replenishment fusion (scoring function)
- [ ] Implement UC-03: Predictive maintenance → FS lifecycle
- [ ] Implement UC-02: Supplier disruption copilot

### Phase 3 — Agent Orchestration
- [ ] Wire skills into agent tool manifests
- [ ] Implement Task Orchestrator routing logic
- [ ] Add evaluation gates and confidence scoring

### Phase 4 — Human-in-the-Loop & Observability
- [ ] Human approval workflow (threshold-based escalation)
- [ ] Tracing and audit log design
- [ ] UI mockup for recommendation review

### Phase 5 — Deployment
- [ ] Deploy as managed cloud service
- [ ] Observability: tracing, guardrails, evaluation harness

---

*This project is a design and portfolio exercise. It does not represent a client engagement, client data, or client deliverable.*

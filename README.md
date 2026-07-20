# Agentic AI for MRO Supply Chain & Asset-Intensive Operations

> **Status:** Design summary only (documentation-first). No production code yet.
> **Disclaimer:** This is a synthetic, generalized design exercise inspired by asset-intensive operations (private fleet logistics). It contains no client names, no real data, and no confidential or proprietary material. It is intended to communicate workflow and solution-design approach, consistent with the other POCs in this portfolio.

## 1. Problem Framing

Traditional EAM/SCM platforms (e.g., IBM Maximo) manage MRO (Maintenance, Repair, Operations) inventory and asset lifecycles using **static, rule-based logic** — fixed min/max reorder points, threshold-triggered work orders. This is reliable and auditable, but structurally reactive: it cannot anticipate demand shifts driven by asset condition, supplier risk, or seasonal load changes.

This design explores an **AI decision layer** that sits above (not replacing) the transactional system of record — fusing signals that traditionally live in separate systems, and generating explainable, human-reviewed recommendations rather than fully autonomous transactions.

**Key principle:** The system of record (EAM/ERP) remains the source of truth for execution, compliance, and financial posting. The AI layer's value is in *decision quality*, not in replacing transactional integrity.

## 2. Architecture Overview

Two distinct entry points feed a shared worker/task layer:

```
┌─────────────────────────┐     ┌──────────────────────────┐
│  Conversational Layer    │     │  Scheduled / Event-Driven │
│  (human-initiated ask)   │     │  Trigger (no chat needed) │
│  - session/context/memory│     │  - daily/weekly cron      │
│  - dispatch only,        │     │  - sensor/event signal     │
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
             └───────────────┬────────────────┘
                             ▼
      ┌──────────────┬──────────────┬──────────────┐
      │ Tire Domain  │ Brake Domain │ Engine Domain │  ...
      │ Sub-agent    │ Sub-agent    │ Sub-agent     │
      └──────┬───────┴──────┬───────┴──────┬────────┘
             └──────────────┴──────────────┘
                             ▼
             ┌───────────────────────────────┐
             │   Fusion & Recommendation      │
             │   (confidence-scored, with     │
             │    rationale / evidence)       │
             └───────────────┬────────────────┘
                             ▼
             ┌───────────────────────────────┐
             │   Human-in-the-loop Approval   │
             │   (threshold-based escalation) │
             └───────────────┬────────────────┘
                             ▼
                  Write-back to System of Record
                  (requisition / work order / PO)
```

**Design notes:**
- The Conversational Layer and the Scheduled Trigger are peers, not hierarchical — either can invoke the same Task Orchestrator and downstream sub-agents. This avoids duplicating business logic for "ask" vs. "automatic" paths.
- Domain partitioning (tire / brake / engine / etc.) is a **scale decision**, not a default — used when data volume or domain-specific semantics make a single-pass inspection impractical (e.g., thousands of SKUs across multiple sites).
- Screening is tiered by cost: cheap, deterministic exception detection runs first across the full dataset; expensive AI reasoning (fusion, prediction) is reserved for the subset flagged as at-risk.

## 3. Two Independent Trigger Flows, With a Fusion Point

| Flow | Trigger | Nature |
|---|---|---|
| **Inventory-driven** | Stock level crosses a threshold | Deterministic (existing min/max logic) |
| **Asset-condition-driven** | Predictive maintenance model flags wear/failure trend on a fleet of assets | Non-deterministic (ML-based forecast) |

Each flow can independently trigger a procurement requisition — this is the baseline behavior, ensuring nothing is missed.

**The AI value proposition lives in the fusion point:** when both signals intersect on the same part/asset class, the system recalculates a forward-looking demand signal that neither flow would produce alone.

> Example: current inventory (50 units) looks adequate under static min/max logic. But the predictive maintenance flow independently forecasts that 80 assets will need the same part within the next 30 days. The fused signal exposes a real shortfall 30 days *before* it would surface as a stockout — something the inventory flow alone cannot see.

Supplier lead-time / delay risk is a third input that modulates urgency: the same shortfall is far more urgent if the supplier's lead time is 6 weeks vs. 2 weeks.

## 4. Human-in-the-Loop Design

The AI layer produces a **requisition recommendation**, not a purchase order. Escalation to human approval is threshold-based:
- Dollar value above a configured limit
- Cross-site inventory transfers
- Any recommendation with low model confidence

This preserves auditability and keeps financial commitment decisions with accountable humans — consistent with how EAM/ERP systems are expected to operate in regulated or high-value environments.

## 5. Complementary Use Cases Explored

1. **Inventory replenishment fusion** (primary, detailed above)
2. **Supplier disruption copilot** — decision-support (not autonomous action) that synthesizes affected parts, affected assets/work orders, and alternative-sourcing options into a small set of recommended responses with cost/risk tradeoffs, for a human planner to review and select.
3. **Predictive maintenance → field service lifecycle** — extending failure prediction beyond work-order generation into dispatch, execution, and sign-off, treating the EAM system as one integrated data/workflow resource among several rather than the sole point of control.
4. **Incident root-cause analysis** — correlating a reportable safety/incident event against asset maintenance history and prior similar events, to distinguish an isolated incident from a systemic pattern (e.g., a defective component batch), producing a recommendation for human safety-lead review.
5. **Cross-site inventory rebalancing (what-if)** — scenario simulation across multiple inventory nodes (multi-echelon), explored as a natural extension of the fusion pattern but noted as a direction not yet personally implemented.

## 6. Platform / Product Scope Notes

- EAM platforms (e.g., Maximo) are strong for **asset-centric MRO** inventory and maintenance workflows, and can natively support the full loop (asset management → MRO inventory → procurement) for asset-intensive operations (fleets, facilities, infrastructure).
- High-volume manufacturing inbound/outbound material flow and production scheduling are generally **outside this product class's native strength** and are typically handled via ERP/WMS systems, with EAM playing a narrower role (e.g., AI-powered visual quality inspection on production lines, equipment reliability).
- B2B message exchange (e.g., IBM Sterling) handles external trade-partner communication (EDI, ASNs) and is complementary to, not a substitute for, the AI decision layer described above.

## 7. Next Steps (Planned, Not Yet Built)

- [ ] Formalize sub-agent tool/schema definitions per domain (tire, brake, engine)
- [ ] Prototype the fusion logic (inventory + predictive signal + lead-time) as a scoring function
- [ ] Migrate skills/workflow definitions to an agent framework (e.g., Google ADK) for orchestration, tracing, and evaluation
- [ ] Add evaluation gates and human-in-the-loop UI mockup
- [ ] Deploy as a managed cloud service with observability (tracing, guardrails) consistent with the harness/governance patterns used in other POCs in this portfolio

---
*This document is a design exercise for interview preparation and portfolio purposes. It does not represent a client engagement, client data, or client deliverable.*

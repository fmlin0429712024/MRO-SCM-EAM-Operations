# Architecture & Design Decisions

> Extended notes on design choices, trade-offs, and open questions. See [README.md](../README.md) for the project overview.

## 1. Why a Separate AI Decision Layer (Not Native EAM Rules)?

EAM platforms like Maximo have configurable automation rules (escalations, condition monitoring, cron tasks). The AI layer is *not* a replacement for these — it complements them:

| Capability | Native EAM rules | AI decision layer |
|---|---|---|
| Single-signal threshold (stock < min) | Yes — reliable, auditable | Not needed |
| Cross-signal fusion (inventory + asset condition + lead time) | No | Yes |
| Forward-looking demand (ML/AI forecast) | No | Yes |
| Rationale generation for human reviewers | No | Yes |
| Natural language interface | No | Yes (conversational trigger) |
| Confidence scoring and uncertainty quantification | No | Yes |

**Key principle:** The AI layer extends, never replaces, the system-of-record's transactional guarantees.

## 2. Agent Granularity: Why Three Domain Agents?

**Alternative considered:** A single monolithic agent that handles all three domains.

**Problem with the monolith:** Data volume and domain specificity grow independently. An agent handling 10,000 asset condition records + 50,000 inventory SKUs + 500 open service requests in a single context is expensive and produces unfocused outputs.

**Decision:** Domain-partitioned agents (EAM, Inventory, FS) with a lightweight orchestrator that decides whether to fan out. The orchestrator holds *no business logic* — it only routes. This keeps each domain agent's context tight and its tool surface minimal.

**Trade-off:** Adds one layer of orchestration complexity. Justified when domains are independently large or when domain expertise is organizationally separated (different teams own EAM vs. supply chain vs. field ops).

## 3. Write-Back Strategy: Drafts Only

All AI-generated artifacts (work orders, PRs, dispatch records) are created as **drafts** requiring human confirmation before becoming active records in the system of record.

**Why not auto-commit for high-confidence recommendations?**
- Audit and compliance requirements in regulated/high-value asset environments typically require human sign-off on financial commitments (POs) and safety-related work orders.
- Early implementations should build trust incrementally — auto-commit can be introduced for specific, well-understood scenarios after the model's calibration is validated in production.

**Implementation note:** The system of record must support a draft/approval state (Maximo's WAPPR / APPR workflow natively provides this).

## 4. Tiered Screening for Cost Control

Full AI reasoning (LLM fusion, prediction, rationale generation) is expensive per-call. Screening is designed in tiers:

1. **Tier 1 (free):** Deterministic rule evaluation — stock below min, SLA countdown below threshold, PM overdue. Runs across the full dataset. Produces a flagged subset.
2. **Tier 2 (cheap):** Statistical filters — outlier detection, frequency analysis on flagged subset. Further narrows candidates.
3. **Tier 3 (expensive):** LLM-based fusion and rationale generation — runs only on the Tier 2 candidate set.

This is consistent with the portfolio pattern: don't route everything to the expensive model; qualify first.

## 5. Open Questions / Design Decisions Deferred

| Question | Status | Notes |
|---|---|---|
| Agent framework choice (ADK vs. LangGraph vs. custom) | Deferred | Depends on deployment target and tracing requirements |
| Confidence threshold values | Deferred | Need calibration against real data; start with conservative values |
| Multi-tenancy / multi-site isolation | Deferred | Site-level data partitioning assumed but not yet designed |
| EAM API integration (REST vs. SOAP vs. MIF) | Deferred | Maximo supports multiple; REST preferred; abstracted behind agent tool layer |
| Predictive model source (internal ML vs. external API) | Deferred | Pluggable via EAM agent tool definition |
| Evaluation harness / golden dataset | Deferred | Required before moving to production; see Phase 3 roadmap |

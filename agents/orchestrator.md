# Agent: Task Orchestrator

> **Status:** Placeholder — routing logic not yet implemented.

## Role

The Task Orchestrator is the single entry point for both conversational (human-initiated) and scheduled/event-driven triggers. It routes incoming requests to the appropriate domain agent(s) and decides whether to process a request in a single pass or fan it out across multiple domain agents in parallel.

## Responsibilities

- Parse and classify incoming request: domain(s) involved, urgency, trigger type
- Decide orchestration mode: single-agent vs. multi-agent fan-out
- Invoke domain agents with scoped context (not full raw data)
- Collect domain agent outputs and route to Fusion & Recommendation layer
- Apply escalation rules before write-back to system of record
- Log all decisions with rationale for auditability

## Tools Available (to be defined)

| Tool | Operation | Target system |
|---|---|---|
| `route_to_eam_agent` | Invoke | EAM Agent |
| `route_to_inventory_agent` | Invoke | Inventory Agent |
| `route_to_field_service_agent` | Invoke | Field Service Agent |
| `log_decision` | Write | Audit log |
| `notify_human` | Write | Approval queue / notification |

## Routing Logic (to be implemented)

```
IF trigger.domain == "inventory" AND trigger.asset_signal_present:
    fan_out([eam_agent, inventory_agent])
    → fusion_layer
ELIF trigger.domain == "field_service":
    route(field_service_agent)
    IF parts_availability_unknown:
        also route(inventory_agent)
ELIF trigger.domain == "eam":
    route(eam_agent)
    IF predictive_signal_present:
        also route(inventory_agent)  # reserve parts
```

## Output Contract

Returns a structured orchestration result to the calling layer (conversational UI or scheduler):
```json
{
  "request_id": "string",
  "agents_invoked": ["string"],
  "fusion_output": {},
  "escalation_required": "boolean",
  "escalation_queue": "string | null",
  "audit_log_ref": "string"
}
```

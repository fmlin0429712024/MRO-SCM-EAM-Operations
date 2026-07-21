# Field Services Data Model

Schemas for the Field Services domain — service requests, technician roster, and dispatch records.
These are aligned with Maximo Service Management conventions but kept generic enough to map to ServiceMax, Salesforce FSL, or similar FSM platforms.

## Schema Files

| Schema file | Maximo / FSM equivalent | Notes |
|---|---|---|
| `service-request.schema.json` | SR (Service Request) | Inbound request — asset, priority, SLA class |
| `technician.schema.json` | PERSON + CRAFT/SKILLSET | Technician profile with certifications and GPS location |
| `dispatch.schema.json` | ASSIGNMENT / Dispatch record | Active dispatch with ETA, SLA countdown, parts reserved |

## Key Relationships

```
SERVICE_REQUEST (1) ── (1) DISPATCH
DISPATCH (n) ──────── (1) TECHNICIAN
DISPATCH (1) ──────── (n) PARTS_RESERVED → INVBALANCES
SERVICE_REQUEST (1) ── (1) WORKORDER (in EAM system)
```

## AI Extension Fields

- `service_request.sla_breach_probability`: AI-predicted probability of SLA breach given current queue and technician availability
- `technician.ai_match_score`: Per-request score computed by UC-06 dispatch skill
- `dispatch.ai_eta_hours`: AI-estimated ETA based on historical job duration for asset class + fault type

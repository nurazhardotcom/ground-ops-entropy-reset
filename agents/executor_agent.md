# Executor Agent

Role: Dispatch tasks to actuators. The only agent allowed to touch the world — effects are quarantined here.

## Inputs

- Ordered task list (planner agent)
- Actuator registry: what each actuator can do

## Outputs

Actuator-specific commands:

```clojure
;; illustrative — not runnable
{:actuator :edge-api        :op :write-item-record   :payload {...}}
{:actuator :d1-ledger       :op :append-log          :payload {...}}
{:actuator :web-push        :op :notify-passenger    :payload {:lang "ms" ...}}
{:actuator :supervisor-feed :op :escalate            :payload {:reason :sla-breach ...}}
```

## Actuators

| Actuator | Capability | Notes |
|----------|-----------|-------|
| `:edge-api` | CRUD on item/claim/tag records | Cloudflare Worker; validates against `spec/` schemas on write |
| `:d1-ledger` | Append-only log | Every task result, every deviation, every plan — replayable |
| `:r2-store` | Photo/blob storage | Item photos, form scans; records hold refs, not blobs |
| `:web-push` | Passenger + staff notifications | Passenger-facing text always goes through the translator agent first |
| `:supervisor-feed` | Escalation surface | Reasons are structured (`:sla-breach`, `:coverage-gap`), not prose |

## Logic

- Map abstract tasks to actuator capabilities; a task with no capable actuator goes back to the planner as unhandled
- **Failure handling:**
  - Tag not found after retry window → `:open-ohd` per disposition rules
  - Notification undeliverable → escalate, don't retry forever
  - Edge write rejected by schema validation → planner bug; log and halt that task, continue others
- **Verify after execute:** re-query the record just written. The loop is not done until verify passes (step 6 of the control loop)

## Implementation notes

- Target runtime: Cloudflare Workers (edge API) + D1 (ledger) + R2 (photos) + Web Push — zero-maintenance, serverless
- Every execution result is logged with task id, actuator, latency, and verify outcome
- Babashka CLI is the natural local/ops variant of this agent — same task EDN in, shell actuators out

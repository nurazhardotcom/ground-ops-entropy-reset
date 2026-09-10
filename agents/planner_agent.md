# Planner Agent

Role: Convert deviations into an ordered task list. Pure function — same inputs, same plan, every time.

## Inputs

- `TargetState` (`spec/lost-property-state.edn`)
- `CurrentState` + deviations (perception agent)
- `Policies` (`policies/*.edn` — data, not code)

## Outputs

Ordered task list:

```clojure
;; illustrative — not runnable
[{:task :match-tag-to-flight
  :subject "0807442910"
  :preconditions [:manifest-available]
  :estimate-seconds 5
  :policy :flight-closeout-reconciliation}
 {:task :draft-handover-note
  :subject "2026-09-10T21:00"
  :preconditions []
  :estimate-seconds 60
  :policy :shift-boundary-reset}]
```

Signature:

```clojure
;; illustrative
(plan target-state current-state policies)
;; => {:tasks [Task ...] :unhandled [Deviation ...] :rationale {...}}
```

## Logic

1. For each triggered policy: filter deviations by rule `:when`, generate tasks with preconditions and duration estimates
2. Prioritize:
   - **Safety/legal** (SLA breaches, coverage gaps) first
   - **Passenger-facing** (claim responses, notifications) next
   - **Hygiene** (photo attach, categorization) next
   - **Time budget** (15-min watchdog cycle vs shift-boundary deep pass)
3. Deviations matching no policy go to `:unhandled` with the raw evidence — silence is a bug, an explicit unhandled list is not

## Domain specifics

- **Tag matching is cheap, human time is not** — `:match-tag-to-flight` always plans before any passenger notification
- **`:open-ahl` vs `:open-ohd`** is decided by `policies/luggage-reconciliation.edn` `:disposition`, never by planner heuristics
- **Ambiguous roster extractions** produce `:ask-publisher` tasks, not guessed slots
- **Escalations are tasks too** — `:escalate-to-supervisor` carries `:reason` and the deviation evidence verbatim

## Implementation notes

- The planner is the natural home for an LLM — but the policies constrain it: it selects and orders from the `:actions` vocabulary, it does not invent actions
- Output EDN for the executor; log every plan for audit and replay

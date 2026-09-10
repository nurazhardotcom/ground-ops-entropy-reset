# ground-ops-entropy-reset

Ground operations is a control loop.

Humans add entropy.
The system detects deviation from a target operational state.
The system runs a reset policy.
Repeat forever.

Sister repo to [toilet-entropy-reset](https://github.com/nurazhardotcom/toilet-entropy-reset). Same engine, different domain. Toilets were the wedge for homes; lost & found is the wedge for airport ground operations.

---

## The Story: From XDG to Ground Ops

### Act 1: The Lineage

The pattern was proven twice already:

1. **XDG Base Directory Specification** — Linux desktop chaos (`~/.mozilla`, `~/.opera`, `~/.kde`...) collapsed into three canonical locations: `~/.config`, `~/.local/share`, `~/.cache`.
2. **The home directory cleanup** — 45+ cluttered entries moved to canonical locations, with enforcement hooks, drift detection, and scheduled audits.

The pattern: **define canonical state → detect drift → enforce compliance → repeat.**

[toilet-entropy-reset](https://github.com/nurazhardotcom/toilet-entropy-reset) applied it to physical hygiene. This repo applies it to low-cost carrier ground operations. The notation leaps too: YAML → **EDN**, because state, deviations, policies, and plans are all data — and data wants a data-native notation.

### Act 2: The Navitaire Terminal Chaos

A Departure Control System terminal (Navitaire TE) presents raw text screens:

```
.B1
XX1234/10SEP  SINKUL  143/142  BAGS 108  CBWT*108
.PAX/CHU/001  0807-442910  1PC 14KG
.PAX/LIM/002  0807-442955  2PC 31KG
```

Human agents burn cognitive energy parsing plain-text tables to answer one passenger question: *"where is my bag?"* The data is all there. The state model is not.

### Act 3: The TimeTree Schedule Entropy

Rosters are published as **all-day event text blocks** in a shared calendar app:

```
ALL DAY: L&F COUNTER — Mei 0900-1700, Kumar 1300-2100 (cover),
Siti off, standby: Ravi. Handover keys with Mei.
```

The 24-hour timeline grid sits completely empty. Every staff member manually parses prose to learn when they work. Overlaps, gaps, and rest violations hide in free text. The schedule has no canonical state — only narrative.

### Act 4: Why Lost & Found First?

Because a lost & found counter is the **perfect first wedge**, the same way a toilet was:

| Property | Lost & Found Counter | Whole-Terminal Transformation |
|----------|---------------------|-------------------------------|
| Entities | Items, claims, tags, shifts (~10 classes) | Flights, gates, crews, fuel, pax (100+) |
| Deviations | Measurable (unlogged item, orphan tag, SLA breach) | Subjective ("delays", "congestion") |
| Volume | Repetitive daily | Variable, event-driven |
| Utility | High (passenger trust, SLA compliance) | Diffuse |
| Ambiguity | Low (item is logged or it isn't) | High ("operational excellence") |

A lost-property reset loop is a much better first milestone than "transform the whole terminal."

---

## Why Clojure as a Notation

This repo contains **no runnable code** — but its canonical notation is EDN and its schemas are written in [Malli](https://github.com/metosin/malli) style, because the entropy-reset loop *is* the Clojure value model applied to physical operations:

```clojure
;; illustrative pseudocode — not runnable
(-> (observe zone)                    ;; perception  → current-state value
    (deviations target-state)         ;; pure fn of two immutable values
    (plan policies)                   ;; policies are data; planner is their interpreter
    (execute actuators)               ;; effects quarantined at the edge
    (verify target-state)             ;; pure again
    (log ledger)))                    ;; append-only data
```

- **State as immutable values** — target and current state are EDN maps, never mutated in place.
- **Deviation = pure function of two values** — `(deviations target current)` needs no side effects.
- **Policies as data** — the rule engine is a map plus a tiny interpreter. Changing a policy edits data, not code.
- **Serialization for free** — EDN/Transit between agents; the JSON twin in `examples/` proves edge interop.
- **Future implementation path** — Babashka CLI as the eventual executor; Cloudflare Workers + D1 as the edge layer. A later phase, not this repo.

Full reasoning: [`reference/clojure_rationale.md`](reference/clojure_rationale.md).

---

## Core Concept

A lost & found counter is considered **pristine** when:

- Every physical item is logged within 5 minutes of receipt
- Zero items without a photo
- Zero items without a category
- Zero orphan tags (every 10-digit tag resolves to a flight + passenger)
- Zero claims past SLA
- Roster exists as a 24-hour grid, not prose
- Every shift ends with a structured handover note

The loop:

```
1. Observe current state
2. Compare against target state
3. Generate deviation list
4. Plan minimal corrective actions
5. Execute
6. Verify
7. Log result
8. Sleep until next trigger
```

---

## Repo Structure

```
ground-ops-entropy-reset/
  README.md                          # This file
  LICENSE                            # MIT
  spec/
    lost-property-state.edn          # Target state of the counter
    dcs-manifest.edn                 # Malli schema: Navitaire TE screen → canonical data
    roster-matrix.edn                # Canonical 24h grid + all-day-dump anti-schema
  policies/
    default.edn                      # Triggers + policies as data
    luggage-reconciliation.edn       # 10-digit tag (0807...) → flight matching rules
    shift-scheduling.edn             # Text dump → grid normalization rules
  agents/
    perception_agent.md              # TE scrape, paper-form photo, roster dump → state
    planner_agent.md                 # Deviations → ordered tasks
    executor_agent.md                # Edge API writes, D1 logging, push, alerts
    passenger_translator_agent.md    # QR self-service in the passenger's language
  reference/
    aviation_taxonomy.md             # PIR, AHL/DPR/OHD/FWD, WorldTracer, DCS vs GDS
    tag_format.md                    # IATA 10-digit license plate anatomy
    clojure_rationale.md             # Why Clojure is the notation
  examples/
    navitaire-terminal-dump.txt      # Synthetic TE screen
    timetree-all-day-dump.md         # Synthetic roster text chaos
    lost-property-form.md            # Synthetic mixed-language paper form
    normalized-output.edn            # Canonical end-state (EDN)
    normalized-output.json           # Same state (JSON, for edge interop)
```

All examples are synthetic. No real PNRs, tags, or staff data.

---

## Triggers

- `cron: */15 * * * *` (counter state check)
- `cron: 0 * * * *` (claim SLA watchdog)
- `event: item_received`
- `event: claim_filed`
- `event: flight_closed`
- `event: roster_published`
- `event: shift_boundary`

---

## Why This Exists

Most "digital transformation" talk is vague. This repo defines a **tight, machine-enforceable state model** for ground operations: canonical schemas, explicit deviations, policies as data.

Future implementations can consume whatever spec is here. The schema is the contract.

---

## Realpolitik

This is a personal, open-source architectural artifact. It is not deployed anywhere, it is not offered to any employer, and it exists to sharpen system-design thinking and demonstrate enterprise-grade domain modeling. Zero workplace drag.

---

## AI Disclosure

This repository was prepared with AI assistance (opencode, GLM model). All schemas, policies, agent specifications, and example documents were drafted by an AI coding assistant based on concepts and domain observations provided by the author, and were reviewed and approved for publication by Nur Azhar. All examples are synthetic; no real operational or personal data is included.

## License

MIT

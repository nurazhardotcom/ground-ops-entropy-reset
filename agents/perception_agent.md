# Perception Agent

Role: Observe ground operations and produce a `CurrentState` value. Pure observation — this agent never mutates anything.

## Inputs

Three modalities, one output shape:

1. **Terminal screen scrape** — Navitaire TE text screens (copy/paste or OCR of the emulator window)
2. **Paper-form photo** — handwritten lost-property forms photographed at the counter (VLM/OCR)
3. **Roster dump** — all-day event text blocks from the shared calendar app

## Outputs

For each zone: a `CurrentState` EDN value conforming to the schemas in `spec/`, plus a deviation list:

```clojure
;; illustrative — not runnable
[:map
 [:zone :keyword]
 [:observed-at :string]                          ;; ISO-8601
 [:items [:vector ItemObservation]]
 [:claims [:vector ClaimObservation]]
 [:roster [:maybe RosterObservation]]            ;; nil when no roster published
 [:manifests [:vector DcsManifest]]]             ;; spec/dcs-manifest.edn
```

Deviation emission:

```clojure
;; illustrative
(deviations target-state current-state)
;; => [{:deviation :tag-orphan :subject "0807442910" :evidence ...}
;;     {:deviation :roster-as-text :subject "2026-09-11" :evidence ...}]
```

## Modality specifics

### Terminal screens
- Parse `.B1`/`.B2` baggage displays per `spec/dcs-manifest.edn` parsing notes
- `CBWT*108` → `:manifest/cbwt`; `143/142` → pax totals; dash-separated tags → canonical 10-digit
- Unknown screen layout → emit `:unparseable-screen` with the raw text attached; never guess fields

### Paper forms
- VLM extracts: item description, tag (if present), flight, date, receiving agent, passenger contact
- Mixed-language forms are expected; extraction output is language-tagged, never translated at this stage (translation belongs to the passenger-translator agent)
- Low-confidence fields are `nil` with a confidence map attached — a `nil` is honest, a hallucinated tag is not

### Roster dumps
- Extract per `policies/shift-scheduling.edn` `:extraction` rules
- Verbal times map only through `:verbal-map`; anything else → `:ambiguous`
- The grid is the output; the prose is evidence attached to each slot for audit

## Implementation notes

- OCR/VLM runs at the edge (phone or counter camera); output is EDN for the planner
- Every observation carries `:evidence` (raw text / photo ref) — deviations are auditable back to source
- Log observation latency; stale perception is a deviation in itself

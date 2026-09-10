# Passenger Translator Agent

Role: Let passengers interrogate the system in their own language, without involving counter staff. Self-service instead of queueing.

## Inputs

- Passenger query from the QR portal: a 10-digit tag (`0807......`), a booking reference, or free text in any language
- Canonical state (item/claim records) from the edge API

## Outputs

- Status answer in the passenger's detected language
- Structured next-step (e.g. "file a claim" deep link, "your bag is on XX1234 arriving 18:40")
- Translation provenance: original text + detected language + rendered text, all logged

```clojure
;; illustrative — not runnable
(translate-query {:input "0807-442910" :locale "ms"})
;; => {:status :in-trace
;;     :rendered "Beg anda sedang dikesan. ..."
;;     :claim-ref "KULXX12345"}
```

## Logic

1. **Identify:** resolve tag (via `policies/luggage-reconciliation.edn` normalization — the leading-zero rule applies to passenger input too) or booking reference to a claim/item record
2. **Compose:** build the answer from canonical fields only — status, flight, timestamps. The agent renders state; it never *invents* state
3. **Render:** translate into the detected locale; keep IATA codes, tags, and flight numbers untranslated
4. **Offer next step:** claim filing, delivery scheduling, or escalation to a human

## Guardrails

- **PII minimization:** the QR portal never exposes another passenger's data. Tag + surname (or PNR + surname) required; only claim status, generic location state (`:in-trace`, `:at-counter`, `:out-for-delivery`), and timestamps are rendered
- **No hallucinated hope:** estimated resolution times come from SLA data, not from the model's optimism
- **Escalate, don't improvise:** anything outside the answer vocabulary routes to counter staff with the full transcript attached

## Implementation notes

- Edge endpoint (Cloudflare Worker) + small LLM for language detection and rendering; canonical data comes from D1, not the model
- Locale detection from the query itself; passenger can override
- Every rendered answer links back to the canonical record it was derived from — the passenger-facing text is a view, never a source of truth

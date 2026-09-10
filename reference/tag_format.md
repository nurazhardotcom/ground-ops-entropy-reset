# IATA Bag Tag Format (License Plate)

Every checked bag carries a **10-digit license plate** per IATA Resolution 740. This is the primary key for everything in this repo — matching, tracing, claims.

## Anatomy

```
 0 807 442910
 │  │   └── serial (6 digits) — unique bag number issued at check-in
 │  └────── airline numeric code (3 digits) — who issued the tag
 └───────── baggage tag issuer code (1 digit) — 0 = standard interline tag
```

Example: `0807442910`

- Issuer code: `0`
- Airline numeric: `807` (AirAsia)
- Serial: `442910`

Humans write it `0807-442910` for readability. **The dash is presentation only.** Canonical storage is ten contiguous digits, as a *string*, never a number — leading zeros are load-bearing.

## The leading-zero gotcha

The most common data-entry deviation in the whole domain:

```
Canonical:  0807442910   (10 digits)
Typed:       807442910   (9 digits — leading zero dropped)
```

Staff read `0807-...` as "807 ..." and type 9 digits. A naive matcher fails. The engine's rule (`policies/luggage-reconciliation.edn` → `:restore-leading-zero`):

1. A 9-digit input is almost always a dropped leading zero
2. Pad left, retry the match, and **flag `:leading-zero-restored`** for audit
3. The flag feeds metrics — if restored matches are common, the fix is training or form design, not silent correction forever

## Validation

```clojure
;; illustrative — Malli schema from spec/dcs-manifest.edn
[:re {:description "10-digit IATA license plate"} #"^\d{10}$"]
```

Anything that isn't 10 digits after normalization is **not a tag** — route to manual review, never guess. A wrong match is worse than no match: it attaches a stranger's bag history to a passenger's claim.

## Notes

- The airline numeric code identifies the *issuing* carrier, which may differ from the operating carrier on codeshares
- Tag numbers repeat over time; matching always includes the flight/date window (`:exact-manifest-match`, same day ± 1)
- Home-printed and kiosk tags use the same 10-digit structure

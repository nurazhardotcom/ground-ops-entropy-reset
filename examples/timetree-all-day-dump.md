# Synthetic TimeTree All-Day Dump

**SYNTHETIC EXAMPLE** — no real staff or schedule data.

Exactly as it arrives when a roster is "published": one all-day calendar event, the 24-hour timeline grid completely empty. This is the perception agent's raw input — the *anti-schema* from `spec/roster-matrix.edn`. Normalization rules: `policies/shift-scheduling.edn`.

---

**Event: ALL DAY — 11 Sep**

```
L&F COUNTER — STAFF_A 0900-1700, STAFF_B 1300-2100 (cover),
STAFF_C off, standby: STAFF_D. Handover keys with STAFF_A.
STAFF_B covers break 1400-1445.
Pls confirm in chat by tonight.
```

---

**Event: ALL DAY — 12 Sep**

```
Counter: STAFF_B morning shift, STAFF_D afternoon shift.
STAFF_A off. STAFF_C TBC — will update.
```

---

### What the perception agent must survive here

- `0900-1700` — clean numeric range ✓
- `morning shift` / `afternoon shift` — verbal, resolvable only via `:verbal-map`
- `STAFF_C TBC — will update` — a slot that does not exist yet but occupies mental space
- `covers break 1400-1445` — an implicit micro-slot inside another slot
- `Handover keys with STAFF_A` — a handover fact with no structured home
- `Pls confirm in chat by tonight` — an action item smuggled into a roster
- Two consecutive days where `STAFF_B` ends 21:00 then starts "morning shift" — a `:rest-minimum` violation invisible in prose, glaring on the grid

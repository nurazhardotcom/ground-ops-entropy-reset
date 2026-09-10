# Synthetic Lost Property Form (as photographed)

**SYNTHETIC EXAMPLE** — no real passenger data.

What the perception agent's VLM extracts from. Handwritten, mixed-language, partially legible — the normal case at the counter, not the edge case.

---

```
LOST & FOUND / BARANG HILANG                    No: 0042

Tarikh/Date: 10/9/26        Masa/Time: 16:40

Nama/Name: A_____ RAHMAN
Penerbangan/Flight: XX1234
No. Tag/Bag tag: 807-443012        ← note: 9 digits as written

Barang/Item: beg hitam, ada strap merah,
             zip rosak sikit / black backpack red strap
             (laptop inside? tak pasti / not sure)

Dijumpai di/Found at: belt 3, arrival hall

Diterima oleh/Received by: STAFF_A

Tel: +6___________
```

---

### Extraction notes (what the perception agent should emit)

- Tag written as 9 digits → `:restore-leading-zero` → `0807443012` → flag `:leading-zero-restored`
- `tak pasti / not sure` → field `:contents-uncertain true`; low confidence stays `nil`-adjacent, never hallucinated
- Description is bilingual and duplicated across languages — extract once, tag both locales
- `STAFF_A` resolves against the staff registry
- The form's serial `No: 0042` is the paper world's primary key — recorded as `:paper-ref`, because the ledger must be able to point back at the physical artifact

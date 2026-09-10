# Aviation Taxonomy

Terms used across this repo, anchored to their real-world systems. Fact-checked against SITA WorldTracer documentation and IATA conventions.

## Baggage Irregularity Files (WorldTracer)

A **PIR** (Property Irregularity Report) is the umbrella report filed at the counter when something is wrong with a bag. WorldTracer then tracks the case as one of four file types:

| Code | Expansion | File Type | Meaning |
|------|-----------|-----------|---------|
| `AHL` | Advise if Hold | Delayed Bag File | Passenger filed a claim; the bag is missing. Up to 10 bags per file. |
| `DPR` | Damaged Property Report | Damaged Bag File | Bag arrived damaged or pilfered. |
| `OHD` | On Hand | On-Hand Bag File | We have a bag; nobody has claimed it. |
| `FWD` | Forward | Rush/Forward File | Bag must be forwarded to its tagged destination. |

Claim references issued to passengers start with `AHL`, `OHD`, or `DPR`.

### Amend / retrieve transactions

| Code | Meaning |
|------|---------|
| `AOH` | Amend an existing OHD file |
| `DOH` | Retrieve part or all of an OHD file |
| `AHH` | Amend an existing AHL file |
| `ADP` | Amend an existing DPR file |
| `QOH` | Query on-hand |
| `BOM` | Baggage on-hand message |

The matching/creation policy in `policies/luggage-reconciliation.edn` probes WorldTracer for an existing file **before** creating a new one — duplicate AHL/OHD files for the same tag are a known form of operational entropy.

## Systems

| Term | Meaning |
|------|---------|
| **DCS** | Departure Control System. Check-in, boarding, baggage reconciliation. The operational system agents actually touch on shift. |
| **GDS** | Global Distribution System. Reservations and ticketing (bookings), not day-of-operations. DCS ≠ GDS. |
| **Navitaire / New Skies** | The reservation + DCS platform used by many low-cost carriers. |
| **TE** | Terminal Emulator — the green-screen style text interface into the DCS. Screens are addressed by cryptic dot-commands (`.B1`, `.B2` for baggage displays; `CBWT*108` for checked-bag-weight). See `examples/navitaire-terminal-dump.txt`. |
| **WorldTracer** | SITA's global mishandled-baggage tracing network. The AHL/DPR/OHD/FWD files above live here. |
| **RT tag** | Rush tag — issued when a bag is forwarded without its passenger. |
| **License plate** | The 10-digit bag tag number. See `reference/tag_format.md`. |

## Why this taxonomy matters to the engine

Each file type is a **canonical state**, not a narrative: an AHL is open, in-trace, matched, or closed. The entropy-reset loop treats "passenger crowding the counter asking where their bag is" as a *perception problem* — the state exists in WorldTracer/DCS, but it is locked behind terminal screens and counter queues. The passenger-translator agent renders that state directly.

## Sources

- SITA WorldTracer Desktop contextual help, "Types of WorldTracer Files"
- WorldTracer training/glossary material (AHL "Advise if Hold", AOH/DOH/AHH/ADP transactions)

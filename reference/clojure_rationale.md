# Why Clojure Is the Notation

This repo has no runnable code. So why is every spec and policy written in EDN with Malli schemas instead of YAML and JSON Schema?

Because the entropy-reset engine **is** the Clojure value model. The notation isn't decoration — it's the thesis.

## The mapping

| Entropy-reset concept | Clojure concept |
|----------------------|-----------------|
| Target state / current state | Immutable values (EDN maps) |
| Deviation detection | Pure function of two values: `(deviations target current)` |
| Policies | Data, interpreted by a tiny engine — change policy by editing data, not code |
| Plans, tasks, logs | More data. Data all the way down |
| Agent boundaries | Effects quarantined at the executor; everything upstream is pure |
| Agent-to-agent messages | EDN/Transit serialization — "data is very easy to exchange between machines" |

The loop, one more time:

```clojure
;; illustrative pseudocode — not runnable
(-> (observe zone)                    ;; perception  → current-state value
    (deviations target-state)         ;; pure fn of two immutable values
    (plan policies)                   ;; policies are data; planner is their interpreter
    (execute actuators)               ;; effects quarantined at the edge
    (verify target-state)             ;; pure again
    (log ledger)))                    ;; append-only data
```

## Dimensions that matter here

Condensed from [this gist](https://gist.github.com/nurazhardotcom/a0579c3be2d8e98b89e1c2ac1643ec35) ("When is Clojure the right tool for the job?"):

- **Data-first modeling** — the gist's strongest point for this repo: Clojure "tends to model application as data, and data is very easy to exchange between machines." A roster, a manifest, a deviation list — all values.
- **Correctness** — immutability, functional style, spec/generative testing, REPL-driven verification. Deviation detection is exactly the kind of pure, testable core this rewards.
- **Serialization** — EDN natively; Transit for the wire; the JSON twin in `examples/` proves the same state crosses to edge/JS runtimes without schema drift.
- **No breaking changes ethos** — specs are contracts. A notation whose ecosystem treats backwards compatibility as sacred is the right home for contracts.
- **Startup time, solved by Babashka** — the gist's caveat becomes the implementation plan: when this spec eventually gets an executor, Babashka CLI gives Python/Ruby-fast startup for ops scripts, with `clojure.edn` reading these very files unchanged.

## What Clojure is *not* doing here

- No runtime in this repo. No deps.edn, no namespaces, no functions.
- The `.edn` files are the safe subset: readable by `clojure.edn/read-string`, no `#=` eval, no code.
- Malli snippets inside agent markdown are **illustrative specifications** — they tell an implementer what shape to build, in any language. A TypeScript port would encode the same contracts.

## The honest counterpoint

YAML would have worked (the toilet repo uses it). JSON Schema would have worked. But both treat data as a serialization afterthought. This domain — aviation ground ops — is *already* drowning in prose pretending to be state (terminal screens, all-day roster dumps, handwritten forms). The antidote is a notation where the data structure is the whole idea. That's EDN.

Schema is the contract. Data is the application. The loop is the product.

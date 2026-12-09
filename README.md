# vechoes.com
AI decision making for agents
...
# Vechoes Engine: Formal Specification & Control Architecture (`WO2020068025` · `UA 132430 U`)

**Live Reference Deployment:** [https://vechoes.com/](https://vechoes.com/)  
**R&D Roadmap (`MVP 1–5`) & Funding Specification:** [https://vechoes.com/support.html](https://vechoes.com/support.html)

---

## 1. Problem Formulation & Scope

Standard generative and retrieval pipelines treat candidate text fragments as equivalent inputs and optimize primarily for surface lexical or semantic similarity, without explicit mathematical bounds on:
1. **State & semantic drift** across iterative processing steps or changing context conditions;
2. **Non-additive / noisy synthesis**, where aggregating unverified or peripheral fragments degrades factual precision;
3. **Cross-channel corroboration**, where single-source claims or low-authority artifacts are treated with the same weight as corroborated evidence.

`vechoes-engine` models query processing and knowledge synthesis as a bounded, auditable multi-agent control loop governed by protocol **`WO2020068025` · `UA 132430 U`**.

---

## 2. Formal Model & Core Invariants

### 2.1 Spatio-Temporal State Vector & Horizon (`W3-VECTOR`, `C2-HORIZON`)
Each execution state is indexed in a structured vector representation:

$$\mathbf{v}_t = \text{V132430-}[Q, D, V]-[\text{SA} : s_t]-[\text{H} : h_t\text{d}]$$

where:
- $Q, D, V$ encode query parameters, domain/data dimensionality, and vector/variant configuration;
- $h_t$ denotes the temporal verification horizon (in days, e.g., $30 \to 45\text{d}$ upon super-additive gain);
- $s_t = \text{SA}$ denotes the **super-additivity coefficient** measuring whether multi-source/multi-agent combination yields net informational gain above baseline accumulation.

### 2.2 Ergodic Drift Bound (`C1-ERGODIC`, `W5-SWITCH`)
To prevent uncontrolled semantic or metric divergence across iterations, the control layer tracks drift $\delta_t$ against a nominal threshold:

$$\delta_t \le \delta_{\max}, \quad \delta_{\max} = 0.75$$

When $\delta_t > \delta_{\max}$ or environmental/input conditions shift beyond tolerance, the state machine triggers a structural rebuild mode (`COURSE_REBUILD`) rather than silently continuing drift accumulation.

### 2.3 Veristic Corroboration & Confidence Model (`C3-VERISTIC`)
Each candidate claim/source $i$ with channel type $c_i$, base relevance score $r_i \in [0, 1]$, and channel authority weight $a(c_i)$ is evaluated against:
- **Cross-channel quorum** $q_i$: number of distinct source channels (`document`, `openalex`, `crossref`, `endpoint`, `wikidata`, `wikipedia_en`, `wikipedia_uk`, etc.) sharing supporting lexical evidence ($\ge 2$ overlapping non-trivial tokens);
- **Noise & contradiction indicators** $\mathbb{I}_{\text{noise}}(i), \mathbb{I}_{\text{contra}}(i) \in \{0, 1\}$: detection of structural/encyclopedic noise markers (e.g., stubs, media discography/release markers, reference boilerplate) or explicit contradiction/debunking markers.

Composite veristic confidence is bounded to $[0, 0.99]$:

$$\text{Conf}(i) = \text{clip}_{[0,\,0.99]}\Big(0.55\,r_i + 0.35\,a(c_i) + \beta_{\text{quorum}}(q_i) + \beta_{\text{query}}(i) - \pi_{\text{noise}}\,\mathbb{I}_{\text{noise}}(i) - \pi_{\text{contra}}\,\mathbb{I}_{\text{contra}}(i)\Big)$$

where:
- $\beta_{\text{quorum}}(q_i) = \min\big(0.24,\; 0.12 \cdot \max(0, q_i - 1)\big)$,
- $\pi_{\text{noise}} = 0.25$, $\pi_{\text{contra}} = 0.20$.

A source is marked `veristicVerified = true` iff $\mathbb{I}_{\text{contra}}(i) = 0$ and $\big(c_i = \text{document} \;\lor\; q_i \ge q_{\min} \;\lor\; \text{Conf}(i) \ge 0.72\big)$.

### 2.4 Execution Ledger (`C4-LEDGER`)
Every evaluated run is recorded as a sequential ledger entry (`AC-VECHOES-...`) linking prior state lineage to current control telemetry (`NOMINAL` / `WARN` / `EMPTY`), source counts, corroboration ratios, and synthesis output.

---

## 3. Module Architecture & Current Empirical Limitations

- `vechoes_core_ua132430.js` — Core vectorization, drift evaluation, and protocol state primitives (`UA 132430 U`).
- `vechoes_agents_bundle.js` — Worker (`W1–W5`) and control (`C1–C4`) orchestration across retrieval, guarding, vectorization, quorum verification, ledgering, and synthesis.
- `veristic_fact_agent.js` — Dedicated `DedicatedVeristicAgent` (`C3-VERISTIC`) implementing channel weighting, cross-channel quorum counting, and noise/contradiction penalization.

**Known Engineering Limitations in `MVP 1`:**
1. **Definition Synthesis (`W5-SYNTHESIS`):** Pipeline telemetry may report `NOMINAL` (valid drift and partial quorum) while definitional queries (`"What is X?"`) still suffer from snippet aggregation noise if strict canonical-definition extraction is not enforced.
2. **Client-Side State:** Browser-local execution state means fresh visitors start without prior local ledger history unless seeded or persisted externally.

---

## 4. Roadmap (`MVP 1 → MVP 5`) & R&D Funding

Long-term engineering roadmap through **2030-12-31** with a total target budget of **1,000,000.0 USD**:
- **MVP 1 (Current):** Core protocol implementation (`WO2020068025` · `UA 132430 U`), `Agent Control` telemetry, and `veristic_fact_agent.js` on [vechoes.com](https://vechoes.com/).
- **MVP 2–5 (Planned):** Production external API/academic graph connectors, persistent verifiable ledger storage, formalized benchmark suite for drift/corroboration, and high-availability deployment.

Full roadmap, legal terms, and direct funding details (USD SWIFT/IBAN and local channels) are published at [https://vechoes.com/support.html](https://vechoes.com/support.html).

> Copy of the beta site's rules page, rules version 2026-11-18, for reading without a browser sign-in. If it differs from the site, the site is authoritative.
>
> **During the beta, a team may enter again 3 hours after its last entry.** This replaces the limit of one entry per UTC day described below.

Rules version 2026-11-18

# Competition rules

Website guide revision **2026-11-18**. Official results follow the merged backend rules and published campaign records, not a second frontend scoring implementation. Benchmark facts below come from the verified frozen packet. Policy changes are recorded in the dated changelog.

## 1. Task

Entrants build a **standalone SAT solver on an FPGA**. The design may be written in Verilog or Amaranth and must implement the fixed board interface published with the competition harness: the runner loads an instance over the fixed SoC bus, starts the solve, and reads the result and status from the design. A submitted host-side solver is not part of the entry — all satisfiability reasoning happens in the FPGA fabric.

- **One bitstream for all instances.** A single synthesized image must solve every instance of the round. Per-instance rebuilding, re-synthesis, or reconfiguration tailored to an instance is not allowed.
- **Fixed interface and abort.** The design must implement the documented load/start/status/result protocol and must honor a hardware abort signal so the runner can enforce the per-instance time limit cleanly.
- **Overclocking is allowed.** A design that misses timing at its declared clock is accepted and runs at that clock, labeled *overclocked* with the clock it ran at. It is scored like any other entry, so wrong answers cost what they always do (an invalid answer scores 2T; a wrong UNSAT is flagged in the public round and disqualifying in the final), and every board fault during its run counts against it: the board is reset and the instance counts as a time-out, never as a platform failure.
- **60-minute build.** Synthesis, place, and route for the target device must complete within 60 minutes on the competition build host.

## 2. Hardware and resource accounting

The target device is the **Lattice ECP5-85F** (ECP5-85F). Backend resource accounting is **entry-only usage over full-device totals**, excluding the fixed SoC. A report scoped `entry` is used directly; `soc-minus-baseline` is an approximate baseline subtraction performed by the backend and is labeled as such. The frontend never subtracts a shell estimate or substitutes CPU logical-memory figures for FPGA utilization.

The four device totals used for every entry are:

- Logic (LUT/register pairs): 83640
- Flip-flops: 83640
- Block RAM (18 Kbit EBR): 208
- DSP (18×18 multipliers): 156

An entry's **chip share** is the arithmetic mean of its four entry-used/full-device fractions:

chip share = ¼ · ( logic used / 83640 + FF used / 83640 + BRAM used / 208 + DSP used / 156 )

- The solver runs on **its own clock**; the fixed SoC bus runs at 50 MHz. Solve time is measured by the SoC: it counts design-clock cycles from an accepted `START` to `DONE` or `REJECTED`, and divides the count by the achieved design clock (register map section 9). Official builds always include this counter. The campaign records its timing basis: `soc` for this cycle-counter timing, or `host` elapsed time, which is used only for a build without the counter. The frontend preserves these labels and recorded seconds; it does not derive new times from cycles.
- There is **no off-chip memory** available to the solver beyond the fixed interface; clause storage lives in on-chip resources.
- Logical clause-store budgets are capacity constraints, **not** device utilization. Missing resource reports and unknown timing/fit diagnostics stay unavailable, never zero or an invented validation failure. Resource-number repeatability remains an open backend policy item.

## 3. Benchmark

The benchmark holds 210 instances in 56 families, frozen in a published split policy:

- **Public alpha set (70 instances):** 33 SAT / 37 UNSAT, tier sizes 6/24/23/17, 29 families. The manifest, checksums, and source evidence are published.
- **Held-out final set (140 instances):** 66 SAT / 74 UNSAT, tier sizes 13/47/45/35, 36 families. Identities and labels remain with the organizers.
- 9 families are shared between the two sets; the remaining families are disjoint.

**Labels and checking.** The public answer store records each instance's expected label (`sat` or `unsat`). These are truth labels only: SAT labels are not stored witnesses, and UNSAT labels are not independent proof certificates. During evaluation, a reported SAT answer is accepted only when the entrant's returned model is checked against the original clauses; a reported UNSAT is checked against the known label — no new proofs are produced. The full v2 source release notes that 13 replacement UNSAT claims are independently uncertified; this qualification is carried with the data rather than resolved here. Source licenses are mixed and unchanged; this site neither clears redistribution rights nor certifies upstream labels.

**Prior-public-data limitation.** The split policy itself records two limitations. First, the v2 corpus is already public: private final membership is recoverable as the public complement of that corpus, and family separation does not make the underlying data unseen. Second, clause shuffling is only cosmetic obfuscation — sorting clauses gives an easy order-independent fingerprint. The held-out final set therefore *limits but does not prevent* tuning to seen data; read alpha and final results with this limitation in mind.

**Tiers.** Tier names are capacity classes — loose instance-size bands used for reporting — not difficulty ranks. A tier with no complete evidence shows a dash, never a zero score.

## 4. Scoring

- **Recorded solve time.** Campaign outcomes and seconds come from the backend runner, excluding instance loading and model readback. Timing basis is shown alongside the measurements, so host timing is not mislabeled as a SoC measurement.
- **One run.** Each entry is evaluated in a single run per instance. Best-of repetitions are not selected, and rounds are never merged or averaged.
- **Backend outcome authority.** The frontend does not reclassify a reported outcome at the time limit. The current backend contributes `min(time_s, T)` for `sat_ok`/`unsat_ok` with a recorded time, and `2T` otherwise. Each snapshot carries its declared limit; the default is 5000 s.
- **PAR-2.** Backend-published PAR-2 and ranks are preserved, not reconstructed from rounded exports. A published full round has 70 instances for alpha or 140 for final. Incomplete or mismatched campaign exports are not silently treated as complete rounds.

### Per-instance outcomes

| Outcome | Condition | Contribution | Consequence |
|----|----|----|----|
| Completed answer | Backend `sat_ok` or `unsat_ok`, with recorded time *t* | min(*t*, *T*) | Backend outcome and published score retained |
| Timeout | No answer within 5000 s | 10000 s | — |
| Unknown | Design reports it cannot decide | 10000 s | — |
| Rejected | Design rejects the instance | 10000 s | Unsolved |
| Skipped | Instance exceeds declared capacity; design was not started | 10000 s | No observed runtime is invented |
| Invalid answer/status | Backend `invalid`, including an invalid model or malformed response | 10000 s | Unsolved |
| Wrong UNSAT | UNSAT reported on a source-SAT instance, even if late | 10000 s | Alpha: flagged, ranked below all clean entries. Final: disqualified. |
| Platform failure / unfinished campaign | No complete published round export | — | Not turned into invented solver results or penalties by this frontend |

Outcome classification and contributions (penalty = 10000 s, twice the 5000 s limit)

Observed attempt seconds, cycles, timing basis, and penalty contributions remain distinct. A penalty is never plotted as a measured runtime. Final per-instance evidence remains organizer-held.

### Worked example

Suppose an entry's four contributions on a four-instance round are \[10 s, 20 s, timeout, skipped\]. Then:

PAR-2 = (10 + 20 + 10000 + 10000) / 4 = 5007.5 s

## 5. Ranking

- **Dominance.** One entry dominates another when it is no worse on chip share and PAR-2 and strictly better on at least one. The backend computes fronts; the frontend does not recompute them from rounded exported coordinates or filtered views.
- **Fronts, then speed.** Nondominated entries form F1, then F2, and so on. Backend-published rank/front values determine official ordering, with PAR-2 determining speed within a front. Neither axis is weighted against the other.
- **Ties remain TBD.** The merged backend rules leave the sporting tie policy open. This frontend preserves the backend's published order and does not introduce shared competition ranks or its own tiebreaker. Exact fractions and shared ranks belong only to the separately labeled hypothetical illustrations.
- **Alpha flagged group.** Backend `tainted` entries with wrong UNSAT are shown below clean entries, with their separately computed fronts labeled “Flagged Fn”.
- **Final disqualification.** Backend `disqualified` entries are shown without a competitive rank or Pareto point. Their published aggregate diagnostics remain visible.
- **Build diagnostics.** The frontend preserves backend eligibility and reports resource scope, fit/timing diagnostics, and missing measurements honestly. Unknown diagnostics do not trigger the obsolete whole-image frontend eligibility checks.
- **Baselines.** Baseline entries are non-award reference FPGA entries (for example PigWeedSAT): they never affect competitor fronts or ranks and are listed separately with their correctness warnings. The downloadable CPU `baseline.original.csv` is separate original-order, conflict-capped context data — not a competition FPGA result and not a baseline entry.
- **Rounds never blend.** Alpha and final have independent datasets, ranks, and denominators. Final ranking never incorporates alpha scores.

### Campaign data interface

The static frontend accepts the real output of `backend/fpsat/leaderboard.py::write_results`: `leaderboard.json` plus `entries/<id>/{instances.csv,resources.json,build.json}`. Import a published round when building:

    python3 -B Site/tools/build_site.py --alpha-campaign /path/to/published-alpha
    python3 -B Site/tools/build_site.py --final-campaign /path/to/published-final

The adapter maps backend LUT counters to the frontend’s logic resource slot, preserves published PAR-2/ranks/fronts, and joins public alpha instance IDs to verified manifest size/order metadata. Runtime charts use only `instance`, `outcome`, and `time_s`, with `time_basis`, cycles, board, attempts, and retries retained as provenance. No solver needs conflict or learned-clause counters.

Alpha tier counts and mean penalized runtimes are derived from those public run records and verified manifest tiers; they are explanatory breakdowns, not replacements for the backend’s published overall score. Final tier breakdowns cannot be reconstructed from aggregate-only publication.

Future API producers can serve the same generated `fpsat-leaderboard/1` objects at the frontend’s round-data URLs. Resource bars and Pareto plots use published utilization and scores; per-instance plots use observed seconds and original input clause counts. Missing author/disclosure metadata or unavailable tier breakdowns remain explicitly unavailable rather than fabricated. Final imports read aggregates and build/resource metadata only, never final CSV rows, journals, or private manifests; final per-instance charts are intentionally unavailable. Raw campaign files are not copied into the public build.

**Publication boundary.** Backend rules §11 describe publishing all per-instance results. This frontend deliberately retains the narrower final-data boundary: public final aggregates and build/resource provenance only; final identities, labels, and per-instance records remain organizer-held. This is a frontend publication restriction, not a claim that the backend omits those records.

**CPU reference analytics.** The [capped CPU baselines](methodology.md) on the Methodology page use saved capped Kissat and MiniSat runs on the public 70-instance cohort, joined by instance identity and CNF hash. These original-order measurements mix historical/cache and native origins; they are not a controlled single-machine campaign or official submissions. Runtime plots use stable instance position and original input clause count, never learned or conflict clauses. Completed-only regression excludes capped attempts. Historical conflict counts remain descriptive values in the CPU source table only; no FPGA algorithm is required to report them. Missing wall times/model checks are not inferred.

## 6. Submissions, disclosure, and the AI Methods Award

### What an entry contains

- **Source at submission.** The complete solver source must be available at submission time; the evaluated artifact is built from a pinned commit.
- **Interface declaration.** An `info.yaml` at the repository root declares the design entry point, solver clock target, and the fixed-interface expectations used by the build harness.
- **Method disclosure.** Each entry declares its authorship method — *manual*, *AI-assisted*, or *agent-generated* — with a plain-text summary. Models and harness details may be disclosed optionally. Reused solver implementations and IP must be cited.

### AI Methods Award (optional, separate)

Entrants may additionally submit an AI Methods report of **at most 10 pages**, excluding references and appendices. Reports are reviewed on six categories, each scored 0–5: **Result, Agent contribution, Hardware insight, Generality, Explanation,** and **Reproducibility**.

The formula converting a Methods “Result” category score from leaderboard performance is **not yet specified** and will be published here before any Methods evaluation occurs. The Methods rubric is entirely separate from the implemented leaderboard: no Methods rankings are computed by this site, and Method scores never alter competition ranks.

### Submitting, following, and cancelling an evaluation

A team registers its public repository on the [account page](https://agentsat-beta.fly.dev/account.html) (beta sign-in required) and submits by pushing a `submission-*` tag; the site checks for new tags every minute, and a team enters at most once per UTC day (during the beta: again 3 hours after its last entry). Entries are evaluated one at a time, oldest first. The account page shows the team's evaluation as it runs: each stage, every instance as it finishes, what each board is running, and any faults.

**Cancelling.** A team can cancel its evaluation from the account page. A queued entry is withdrawn at once and the team may enter again that day. A running one stops after the instance it is on, frees its boards and is not scored; that day's entry stays used, so an evaluation cannot be restarted at will.

## 7. Changelog

Website updates and material policy changes are recorded below, newest first; scoring rules are never silently altered.

### 2026-11-18 — overclocking, and cancelling an evaluation

A design that misses timing at its declared clock is no longer rejected: it runs at that clock, labeled *overclocked*, and every board fault during its run counts against it (the board is reset; the instance is a time-out). Wrong-answer penalties are unchanged. A team can cancel its evaluation: a queued entry is withdrawn and the day is given back; a running one stops after its current instance and is not scored, and the day stays used.

### 2026-11-11 — campaign-backed, algorithm-neutral analytics

Removed the conflict-count plot and shared the remaining runtime/instance-size plots with public FPGA solver entries. Added campaign-export ingestion, timing/resource provenance, and aggregate-only final publication. After reconciling the merged backend, adopted its entry-only resource accounting, recorded timing basis, and published ranks/scores; tie policy remains TBD rather than a frontend shared-rank promise. This supersedes the initial website scoring interpretation below. Backend and deployment code are unchanged.

The frontend’s final aggregate-only publication boundary remains narrower than backend rules §11; backend-exported final per-instance records are not imported or exposed here. Alpha tier summaries are explanatory public-run breakdowns only.

### 2026-11-11 — Pareto fronts tab

Added a dedicated Pareto view with responsive axes, linked points, and front-then-speed ordering. Tooltip and table highlights stay synchronized across pointer, keyboard, and resize interactions. Escape dismisses the current tooltip; a new hover or focus starts another inspection. The CPU reference illustration uses saved public-70 timings, an explicit penalty model, and published hypothetical resource assumptions, clearly separated from measured FPGA results. Official scoring and publication boundaries are unchanged.

### 2026-11-11 — CPU reference analytics

Added an explicitly nonofficial capped-CPU preview, separate list/runtime-distribution views, linked solver details, and per-instance CPU/conflict/size analytics with completed-only regression. Competition scoring and final-data publication boundaries are unchanged.

### 2026-11-11 — website presentation

Added a composition table generated from the verified public benchmark metadata, a build-first local preview, and an integrated background light field. Dataset membership and scoring policy are unchanged.

### 2026-11-08 — initial website policy interpretation (superseded)

- Published the website statement of competition policy: front-then-speed Pareto selection with exact dominance and shared competition ranks.
- Fixed whole-implemented-image resource accounting over the four full-device totals (83640 logic, 83640 FF, 208 BRAM, 156 DSP), with chip share as the mean of the four fractions.
- Made the scoring boundary explicit: half-open success window below 5000 s, 10000 s penalty, single run, solve-only wall time, and complete tie-handling rules.
- Defined the answer-access and publication boundary: public alpha labels are truth labels (not stored witnesses or independent UNSAT certificates); final publication is entry-level aggregates only, with per-instance final evidence organizer-held.
- Corrected the benchmark qualification: the full v2 release includes 13 independently uncertified replacement UNSAT claims, and this qualification now travels with the published data.

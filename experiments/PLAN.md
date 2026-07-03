# Experiment plan — anticipatory congestion markets

**Audience:** an autonomous coding agent (Opus 4.8) executing this end-to-end.
**Goal:** build the simulation instrument, run the experiment matrix, analyze results, iterate 2–3 loops, and produce an arXiv-ready preprint.
**This document is self-contained. Read it fully before writing code.**

---

## 0. Mission and thesis

The repo's `README.md` proposes market-based transport network load balancing: per-segment, time-windowed access tokens with dynamic pricing. `demo.html` is a visual demonstration (three pricing regimes, identical demand) — treat it as motivation and a reference implementation of the mechanism's moving parts, **not** as the research instrument.

The paper's central claim to interrogate:

> Anticipatory markets — where token purchases reveal *intentions* about future network use — outperform reactive congestion pricing, and the gain decomposes into an **information** component and an **incentive** component.

Working title: *"The value of anticipatory information in congestion pricing: an agent-based study."* Target: arXiv preprint formatted for AAMAS/ACM-EC style review (mechanism + multiagent simulation).

Secondary contributions: (a) the **granularity frontier** — how spatial and temporal chunking of the network into priced units affects efficiency vs. market thinness; (b) equity outcomes under revenue recycling; (c) partial-adoption dynamics.

## 1. Ground rules

1. **Reproducibility is non-negotiable.** Every run: explicit seed, config file, git SHA recorded in the output manifest. Same config + seed ⇒ bit-identical results. No `time.time()`, no unseeded RNG anywhere in sim code.
2. **Paired demand streams.** All regimes within an experiment cell consume the identical trip stream (same origins, destinations, departure times, preferences). This is a variance-reduction technique — state it in the methods section.
3. **Metrics are defined here, before runs.** Do not invent favorable metrics after seeing results. Negative results get reported, not buried.
4. **Hold-out seeds.** Development and tuning on seeds 1–20. Final paper numbers on seeds 101–120, run once, after the design is frozen at the end of Loop 2.
5. **Keep the toy grid.** The 7×7 grid (as in `demo.html`) stays as the unit-test fixture and for intuition figures. Headline results run on Sioux Falls.
6. **No heavy dependencies.** Python 3.11+, numpy, pandas, scipy, matplotlib, pytest. No MATSim/SUMO — a purpose-built mesoscopic ABM is defensible for a mechanism paper and keeps the loop fast.
7. **Scope discipline.** Adversarial/manipulation experiments and human-subject anything are explicitly out of scope (future work section). If a phase stalls > ~2 sessions, cut scope per §10 fallbacks, log the decision, move on.

## 2. The instrument (`sim/` package)

Mesoscopic, discrete-time, within-day dynamics + day-to-day replanning.

### 2.1 Network
- Loader for TNTP format. Vendor `SiouxFalls_net.tntp` and `SiouxFalls_trips.tntp` into `experiments/data/` from https://github.com/bstabler/TransportationNetworks (24 nodes, 76 links; include attribution + license note).
- Internal representation: directed links with `free_flow_time`, `capacity` (per hour → per step), `length`.
- Also a `grid(n, seed)` generator matching the demo's topology for tests.

### 2.2 Traffic dynamics
- **Point-queue model.** Link traversal = free-flow time + queue delay; each link discharges at `capacity × Δt` vehicles per step; FIFO. Time step Δt = 6 s (600 steps/hour). Simple, standard, defensible; cite Zhang & Nie or similar in the paper.
- **Demand scaling:** simulate a 10% agent sample with capacities scaled ×0.1 (standard practice; sensitivity-check at 25% once in E6). Sioux Falls total demand ≈ 360k trips/day → ~36k agents. Simulate the AM peak: 3-hour window, departure times drawn from a peaked profile (triangular or empirical-shaped).
- **Agents:** origin, destination, departure time, value of time `VOT ~ Lognormal` (choose params so mean ≈ 1.0 in model units, σ giving ~4× ratio between 9th and 1st decile; cite VOT-heterogeneity literature).
- **Elastic demand (E6 only):** logit participation — trip cancelled/mode-shifted with probability increasing in generalized cost vs. a no-congestion reference.

### 2.3 Behavior
- **Planning:** at departure, agent picks the generalized-cost-minimizing path (time × VOT + money) given the information set its regime provides.
- **Information sets:** *reactive* = link travel times from the previous day + a within-day traffic report lagged L steps (default L = 5 min); *anticipatory* = additionally, current token sales per link-window (declared future occupancy).
- **En-route rerouting:** at nodes, with probability p and cooldown c (defaults from demo: p = 0.45, c = 2 links), re-evaluate remaining path; market agents sell-back/rebuy tokens on switch.
- **Day-to-day loop:** run D days; each day a fraction μ = 0.1 of agents re-plan departure-time ± route from experienced costs (best response with inertia). Converged when relative gap < 1% over 5 days or D = 60. Report the converged state, averaged over the last 10 days.

### 2.4 Validation gates (must pass before any experiment)
- V1: with no pricing, converged link flows on Sioux Falls correlate with published static UE flows (Frank–Wolfe on BPR; solve it as a check) — Pearson r > 0.9.
- V2: vehicle conservation, FIFO integrity, token accounting balances to zero (pytest invariants).
- V3: fundamental-diagram sanity — link outflow saturates at capacity under overload.
- V4: paired-stream determinism — same seed twice ⇒ identical metrics.

## 3. Regimes

| ID | Regime | Definition |
|----|--------|------------|
| R0 | **UE baseline** | No pricing, reactive info. Approximates user equilibrium. |
| R1 | **SO bound** | Static system optimum via Frank–Wolfe with marginal-cost link costs (BPR). Not an ABM run — an analytical lower bound on total travel time. Also report a dynamic quasi-SO: ABM with tolls = marginal external delay (computed from previous day). |
| R2 | **Cordon** | Flat fee crossing into the CBD node set (define ~6 central Sioux Falls nodes); fee swept over {low, calibrated-optimal, high} — pick the best-performing fee, i.e. compare against the *best possible* cordon. |
| R3 | **Market — reactive** | Token market, prices from bonding curve on *current window* sales, but agents route on reactive info only. |
| R4 | **Info — no prices** | Anticipatory info (declared intentions visible to all) but tokens are free. |
| R5 | **Market — full** | Tokens + anticipatory info (the mechanism as proposed). |
| R6 | **Market — MC-priced** | R5 but token price = estimated marginal external delay × mean VOT instead of the bonding curve (E3). |

Token mechanics (R3–R6): per link × window; buy at planning for projected arrival windows; sell-back at current price on reroute; window GC after expiry. Default window W = 5 min, synchronized. Revenue is recorded per agent for equity accounting.

## 4. Metrics (all runs)

- **Gap closure** (headline): `(TSTT_R0 − TSTT_regime) / (TSTT_R0 − TSTT_SO)` where TSTT = total system travel time. Report as % of price-of-anarchy gap recovered.
- Mean trip delay ratio (experienced / free-flow), P50/P90.
- Throughput within the peak; trips cancelled (elastic runs).
- **Welfare:** consumer surplus in money units = −(time × VOT + tolls paid − dividends received), summed and by VOT decile.
- **Equity:** delay ratio and welfare by VOT decile; Gini of welfare change vs R0.
- Revenue; price level and volatility (per-window CV); reroute counts; convergence gap trace.
- Market thinness: mean tokens sold per link-window (needed for E2 interpretation).

## 5. Experiment matrix

Each experiment: hypothesis → design → primary figure. Configs live in `experiments/configs/`, one YAML per cell.

### E1 — Decomposition: information vs. incentives (the paper's heart)
- **H:** anticipation and pricing are complements; each alone recovers less than half of what the combination does.
- **Design:** {R0, R3, R4, R5} × 20 seeds, fixed demand. The 2×2 is (prices: no/yes) × (anticipatory info: no/yes).
- **Watch for:** R4 herding — free intention-sharing without prices may oscillate (everyone avoids the same predicted jam). If it does, that *is* the result: information needs incentives to be stable.
- **Figure:** 2×2 gap-closure bars with CIs; day-to-day convergence traces.

### E2 — The granularity frontier (space × time chunking)
- **H:** there is an interior optimum in pricing granularity; finer units price congestion more precisely but thin out each market (noisier prices, worse forecasts, more transactions).
- **Design (R5 only):** sweep temporal window W ∈ {1, 2.5, 5, 10, 20, 40} min × spatial unit ∈ {individual link, corridor (contract degree-2 chains), zone (nodes clustered into ~6 zones, tokens per zone-entry)}. 18 cells × 10 seeds.
- Also one **asynchronous** variant: per-link W proportional to free-flow traversal time (short links get short windows), synchronized at the hour boundary — tests whether the naive global clock (the square-grid instinct) is actually a constraint.
- **Figure:** heatmap of gap closure over (W × spatial unit) + overlay contour of market thinness; the async point plotted as a star.

### E3 — Price formation: heuristic vs. marginal cost
- **H:** the exponential bonding curve is a serviceable approximation of marginal-external-cost pricing; quantify the gap.
- **Design:** {R5, R6} × bonding-curve steepness sweep k ∈ {0.25, 0.5, 1.0, 2.0} × 10 seeds. Small theory section: derive optimal token price in a two-route Pigou network; show where the curve deviates.
- **Figure:** gap closure vs. k with R6 as horizontal reference line; price-vs-marginal-cost scatter.

### E4 — Equity and revenue recycling
- **H:** precision pricing without recycling is regressive; with a uniform per-capita dividend it is more progressive than the best cordon.
- **Design:** {R2-best, R5} × recycling ∈ {none, uniform dividend, bottom-half dividend} × 20 seeds.
- **Figure:** welfare change vs. R0 by VOT decile, one panel per recycling scheme.

### E5 — Partial adoption
- **H:** participants benefit even at low adoption; non-participants are not made worse off (test it — they might be).
- **Design:** R5 with participation fraction f ∈ {0.05, 0.1, 0.25, 0.5, 0.75, 1.0}; non-participants behave as R0 agents. 10 seeds.
- **Figure:** delay ratio of participants vs. non-participants vs. f; identify break-even f.

### E6 — Robustness (one section, brief)
- Elastic demand on/off for {R0, R2, R5} (does the market's edge survive demand response?).
- Forecast error: agents mispredict arrival windows (±1, ±2 windows) — how gracefully does anticipation degrade?
- Demand level ×{0.75, 1.0, 1.25}; sample rate 25% spot-check; the 7×7 grid as topology check.
- **Figure:** tornado/small-multiples of gap closure under each perturbation.

## 6. Statistical protocol

- 20 seeds per cell for E1/E4 (10 for sweeps), paired across regimes. Report mean ± 95% CI (t-distribution over seeds); paired differences for regime comparisons.
- Convergence: exclude non-converged runs only with logged justification; report the count.
- Final numbers: rerun the frozen headline cells (E1, E2 optimum, E4) on hold-out seeds 101–120. Development numbers never appear in the paper.

## 7. Loop structure

**Loop 1 — instrument.** Scaffold `sim/`, pass validation gates V1–V4, pilot E1 at 5 seeds. *Exit:* gates green, pilot shows interpretable signal, `experiments/LOG.md` entry with pilot numbers and any spec deviations.

**Loop 2 — full matrix.** Run E1–E6 on dev seeds. Analyze. Refine mechanism parameters or fix design flaws (log every change and why). Rerun affected cells. Draft results section + all figures. *Exit:* design frozen, figures reviewed against the anti-checklist (no unlabeled axes, CIs everywhere, honest scales).

**Loop 3 — freeze and write.** Hold-out runs. Full paper draft. Internal red-team pass: attack your own claims (does E1's result survive E6's perturbations? is the E2 optimum robust across seeds?). Revise. *Exit:* compiled PDF + reproducibility appendix.

Keep `experiments/LOG.md` as an append-only decision log: date, what was run, what was learned, what changed. This becomes the paper's supplementary material and the audit trail.

## 8. Paper spec

- LaTeX in `paper/`, arXiv-compatible (single-column acmart or plain article; no venue-specific anonymization needed for the preprint).
- Outline: 1 Intro (congestion pricing → the anticipation gap) · 2 Related work (Vickrey; bottleneck models; electricity LMP as the working analogue; Singapore ERP + NYC cordon as practice; tradable credits literature — Yang & Wang) · 3 Mechanism (tokens, windows, price rules; granularity design space) · 4 Model (network, dynamics, behavior, validation) · 5 Experiments E1–E6 · 6 Discussion (equity, deployment via AV fleets/sub-networks, limitations) · 7 Future work (manipulation, privacy-preserving location proofs) · A Reproducibility.
- Figures: F1 mechanism schematic; F2 gap-closure headline bars; F3 E1 2×2 decomposition; F4 granularity heatmap; F5 equity deciles; F6 adoption curves; F7 robustness. All from `make figures`, no hand-editing.
- Every claim in the abstract must map to a numbered experiment.

## 9. Repo layout and tooling

```
sim/                  # engine: network.py, dynamics.py, agents.py, market.py,
                      #   regimes.py, metrics.py, runner.py
sim/tests/            # pytest: invariants (V2–V4), grid fixtures
experiments/
  PLAN.md             # this file
  LOG.md              # append-only decision log
  configs/            # one YAML per cell: {experiment, regime, params, seeds}
  data/               # vendored Sioux Falls TNTP + ATTRIBUTION.md
  results/            # gitignored; parquet + manifest.json (config, seed, git SHA)
analysis/             # notebooks/scripts → figures/ (committed) 
paper/                # LaTeX
Makefile              # make test | validate | e1 … e6 | analyze | figures | paper
```

- Runner CLI: `python -m sim.runner --config experiments/configs/e1_r5.yaml --seed 7`.
- A full E1 cell should complete in minutes, not hours; profile before optimizing; numpy-vectorize the queue model if needed. If Sioux Falls at 10% sample is still too slow for the sweeps, drop E2/E5 sweeps to 5 seeds before shrinking the model — and log it.
- Commit discipline per repo rules: feature branch, atomic conventional commits, never commit `results/`.

## 10. Risks and fallbacks

| Risk | Fallback |
|------|----------|
| Day-to-day loop doesn't converge under market regimes | Reduce μ, add cost-smoothing (EMA over 3 days); if still unstable, report within-day results with fixed plans + en-route rerouting only, and say so. |
| R4 (info, no prices) is degenerate/oscillatory | That's a finding — characterize the oscillation, don't suppress it. |
| V1 correlation < 0.9 | Debug BPR↔point-queue mismatch first (capacity units are the usual culprit); relax to r > 0.85 with logged justification only after inspection. |
| Granularity sweep too expensive | Coarsen to W ∈ {2.5, 5, 20} × {link, zone} and mark the frontier as coarse. |
| Sioux Falls CBD cordon is ill-defined (small network) | Use the 6 highest-betweenness nodes as the zone; document the choice; sanity-check one alternative zone in E6. |

## Kickoff checklist (first session)

1. Read `README.md` and skim `demo.html`'s CONFIG/World class for mechanism reference.
2. Scaffold `sim/` + `Makefile` + pytest; port the grid generator; write V2/V4 invariant tests.
3. Vendor Sioux Falls TNTP files; implement loader; solve static UE + SO via Frank–Wolfe (this gives R1 and the V1 gate).
4. Implement point-queue dynamics + R0; run V1–V4.
5. Open `experiments/LOG.md` with entry #1.

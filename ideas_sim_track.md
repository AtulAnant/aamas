# AAMAS 2027 — SIM Track (Modeling & Simulation of Artificial Societies)

*Drafted 2026-08-16. Deadlines: author registration **17 Sep 2026**, abstract **1 Oct 2026**, full paper **8 Oct 2026**, rebuttal 20–24 Nov, notification 21 Dec, camera-ready 25 Jan 2027. Conference: Hanoi, 3–7 May 2027. ~6.5 weeks to the abstract deadline.*

**Constraints targeted:** zero GPU, theory-first with confirmatory experiments, genuinely novel, real problem.

**Track scope (verified from the CFP).** SIM covers agent-based modeling and simulation of artificial societies and complex systems: ABM techniques, simulation of complex/social systems, **public policy evaluation through ABMs**, tools and platforms, **analysis, calibration and validation of simulations**, large-scale simulation, participatory simulation, and **LLM-supported simulation and modeling**.

**Deconflicted against your existing pipeline.** Your COINE/GTEP paper (*Who Pays When Agents Compose?*) is liability mechanism design. This shares no machinery with it — no liability rules, no mechanism design, no evidence games. The only thing carried over is the *method style* you already execute well: **measure one micro parameter for real → plug into a theorem → emit a macro statement nobody can wave away.**

---

# Recommendation — *The Validity Horizon*
### What an artificial society can and cannot tell you, and exactly when it stops

**Track:** SIM primary (calibration & validation; policy evaluation) · secondary: Innovative Applications & Societal Impact.

## One-line pitch

Every agent-based social simulation is used to answer a counterfactual question ("what if we ran this policy?"), and every such simulation is validated only against the world *as it is*. We prove that these two facts are in tension in a precise, quantitative way: micro-level modelling error is amplified by the society's own interaction structure, so a simulation that fits **all** observed macro data can rank two policies in the **wrong order**, and the number of simulated steps before that becomes possible — the *validity horizon* — is computable from the modeller's own simulator. We derive it, prove the bound is tight, characterise the query classes that survive, and audit canonical models to show most published conclusions are drawn past their own horizon.

## Why this problem is worth solving

This is the field's stated central open problem, and it currently has **zero** formal answers. Verified:

- *Validation is the central challenge for generative social simulation* (Artificial Intelligence Review, 2025) — a full critical review whose thesis is the title. Qualitative throughout.
- *Stop Drawing Scientific Claims from LLM Social Simulations Without Robustness Audits* (arXiv 2605.18890, 2026) proposes TRAILS, an audit **taxonomy**. It contains no theorems and no bounds; it demonstrates a 76-percentage-point swing in cooperation from a persona *formatting* change. Its listed future work is, literally, *"how micro- or meso-level instability propagates into macro-level outcomes."* **That sentence is this paper's Theorem 1.**
- *We Need Strong Preconditions For Using Simulations In Policy* (arXiv 2604.07838, 2026) argues preconditions are needed and supplies none.
- *AI Agents Alone Are Not (Yet) Sufficient for Social Simulation* (arXiv 2603.00113) and *Do LLMs Solve the Problems of ABM?* (arXiv 2504.03274) — same shape: correct diagnosis, no formalism.
- The 2008 JASSS folklore result — *micro-validity does not imply macro-validity* (Takadama et al.) — has been cited for eighteen years and has **never been quantified**.

So the community has a named problem, a growing pile of position papers, an audit checklist, and no theory. Meanwhile every LLM-society paper (OASIS, million-agent runs, election simulators, EconSimulacra digital twins) is drawing macro conclusions at horizons nobody has any grounds to trust. The people who need this are the ones already asking for it.

## The novel object: the validity horizon

Define it and the paper writes itself:

> **`H*` = the number of simulated steps after which the guaranteed error in your macro answer exceeds the effect size you are trying to detect.**

It is a function of two things a modeller can measure without ever knowing the truth: micro-fidelity `ε` and the society's amplification `L`. Nobody has defined this object. Parametric sensitivity analysis perturbs parameters inside a fixed structure and reports variance — it has no notion of "validated on the status quo, queried off it." Shadowing / indistinguishable-states theory (Judd & Smith) handles *state* error under a *known* model in physics. Structural sensitivity (Adamson & Morozov 2013) is ODEs in ecology, no agents, no interaction network, no policy contrasts. Simulation-based inference asks whether *parameters* are identified; we ask whether the *counterfactual* is — a strictly harder and more relevant question.

## Formal model

- Society of `N` agents, joint state `z_t`. Micro transition kernel `T` (the modeller's `T̂`, the world's `T*`).
- Macro observable `φ` (segregation index, infection count, opinion variance, Gini, cascade size), bounded.
- A **policy** `π` is an intervention on the micro rule: `T_π`. The query is a **contrast**
  `Δ(T) = E[φ(z_H) | π₁, T] − E[φ(z_H) | π₀, T]`.
- **Micro-fidelity** `ε = E_μ₀ ‖T̂(·|z) − T*(·|z)‖_TV`, expectation under the status-quo occupancy measure `μ₀`. Deliberately the *estimable* version: it is what held-out micro data measures.
- **Amplification** `L` = Lipschitz modulus of the population-level operator in Wasserstein distance on the empirical measure of agent states. `L < 1`: mean-reverting society. `L > 1`: cascades, tipping, contagion — i.e. everything ABMs exist to study.
- **The validation constraint, which is the whole point:** you observe the world only under `π₀`. You never observe `Δ(T*)`. This is not a data-collection failure; it is the definition of a counterfactual.

## Target theorems

**T1 — Error amplification and the validity horizon.**
```
|Δ(T̂) − Δ(T*)|  ≤  2‖φ‖∞ · ε · (L^H − 1)/(L − 1)
```
Two regimes fall straight out and they are the paper's spine:
- `L < 1`: bound collapses to `2‖φ‖∞·ε/(1−L)`, **independent of H**. Long-run answers are safe.
- `L > 1`: exponential in `H`. Define
  `H*(τ) = log(1 + τ(L−1)/(2‖φ‖∞ε)) / log L`,
  the last step at which the answer is guaranteed to resolve an effect of size `τ`.

**T2 — The bound is tight, and rankings reverse.** *(The theorem that makes this a paper rather than an exercise.)* Construct `T̂, T*` with `‖T̂ − T*‖ ≤ ε` such that:
- (a) they induce **identical** distributions over every trajectory under `π₀` — so no status-quo validation at any sample size, even on full micro traces, can tell them apart; and
- (b) `|Δ(T̂) − Δ(T*)| = Ω(ε·L^H)`, with **opposite signs** once `H > H*`.

Two forms, and include both. *Strong form:* the rules agree on the `π₀`-reachable set and differ only where the policy pushes the population — airtight, and the honest statement of the Lucas critique as an identifiability result with a rate. *Weak form:* the rules differ **on** the observed support but are indistinguishable under the finite set of statistics anyone actually calibrates on — less trivial, closer to practice, and where the moment-matching mathematics lives. The weak form is the one to lead with.

**T3 — Emergence buys non-identifiability.** *(The quotable one.)* If the model has a tipping point inside the policy-reachable set, the **sign** of the policy effect is not identified from any amount of status-quo macro data, for any `ε > 0`. Contrapositive, and say it out loud in the abstract:

> **An ABM's macro answer is provably trustworthy exactly in the regime (`L < 1`) where a mean-field or regression model would have sufficed. The regime that justifies building the ABM at all is the regime that voids its counterfactual guarantee.**

**T3′ — The network corollary.** *(Where the multi-agent bite lives.)* For threshold and contagion dynamics on a network, `L` is governed by the leading eigenvalue of the adjacency/interaction matrix: `L ≍ λ_max(A)·p`. Therefore

> **The better connected the simulated society, the shorter its validity horizon.**

Single-agent models have no `λ_max`. This corollary exists only because the system is multi-agent, it is specific, it is testable in an afternoon, and it is the sentence that stops a reviewer writing "this is generic dynamical systems."

**T4 — What survives (the positive half — do not skip it).** Characterise the queries that remain identified even when `L > 1`:
- **(a) Sign / direction queries under monotone policies.** If `T` is stochastically monotone and the policy acts monotonically on the micro rule, a coupling argument identifies the *direction* of the macro effect even though the *magnitude* is unidentified. This turns modellers' folklore — "trust the direction, never the number" — into a theorem, with the exact conditions under which the folklore is wrong.
- **(b) Bounded-horizon queries:** `H < H*`.
- **(c) Invariants:** macro quantities conserved across the whole plausible neighbourhood of micro rules.
- **(d) Possibility vs. magnitude:** "can a cascade occur at all" is robust; "how big" is not.

The paper's deliverable in one line: **artificial societies are valid for directions, possibilities and short horizons; they are not valid for magnitudes at long horizons, and no amount of calibration repairs this.** That is a taxonomy people will adopt, and it is proved rather than asserted.

**T5 — The diagnostic (turns theory into a tool).** Both `L` and `ε` are estimable by the modeller with no access to ground truth:
- `L̂`: coupled-run estimator — run simulation pairs from initial states differing in one agent, regress log macro divergence on `t`. A macro-observable Lyapunov exponent. Seconds per model.
- `ε̂`: from held-out micro data. For LLM agents, `1 −` (action-match rate against a public human behavioural dataset) is a direct lower bound on TV.
- Output: a **validity certificate** — *"for this model, this observable, and effect size τ, H\* = 23 steps."*

Three of T1–T4 plus T5 is a strong SIM paper. **T2 and T3′ are the priorities**; T1 alone is a homework exercise and must not be the headline.

## Experiments — all laptop CPU, ≤$50 of API, and E4 is optional

**E1 — Tightness.** Instantiate T2's construction in a real ABM (threshold cascade on a network) and show the predicted `Ω(ε L^H)` divergence rate is attained, not just bounded. Confirms the theory is sharp, not vacuous. Minutes of CPU.

**E2 — A real, reproducible sign reversal.** *(The crown jewel.)* Build two contagion/segregation models that are statistically indistinguishable on every status-quo macro statistic a modeller would calibrate on — fit them properly, show the calibration passes — and then demonstrate they rank two plausible interventions in **opposite order**. Not a pathological counterexample: natural rules, natural policy, published-style calibration. One figure: two curves lying on top of each other pre-intervention, diverging and crossing after. That figure is the paper.

**E3 — Audit the canon.** *(The money shot, same pattern as your liability paper's E3.)* Compute `L̂`, `ε̂`, `H*` for 5–7 canonical open models — Schelling segregation, Granovetter threshold cascade, SIR-on-network, Deffuant/Hegselmann–Krause opinion dynamics, Axelrod culture, Sugarscape wealth/Gini — plus one reproduced LLM-society setup. Compare each model's `H*` against the horizon at which its literature draws conclusions. Target sentence:

> *"Of the k canonical artificial societies we audited, j report macro conclusions at horizons beyond their own validity horizon, by a median factor of m."*

Every one of these models runs in seconds. Highest figures-per-hour in the whole plan.

**E4 — Measure `ε` for LLM agents (optional, ~$20–50 or a local 8B model).** Take an existing public dataset of human behaviour in a repeated social setting (repeated games, opinion updating, public-goods contributions — no new human subjects). Measure LLM-agent per-step action-match against held-out human actions → `ε̂`. Plug into T1 with the `L̂` of the corresponding society. Emit: *"the best measured LLM micro-fidelity today gives H\* ≈ h steps for this society; published LLM-society papers report conclusions at 10h."* This is what makes the paper land in the LLM-simulation conversation rather than only the classical-ABM one.

**Cut order:** E4 → E1. The paper stands on T1–T3′ + T5 with E2 and E3.

## Related work to position against (read each before writing)

| Anchor | What it gives | Your delta |
|---|---|---|
| TRAILS, arXiv 2605.18890 (2026) | robustness audit taxonomy for LLM sims; empirical butterfly effects | no theory; its stated future work *is* your T1. Cite as motivation, not competition |
| *Validation is the central challenge…* (AI Review 2025) | the field's framing of the problem | qualitative review; you supply the missing formalism |
| arXiv 2604.07838 — strong preconditions for policy sims | argues preconditions are needed | supplies none; `H*` is a precondition you can actually check |
| Takadama et al. (JASSS 2008), micro/macro validation | the folklore claim | never quantified in 18 years; T1 quantifies it |
| Global/parametric sensitivity analysis for ABMs | variance decomposition over parameters | fixed structure, no interventional query, no notion of "validated on status quo". Structural ≠ parametric |
| Judd & Smith — indistinguishable states, shadowing time | state error under a known model | model error is *structural* here, the query is *counterfactual*, and the system is a society not a fluid |
| Adamson & Morozov (2013), structural sensitivity | qualitative change from equally-fitting model forms | ODEs, ecology, no agents, no network, no policy contrasts, no horizon |
| Simulation-based inference / ABM calibration (NRE, Bayesian, differentiable ABMs) | parameter identifiability from summary statistics | parameter identifiability ≠ counterfactual identifiability. T2 shows perfect parameter fit is compatible with a reversed policy ranking |
| Lucas critique | the intuition | qualitative and assumes you know the structural model. You give a rate, a horizon, a tight lower bound, and the class of surviving queries |
| Robust Decision Making (Lempert/RAND) | run many models, pick robust policies | a decision heuristic with no identifiability theory. T4 tells RDM *which* robustness it can hope for |
| Errors and Artefacts in ABM (JASSS 2009); Edmonds & Hales replication | implementation artifacts | catalogues of ways to be wrong; no metric, no bound, no test |

## Risks and how to kill them

- **"T1 is just Grönwall / error propagation."** True, and that is why **T2 is the paper**. A one-sided bound proves nothing about the world; the matching lower bound with sign reversal does. Lead with T2 and T3′, present T1 as setup.
- **"Obviously you can't extrapolate off support."** Agreed in the abstract; the contribution is quantitative — *how far* off support, *how much* amplification, *how many* steps before the sign flips — plus E3 showing that for real ABMs with tipping points the fatal excursion is tiny and the published literature is routinely past it. Lead the weak form of T2, not the strong form, for exactly this reason.
- **"This is purely negative."** T4 is the positive half and must be in the abstract. T5 ships a tool. Frame the paper as *"here is what social simulation is licensed to claim,"* never as *"social simulation doesn't work."*
- **"Where is the multi-agent system?"** T3′ (`λ_max` → shorter horizon) and E3's network sweep. Nothing in the paper reduces to a single-agent dynamical system.
- **Scope creep.** Do not try to cover LLM societies *and* classical ABMs equally. Classical ABMs are the substrate (cheap, canonical, reproducible); LLM societies are one section (E4) and the reason the topic is urgent.

## Six-week plan against the 8 Oct deadline

| Week | Work |
|---|---|
| 1 (Aug 17–23) | Read the anchors above; lock the formal setting (kernel, Wasserstein `L`, contrast `Δ`); prove T1 and the `H*` definition |
| 2 | **T2 both forms** — this is the make-or-break week. If the weak form resists, fall back to the strong form + a stronger E2 |
| 3 | T3, T3′ (network/`λ_max`), T4(a) coupling argument; drop T4(c) if it stalls |
| 4 | E2 (sign reversal) and E3 (canon audit); figures |
| 5 | T5 estimators + E1; writing: intro, model, theorems |
| 6 (to Oct 1/8) | E4 if time, related work, polish, abstract submission, buffer |

---

# Verified alternates

Ranked by remaining room in the literature, which I checked rather than assumed.

### A2 — Reflexive artificial societies *(gap real, theory may be thin; superb cheap experiment)*
Simulation results now enter the population being simulated: forecasts get published and change behaviour, and LLM agents are trained on the very social-science corpus a modeller is trying to test. **Cheap and striking experiment:** do LLM agents reproduce Schelling, Asch, Milgram, or the tragedy of the commons because they are *simulating* the mechanism, or because they have *read the textbook*? Contamination test — perturb the setup away from the canonical presentation and watch the result survive or evaporate. If it evaporates, every LLM-society validation-by-replication result in the literature is compromised, which is a big claim cheaply obtained. **Theory:** classical existence of a correct public prediction (Grunberg–Modigliani 1954, Simon 1954) by fixed point; the open part is computability/learnability of the fixed point and its manipulability by the forecaster. **Risk:** the empirical half is a strong workshop paper on its own but the theoretical half may not reach AAMAS depth. Good fallback, and it composes with the recommendation as a section.

### A3 — Timescale-heterogeneous hybrid societies *(medium novelty risk)*
Human agents adapt over months, AI agents over seconds. Model a society with a fast-adapting minority embedded in a slow-adapting majority and characterise how conventions, norms and equilibria change as the fast fraction grows — does fast adaptation of a minority destabilise conventions that were stable under homogeneous timescales? Clean theory (adiabatic elimination, evolutionary dynamics with heterogeneous rates), cheap simulation, obviously topical. **Risk:** adjacent to the committed-minority/critical-mass literature (Centola; Ashery et al. on convention formation in LLM populations) and to multi-timescale evolutionary game theory. Take it only if you can name the theorem those literatures cannot already produce.

### A4 — Sample complexity of emergence claims *(low risk, lower ceiling)*
How many runs are needed to certify that a "stylised fact" is a property of the model rather than finite-size noise or a garden of forking paths? A power analysis and multiple-comparison discipline for ABM claims. Genuinely useful, clearly SIM, cheap. **Risk:** reads as methodology housekeeping and will be reviewed as incremental unless a real hardness result appears. Best used as a section of the recommendation (it is how you make E3's audit statistically defensible), not as a standalone paper.

### Ruled out — already claimed
- **"LLM social simulations need robustness audits"** as a framing — taken by arXiv 2605.18890 (TRAILS), May 2026. Do not restate it; build the theory it asks for.
- **"Validation is the central challenge"** as a review — taken (AI Review 2025).
- **Parametric sensitivity/uncertainty analysis for ABMs** — mature, multiple frameworks, no room.
- **Monoculture / correlated-model effects** — already ruled out in your `ideas.md` and independently crowded.

---

## Sources

- [AAMAS 2027 Call for Papers](https://warwick.ac.uk/fac/sci/dcs/aamas2027/calls/)
- [Stop Drawing Scientific Claims from LLM Social Simulations Without Robustness Audits — TRAILS (arXiv 2605.18890)](https://arxiv.org/pdf/2605.18890)
- [Validation is the central challenge for generative social simulation (Artificial Intelligence Review, 2025)](https://link.springer.com/article/10.1007/s10462-025-11412-6)
- [We Need Strong Preconditions For Using Simulations In Policy (arXiv 2604.07838)](https://arxiv.org/pdf/2604.07838)
- [AI Agents Alone Are Not (Yet) Sufficient for Social Simulation (arXiv 2603.00113)](https://arxiv.org/pdf/2603.00113)
- [Do Large Language Models Solve the Problems of Agent-Based Modeling? (arXiv 2504.03274)](https://arxiv.org/html/2504.03274v1)
- [LLM-Based Social Simulations Require a Boundary (arXiv 2506.19806)](https://arxiv.org/pdf/2506.19806)
- [Takadama, Kawai & Koyama — Micro- and Macro-Level Validation in Agent-Based Simulation (JASSS 11(2)9)](https://www.jasss.org/11/2/9.html)
- [Galán et al. — Errors and Artefacts in Agent-Based Modelling (JASSS 12(1)1)](https://www.jasss.org/12/1/1.html)
- [\[In\]Credible Models — VV&A of ABMs to Support Policy-Making (JASSS 27(4)4)](https://www.jasss.org/27/4/4.html)
- [How to keep it adequate: a protocol for ensuring validity in agent-based simulation](https://literatur.thuenen.de/digbib_extern/dn065643.pdf)
- [Towards Standardizing Validation Practices in ABM: A Hierarchical Validation Framework (ACM TOMACS)](https://dl.acm.org/doi/10.1145/3769857)
- [Fagiolo et al. — A Critical Guide to Empirical Validation of Agent-Based Models](https://faculty.sites.iastate.edu/tesfatsi/archive/tesfatsi/EmpValid.Fagiolo.2006-14.pdf)
- [Global sensitivity/uncertainty analysis for agent-based models (Reliability Engineering & System Safety)](https://www.sciencedirect.com/science/article/abs/pii/S0951832013000999)
- [Judd & Smith — A guide to using shadowing filters for forecasting and state estimation](https://www.sciencedirect.com/science/article/abs/pii/S0167278909001328) · [Smith — Disentangling Uncertainty and Error](https://link.springer.com/chapter/10.1007/978-1-4612-0177-9_2) · [Consistent nonlinear dynamics: identifying model inadequacy](https://arxiv.org/pdf/nlin/0401024)
- [Simulation-Based Inference in ABMs Using Spatio-Temporal Summary Statistics (ICCS 2025)](https://www.iccs-meeting.org/archive/iccs2025/papers/159080233.pdf) · [Bayesian calibration of differentiable ABMs (arXiv 2305.15340)](https://arxiv.org/pdf/2305.15340) · [On the parameter identifiability problem in ABM economic models (arXiv 1602.01271)](https://arxiv.org/pdf/1602.01271)
- [Robust Decision Making (RAND)](https://www.rand.org/pubs/tools/TL320/tool/robust-decision-making.html) · [Policy Robustness & Uncertainty in Model-based Decision Support (arXiv 2510.11177)](https://arxiv.org/pdf/2510.11177)
- [Banisch et al. — Agent Based Models and Opinion Dynamics as Markov Chains (arXiv 1108.1716)](https://arxiv.org/pdf/1108.1716) · [Equation-Free Multiscale Computations in Social Networks (arXiv 0903.2646)](https://arxiv.org/pdf/0903.2646)
- [From Plausible to Causal: Counterfactual Semantics for Policy Evaluation in Simulated Online Communities (arXiv 2604.03920)](https://arxiv.org/html/2604.03920)
- [Modeling Earth-Scale Human-Like Societies with One Billion Agents (arXiv 2506.12078)](https://arxiv.org/pdf/2506.12078) · [EconSimulacra (arXiv 2606.26883)](https://arxiv.org/pdf/2606.26883) · [Integrating LLM in Agent-Based Social Simulation (arXiv 2507.19364)](https://arxiv.org/pdf/2507.19364)
- [Reflexivity as Prompt (arXiv 2606.00061)](https://arxiv.org/abs/2606.00061)
- [MABS 2026 Call for Papers (workshop fallback venue)](https://mabsworkshop.github.io/cfp/)

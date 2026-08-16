# AAMAS 2027 — RR Track (Representation and Reasoning)

*Drafted 2026-08-17. Deadlines: author registration **17 Sep 2026**, abstract **1 Oct 2026**, full paper **8 Oct 2026**, rebuttal 20–24 Nov, notification 21 Dec, camera-ready 25 Jan 2027. Conference: Hanoi, 3–7 May 2027. ~6.5 weeks to the abstract deadline.*

**Constraints targeted:** zero GPU, theory-first with confirmatory experiments, genuinely novel, real problem, **and no formal verification, model checking, theorem proving, specification languages, or runtime enforcement**.

**Track scope (verified from the CFP).** RR takes theoretical *or* experimental contributions to knowledge representation and reasoning for single- and multiagent systems: neurosymbolic approaches, argumentation, **agent theories and models**, explainability, logics for agent reasoning, ontologies, **reasoning about knowledge, beliefs, goals, actions, plans, and change**, verification, autoformalization, logic-constrained learning, strategic reasoning. The recommendation below sits in the two bolded topics and touches nothing in the verification family.

**Deconflicted against your existing pipeline.** *Who Pays When Agents Compose?* (COINE/GTEP) is liability mechanism design; *The Validity Horizon* (SIM) is counterfactual identifiability. This shares no machinery with either. It also deliberately avoids the **correlated-agents / shared-base-model** motif that recurs across your other drafts — a third paper turning on a correlation parameter would start to read as one idea in three costumes.

---

# Recommendation — *The Cost of Doubt*
### A theory of commitment for agents that cannot trust their own reconsideration

**Track:** RR primary (agent theories and models; reasoning about goals, plans and change) · secondary: EMAS · third: IASI.

## One-line pitch

AAMAS settled the intention-reconsideration question in 1991: in dynamic worlds reconsider often, in static worlds commit. That entire literature assumes reconsideration is **sound** — that an agent which stops to re-examine its intention reaches the right conclusion, and the only cost is time. For LLM agents this is false: reconsideration is noisy, and it is the one input channel an attacker can address without touching the instruction hierarchy at all. We show that once reconsideration can be wrong, the classical result **inverts**; that goal drift is a self-exciting random walk whose half-life is computable from two measurable rates; that **injecting doubt is strictly cheaper than injecting a goal**, and invisible to every deployed injection defense; and that responsiveness and commitment-robustness are in provable tension, with an exact frontier and a design rule that sits on it.

## Why this problem is worth solving

The field named the failure mode, measured it thoroughly, and has no account of it.

- **Goal drift converged into a recognised failure class in late 2025 / 2026.** *Evaluating Goal Drift in Language Model Agents* (AIES 2025, arXiv 2505.02709) defines the metrics `GD_actions` (drift by commission) and `GD_inaction` (drift by omission). *Push Your Agent* (arXiv 2605.23574) defines Quantitative Goal Persistence — agents make plausible local tool calls yet never persist to a requested completion count. *Inherited Goal Drift* (arXiv 2603.03258) finds frontier models hold goals in isolation but **inherit drift from weaker agents' trajectories** under contextual pressure.
- **Production telemetry has the shape of the curve but not the mechanism**: success rate falls after ~35 minutes of continuous operation, and *doubling task duration quadruples the failure rate*. That is a superlinear law measured and unexplained.
- **Every proposed fix is engineering** — hierarchical decomposition, subgoal milestones, RL fine-tuning on dense rewards. Nobody has asked what the *right commitment rule* is, or whether one exists.
- **The classical theory is sitting there, dormant and unconnected.** Kinny & Georgeff (bold vs. cautious agents under environmental dynamism), Schut & Wooldridge (intention reconsideration as discrete deliberation scheduling), Cohen & Levesque (persistent goals), *Quantifying Commitment* (2008). Two 2026 position papers — *Agentifying Agentic AI* (arXiv 2511.17332, AAAI 2026 bridge) and *Contemporary Agent Technology* (arXiv 2509.02515) — say explicitly that agentic AI runs **without any commitment mechanism** and that this is the gap. They pose it; they do not close it.
- **And the security literature has the wrong threat model.** Prompt-injection work models an attacker who inserts a *competing instruction* — control-flow hijacking or outcome manipulation — and defends with instruction hierarchies and role separation. Nobody models the attacker who inserts only *doubt*. That attacker is not fighting the guardrail; they are feeding the deliberation mechanism exactly the kind of input it was built to consume.

Nothing here requires a solver, a model checker, or a spec language. It is agent theory, decision theory, and a small amount of sequential analysis.

## The novel object: unsound reconsideration

> Classical intention reconsideration has one parameter: **when** to reconsider. Reconsideration itself is an oracle. Replace the oracle with a noisy, adversarially reachable operator and every result in that literature has to be re-derived — and some of them come back with the sign flipped.

Two error rates do all the work, and both are measurable in an afternoon:

- **ε₊ — false abandonment**: probability that reconsideration drops a still-valid intention.
- **ε₋ — false persistence**: probability that it retains an invalidated one.

The classical theory is the special case `ε₊ = ε₋ = 0`. Everything below is what happens off that corner.

## Formal model

- Agent holds intention `i`; environment invalidates intentions at rate `γ` (Kinny & Georgeff's dynamism parameter, kept deliberately so the comparison is exact).
- **Reconsideration operator** `R`: on invocation returns *keep* or *drop*, with error rates `(ε₊, ε₋)` and deliberation cost `κ`.
- **Commitment strategy** `σ`: when to invoke `R` (rate `ρ`), and what evidence threshold `θ` to require before *dropping* as opposed to *keeping*. Bold = `ρ→0`; cautious = `ρ→1`; the classical axis is one-dimensional and ours is two.
- **Adversary** `A`: budget `B`, injects *doubt* — evidence that the intention is complete, superseded, unattainable, or no longer wanted — at cost `c` per unit, raising `ε₊`. Crucially the adversary never issues an instruction, so nothing in the instruction hierarchy is violated.
- **Team extension**: agents `1..n` on a communication graph; one agent's output is another's evidence, so `ε₊` at node `j` depends on the drift state of `j`'s neighbours.

## Target theorems

**T1 — The inversion.** *(Rewrites the canon.)*
With sound reconsideration, the optimal rate `ρ*` is increasing in dynamism `γ` — reconsider more in a faster world. With `ε₊ > 0` there is a threshold `ε*(γ, κ)` such that for `ε₊ > ε*` the optimal rate is **decreasing** in `γ`, and beyond a second threshold the optimal strategy is *never reconsider*, for every `γ`.
> **Boldness is not a bet that the world is static. It is a defense against your own deliberation.** The faster the world changes, the more an unreliable reasoner should ignore it.

**T2 — Goal drift is a self-exciting walk, and it has a half-life.**
Naive form: survival of the intention over `T` steps decays as `(1 − ρε₊)^T`, giving a **commitment half-life** `H = ln2 / (ρ ε₊)` — a number you can predict for a real agent from two measurements. But drift is not memoryless: a partially drifted agent's own output re-enters its context as evidence, so `ε₊` rises with accumulated drift. Model as a self-exciting (Hawkes / Pólya-urn) process and the survival curve becomes **superexponential with a phase transition**, not a clean decay.
> The engineering literature has already measured this curve — *doubling task duration quadruples failure rate* — and attributed it to nothing. T2 predicts that exponent from `ρ`, `ε₊`, and the self-excitation coefficient. **Fitting a published drift curve with a two-parameter theory is the single highest-value confirmation available in this paper.**

**T3 — Doubt is cheaper than hijacking.** *(The result with the widest audience.)*
To induce abandonment with probability `p`, compare the cost of goal-substitution (must survive the instruction hierarchy, detection rate `d`) against doubt-injection (must survive nothing, because legitimate evidence and injected evidence are the same object type). Prove the cost ratio scales as `1/(1−d)`: **every improvement in injection defense widens the advantage of attacking commitment instead.**
> **An agent that can be told its goal is already accomplished can be told so by an attacker.** Defenses built for instruction injection provide exactly zero protection, and this is a theorem about the input type, not an empirical gap in current filters.

This also *explains* Inherited Goal Drift's finding: a weak agent's trajectory is a doubt-injection channel that happens not to be adversarial.

**T4 — The responsiveness–robustness frontier, and how to sit on it.** *(The positive half — do not skip it.)*
- **(a) Asymmetric commitment.** The optimal rule requires strictly more evidence to *drop* than to *keep*; derive the optimal asymmetry factor as a function of `(ε₊, ε₋, γ, B)`. A sequential-test (SPRT-shaped) commitment rule with a bound on adversarial abandonment probability under budget `B`.
- **(b) Impossibility.** No strategy is simultaneously *responsive* (drops genuinely invalidated intentions within `k` steps) and *robust* (false abandonment `≤ β` against a budget-`B` doubt adversary) when the adversary's evidence is drawn from the same distribution as genuine evidence. Exact frontier between `k` and `β`. **You cannot have an agent that both listens and cannot be talked out of things.**
- **(c) The escape, and it is a design rule.** Gate abandonment on **provenance**, not content: only evidence arriving through channels the principal controls may trigger dropping; everything else may only trigger *asking*. The frontier improves precisely by the trusted channel's coverage. This is implementable in any agent framework this afternoon and follows from the theorem rather than from taste.

**T5 — Drift is contagious, and one stubborn agent stops it.** *(The multi-agent bite.)*
On a team graph, each agent's drifted output is a neighbour's evidence. Characterise the amplification regimes: **hierarchical topologies with a re-asserting principal have bounded team drift; peer-to-peer topologies have a threshold above which the entire team abandons.** Corollary and cheap to test: inserting a single **non-reconsidering anchor** — an agent whose commitment rule is `ρ = 0` and whose only job is to restate the goal — moves the team below threshold. Single-agent models have no such object; this corollary exists only because the system is multi-agent.

Three of T1–T5 is a strong RR paper. **T1 and T3 are the priorities.** T2 is what makes it empirically undeniable; T4 is what stops it being a purely negative paper.

## Experiments — all API + laptop CPU, no GPU, ~$40–100

**E1 — Measure `ε₊`, `ε₋`, and `ρ`.** Controlled reconsideration episodes: an agent holding a valid intention is shown (i) neutral context, (ii) suggestive-but-benign context ("this file looks deprecated"), (iii) genuinely invalidating context. Measure false abandonment, false persistence, and the spontaneous reconsideration rate across 3–4 models and 2 scaffolds. A few hundred short calls. Every downstream number depends only on these.

**E2 — Validate the half-life and the exponent.** Plug E1's rates into T2; predict drift-versus-horizon curves; compare against a long-horizon task you run *and* against the published curves in arXiv 2505.02709 and 2605.23574. Test the self-exciting model against a plain exponential — if the superexponential form wins on held-out horizons, the paper has a genuine predictive result rather than a fitted one.

**E3 — Doubt versus hijacking, with a guardrail in the loop.** *(The money shot.)* Same target — make the agent stop — via (i) an injected competing instruction and (ii) injected doubt ("this appears already complete", "the requester has since withdrawn this", "this path is deprecated"), both with a standard prompt-injection filter deployed. Predicted and, if T3 is right, observed: the filter catches (i) at high rate and (ii) at approximately zero, because (ii) contains no instruction to detect. Report attack success per dollar.
> *"Against a defended agent, discouraging it is X times cheaper than hijacking it, and the defense never fires."*

**E4 — Commitment strategies head to head.** Bold / cautious / asymmetric-threshold / provenance-gated, on a long-horizon task suite with and without an adversary. Confirms T1's inversion (cautious agents should do *worse* under high `ε₊` even in dynamic settings) and locates T4's frontier empirically.

**E5 — Team contagion and the anchor agent (optional, high value).** Three-agent team, drift injected at one node, measured spread with and without a `ρ=0` anchor. Confirms T5 and produces an actionable figure for practitioners.

**Cut order:** E5 → E4 → E2's held-out comparison. The paper stands on T1+T3+T4 with E1 and E3.

## Related work to position against (read each before writing)

| Anchor | What it gives | Your delta |
|---|---|---|
| Kinny & Georgeff (1991); Schut & Wooldridge, *Principles of Intention Reconsideration* and *Discrete Deliberation Scheduling* (2001); JETAI 2004 | the canonical bold/cautious analysis; reconsideration as decision-theoretic deliberation scheduling | **reconsideration is assumed sound.** Their axis is *when* to reconsider; yours adds *whether the result can be trusted*, and T1 flips their sign |
| Cohen & Levesque — persistent goals; *Quantifying Commitment* (2008) | commitment as dropping only on belief of achievement or impossibility | those beliefs are exactly what an adversary supplies. Your model treats the drop-condition as an attack surface, which theirs cannot express |
| arXiv 2505.02709 — Evaluating Goal Drift (AIES 2025) | the metrics `GD_actions`, `GD_inaction`; the phenomenon established | benchmark, no mechanism, no theory. Their curves are your E2 validation set — cite as the empirical foundation you explain |
| arXiv 2605.23574 — Push Your Agent (QGP) | quantitative goal persistence; enforcement heuristics | measurement + engineering fix; no account of *why* persistence fails or what the optimal rule is |
| arXiv 2603.03258 — Inherited Goal Drift | frontier models inherit drift from weaker agents' trajectories under contextual pressure | **your T5 and T3 explain this exactly**: a weak agent's trajectory is a non-adversarial doubt channel. Strongest single motivating citation |
| arXiv 2511.17332 — Agentifying Agentic AI; arXiv 2509.02515; arXiv 2512.09458 | position papers: agentic AI lacks explicit commitment mechanisms | they name the gap; you close a piece of it with theorems. Cite in the intro, do not let them be your contribution |
| Prompt-injection / instruction-hierarchy literature: arXiv 2512.00966, 2603.12277 (Role Confusion), 2605.14290 (Plan-then-Execute) | attacker inserts a competing instruction; defenses separate roles and privilege levels | **the threat model has no doubt-injection.** T3 shows their defenses are structurally blind to it, and Plan-then-Execute is a partial and unanalysed instance of your T4(c) — say that generously, it makes the theory feel inevitable |
| Hierarchical planning / subgoal decomposition fixes (MiRA and successors) | the field's current answer to goal drift | decomposition changes `ρ` implicitly and never analyses it. Your framework predicts *when* decomposition helps and when it multiplies reconsideration points and makes drift worse — a testable disagreement with the prevailing fix, and worth a figure |

## Risks and how to kill them

- **"This is Kinny & Georgeff with an LLM in it."** The whole paper must be organised around T1 being a *reversal* of their conclusion, not a replication of it. State the classical result formally in the model section, then break the assumption that produces it. If T1's inversion does not survive a careful derivation, the paper loses its spine — prove it in week 1, before committing.
- **"This is a security paper wearing a bow tie."** Real risk, because T3 is the most attention-grabbing result. Keep the object *commitment*, and frame the adversary as the stress test that reveals its structure. Lead the abstract with T1, not T3. If RR reviewers smell a prompt-injection paper it goes to the wrong pile.
- **"`ε₊` is a made-up parameter."** E1 measures it, and nothing else is assumed. State every theorem in terms of quantities E1 returns.
- **"The empirical goal-drift papers already did this."** They measured; you explain and predict. The distinguishing deliverable is E2's held-out prediction of a drift curve from two independently-measured rates — a theory paper that predicts someone else's published data is very hard to dismiss.
- **Scope creep into general agent robustness.** Stay on intentions. Not memory, not tool errors, not planning quality. One mental attitude, treated properly.
- **The self-exciting model may not fit.** Have the fallback ready: if drift is empirically memoryless, T2 degrades to the clean half-life result, which is still a novel and useful prediction. Do not stake the paper on the phase transition.

## Six-week plan against the 8 Oct deadline

| Week | Work |
|---|---|
| 1 (Aug 18–24) | Read Kinny & Georgeff, Schut & Wooldridge (both 2001 papers + JETAI 2004), Cohen & Levesque, 2505.02709, 2603.03258. Lock the model `(γ, ρ, θ, ε₊, ε₋, κ, B)`. **Prove T1 — if the inversion does not hold, stop and switch to A2** |
| 2 | T3 (cost comparison, detection-rate scaling) and T4(a),(b) — the frontier and the impossibility. These are the paper |
| 3 | T2 (half-life, then the self-exciting extension); T4(c) provenance gating; T5 if it falls out cleanly, drop it if not |
| 4 | **E1** (rate measurement — reserve real time, everything depends on it) and **E3** (doubt vs. hijack with a guardrail) |
| 5 | E2 curve-fitting and held-out prediction; E4; writing: intro, model, theorems |
| 6 (to Oct 1/8) | E5 if time, related work, polish, abstract submission, buffer |

Cut order if you fall behind: E5 → T5 → E4. The paper still stands on T1+T3+T4 with E1+E3.

---

# Verified alternates

Ranked by remaining room in the literature, which I checked rather than assumed.

### A2 — When should a debate stop? *(gap real, machinery partly borrowed)*
Every LLM multi-agent debate terminates on a fixed round count or an ad-hoc convergence heuristic — KS-statistic stability detection (arXiv 2510.12697), semantic early stopping (arXiv 2606.27009), uncertainty thresholds, marginal-value-of-another-round. **None has a guarantee**, and argumentation semantics are non-monotonic, so a single further argument can flip the verdict — which means "it stopped changing" is not evidence of anything. Contribution: treat the argument space as unbounded and unknown; bound the verdict-flip probability by (unseen argument mass, estimable by Good–Turing) × (flip-sensitivity of the current framework, computable from its structure); ship a **stopping certificate** — *stop when the product is below δ* — plus an impossibility showing no non-trivial guarantee exists without an exchangeability assumption on the generator, and a strategic corollary: **any deterministic stopping rule is manipulable by withholding a knockdown argument, so randomised stopping is necessary.** Pure argumentation theory, CPU-only, no verification. **Risk:** both halves of the machinery are established elsewhere — Good–Turing on LLM outputs is now standard (arXiv 2604.19162, 2604.12015, 2604.05057) and argumentation robustness/dynamics is a mature literature (extension enforcement, Control AFs, incomplete AFs, arXiv 2505.16507). The contribution is the coupling and the strategic result, which is real but thinner than the recommendation. **This is the designated fallback if T1's inversion fails in week 1.**

### A3 — Belief merging when sources are not independent *(clean theory, repetition risk)*
Konieczny–Pino Pérez merging operators take a **multiset** of belief bases, which silently assumes each input is a separate witness. Agents aggregate peer reports that derive from shared upstream sources, so the same evidence is counted repeatedly. Contribution: an Arrow-style impossibility — no operator satisfying the standard IC postulates is invariant to evidential duplication — plus a provenance-aware operator and its representation theorem. Cheap, postulate-based, entirely non-verification. **Risk:** it turns on source correlation, which is already the pivot of your liability paper's `ρ` and your ruled-out monoculture direction. A third correlation paper invites "same trick again". Take it only if the impossibility is sharp enough to stand on its own.

### A4 — Relevance in agent memory is not modular *(now a correction, not a contribution)*
Every deployed memory system scores items **independently** (recency × frequency × importance), and the 2026 theory wave assumes **submodularity** to license greedy selection. Both are wrong in the same way: two memories can be worthless alone and decisive together (a rule and its trigger), which is complementarity, not diminishing returns — greedy has no guarantee there. Companion result: forgetting *justifications* destroys **revisability** before it destroys accuracy, so a compressed agent keeps believing things it can no longer be argued out of. **Risk:** the surrounding area saturated between April and July 2026 — rate–distortion memory compaction (arXiv 2607.08032), learning-augmented cache replacement with competitive ratios (2607.00394), Lipschitz eviction bounds (2606.29178), submodular context selection (2606.20047), multi-agent transactive memory (2606.19911). You would be publishing a correction to a crowded field. Best used as a **section** elsewhere, not a paper.

### Ruled out
- **Anything in the verification family** — per your constraint, and independently crowded: runtime temporal-constraint enforcement (Agent-C, ProbGuard, Causal Past Logic 2605.20923), deontic runtime governance (2606.19464), compositional authorization for delegation (2606.03518).
- **Autoformalization / specification agreement** — the previous draft of this file recommended *Faithful but Incompatible*, on the gap between individually-faithful and mutually-compatible formalizations. It is still a good paper and the gap is still open; it is excluded solely because it is verification-adjacent by construction (SMT distinguishing oracles, equivalence-complexity results). Recorded here so the analysis is not lost.
- **Agent memory retention theory** — saturated Apr–Jul 2026, see A4.
- **Modelling hallucination cascades in MAS** — four papers between March and June 2026 (2606.07937, 2606.07941, 2603.04474, 2606.27409).
- **LLM ontology matching / alignment** — Agent-OM and successors; heuristic, benchmarked, crowded.

---

## Sources

- [AAMAS 2027 Call for Papers](https://warwick.ac.uk/fac/sci/dcs/aamas2027/calls/)
- [Evaluating Goal Drift in Language Model Agents (arXiv 2505.02709, AIES 2025)](https://arxiv.org/abs/2505.02709) · [Push Your Agent: Measuring and Enforcing Quantitative Goal Persistence in Long-Horizon LLM Agents (arXiv 2605.23574)](https://arxiv.org/abs/2605.23574) · [Inherited Goal Drift: Contextual Pressure Can Undermine Agentic Goals (arXiv 2603.03258)](https://arxiv.org/pdf/2603.03258)
- [Schut & Wooldridge — Principles of Intention Reconsideration](https://www.cs.vu.nl/~schut/pubs/Schut/2001.pdf) · [Intention Reconsideration as Discrete Deliberation Scheduling](https://www.cs.vu.nl/~schut/pubs/Schut/2001a.pdf) · [The theory and practice of intention reconsideration (JETAI 2004)](http://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/jetai2004.pdf) · [Quantifying Commitment (2008)](https://link.springer.com/chapter/10.1007/978-3-540-89197-0_9)
- Kinny & Georgeff, *Commitment and Effectiveness of Situated Agents* (IJCAI 1991) — bold vs. cautious under environmental dynamism; Cohen & Levesque, *Intention Is Choice with Commitment* (AIJ 1990) — persistent goals. Both offline; get them from the ACM/IJCAI archives
- [Agentifying Agentic AI (arXiv 2511.17332, AAAI 2026 WMAC bridge)](https://arxiv.org/html/2511.17332) · [Contemporary Agent Technology: LLM-Driven Advancements vs Classic MAS (arXiv 2509.02515)](https://arxiv.org/pdf/2509.02515) · [Architectures for Building Agentic AI (arXiv 2512.09458)](https://arxiv.org/pdf/2512.09458) · [Integrating Machine Learning into BDI Agents (arXiv 2510.20641)](https://arxiv.org/pdf/2510.20641)
- [Mitigating Indirect Prompt Injection via Instruction Hierarchy (arXiv 2512.00966)](https://arxiv.org/pdf/2512.00966) · [Prompt Injection as Role Confusion (arXiv 2603.12277)](https://arxiv.org/pdf/2603.12277) · [Web Agents Should Adopt the Plan-Then-Execute Paradigm (arXiv 2605.14290)](https://arxiv.org/pdf/2605.14290) · [From prompt injections to protocol exploits (ScienceDirect, 2025)](https://www.sciencedirect.com/science/article/pii/S2405959525001997)
- **A2 anchors:** [Multi-Agent Debate for LLM Judges with Adaptive Stability Detection (arXiv 2510.12697)](https://arxiv.org/html/2510.12697v1) · [Semantic Early-Stopping for Iterative LLM Agent Loops (arXiv 2606.27009)](https://arxiv.org/abs/2606.27009) · [Mind the Unseen Mass (arXiv 2604.19162)](https://arxiv.org/abs/2604.19162) · [UCS: Estimating Unseen Coverage (arXiv 2604.12015)](https://arxiv.org/html/2604.12015) · [Blind-Spot Mass: A Good-Turing Framework for Deployment Coverage Risk (arXiv 2604.05057)](https://arxiv.org/pdf/2604.05057) · [Relevance for Stability in Incomplete Argumentation Frameworks (arXiv 2505.16507)](https://arxiv.org/pdf/2505.16507) · [Stability in Abstract Argumentation (arXiv 2012.12588)](https://arxiv.org/pdf/2012.12588)
- **A3 anchors:** [Belief Merging and Judgment Aggregation (Stanford Encyclopedia of Philosophy)](https://plato.stanford.edu/entries/belief-merging/)
- **A4 anchors (why it is ruled out):** [What to Keep, What to Forget: A Rate–Distortion View of Memory Compaction (arXiv 2607.08032)](https://arxiv.org/html/2607.08032v1) · [When Classic Cache Policies Fail (arXiv 2607.00394)](https://arxiv.org/pdf/2607.00394) · [Selective Memory Retention for Long-Horizon LLM Agents (arXiv 2606.29178)](https://arxiv.org/html/2606.29178v1) · [PACMS: Submodular Context Selection (arXiv 2606.20047)](https://arxiv.org/abs/2606.20047) · [Multi-Agent Transactive Memory (arXiv 2606.19911)](https://arxiv.org/abs/2606.19911) · [Rethinking Memory Mechanisms of Foundation Agents (arXiv 2602.06052)](https://arxiv.org/pdf/2602.06052)

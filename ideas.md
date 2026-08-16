# AAMAS 2027 — Recommended Topic + Verified Alternates

*Drafted 2026-08-16. Deadlines: abstract **1 Oct 2026**, full paper **8 Oct 2026**, rebuttal closes 24 Nov, notification 21 Dec. Conference: Hanoi, 3–7 May 2027. ~6.5 weeks to the abstract deadline.*

**Constraints targeted:** zero GPU, theory-first with confirmatory experiments, genuinely novel, and a problem someone actually needs solved.

**Deconflicted against your existing pipeline:** clone-proof leaderboards (GTEP), differential legibility / Blackwell feasibility (SOPS), robust procurement for boundedly-rational bidders (GTEP), and the five `aamas-brainstorm` ideas. The recommendation below shares no machinery with any of them, though it is adjacent in spirit to the procurement paper (both are mechanism design where the agents are the economic actors).

---

# Recommendation — *Who Pays When Agents Compose?*
### Liability rules for multi-agent pipelines with **endogenous evidence**

**Track:** COINE primary (norms, institutions, accountability, governance) · GTEP secondary (mechanism design) · third choice: Innovative Applications & Societal Impact.

## One-line pitch

An orchestrator composes sub-agents from different providers; each provider secretly chooses how much safety effort to spend; when harm occurs the only thing anyone can see is an execution trace **that the providers themselves chose whether to produce**. We give the first formal treatment of liability allocation in agent supply chains, prove that fair blame is not efficient deterrence, derive how informative traces must be before any budget-balanced rule can work, and show that logging is self-enforcing not by mandate but by correctly pricing silence.

## Why this problem is worth solving

Three independent constituencies are asking this question right now and none of them has a formal answer:

- **Legal scholarship** — the Berkeley Technology Law Journal (June 2026) argues explicitly that liability frameworks built for single-agent systems are outpaced by multi-agent deployment, and asks whether to use joint-and-several liability, proportional fault, or a rebuttable presumption against the orchestrator's developer. It poses the menu; it cannot evaluate it.
- **Regulators** — Singapore's IMDA published a discussion paper on legal responsibility for AI agents (May 2026); the EU AI Act's value-chain provisions have the same shape.
- **Platform designers** — agent marketplaces (MCP registries, A2A, tool stores) need a liability policy *as a mechanism*, and OpenTelemetry's GenAI semantic conventions are already the de facto evidence substrate.

Meanwhile the MAS community has a *responsibility-attribution* literature (Shapley-based causal responsibility, AAMAS 2023 and arXiv 2605.13077) that **measures** blame ex post and never asks what care levels the blame measure induces ex ante. That is the whole gap: measurement without incentives.

## The novel object: evidence is endogenous

In Holmström's team-moral-hazard model the information structure is exogenous. In tort economics (Shavell) the court's evidence is exogenous. Here it is not: **each provider chooses its logging fidelity, logging is costly, and logs are weakly self-incriminating.** The liability rule determines the value of evidence → which determines logging → which determines the informativeness the rule is allowed to condition on. That fixed point is the paper's technical core and, as far as I can find, is unclaimed in both the economics and MAS literatures.

The second structural novelty is **composition**: who is in the chain is itself a choice, so a rule must induce efficient care *and* efficient participation. Classical tort economics has no composition graph.

## Formal model

- Providers $N=\{1..n\}$ plus orchestrator $O$. Provider $i$ picks care $a_i\in[0,1]$ at convex cost $c_i(a_i)$, unobservable.
- Failure structure: link failure probabilities $q_i(a_i)$ decreasing; harm $H=1$ w.p. $p(a)=1-\prod_i(1-q_i(a_i))$ (series/chain) — generalize to any monotone structure function, and include a **correlated-failure** variant where sub-agents share a base model (a common shock $\rho$; this is where the MAS-specific bite lives).
- Harm magnitude $D$. First best minimizes $\sum_i c_i(a_i)+p(a)D$.
- **Evidence**: provider $i$ picks logging $\ell_i\in\{0,1\}$ at cost $k_i$. On harm, an attributor emits $s\in N\cup\{\bot\}$ with $\Pr[s=j \mid j \text{ pivotal}]=\lambda(\ell)$, $\bot$ otherwise. $\lambda$ is the **attribution informativeness** — one scalar the whole theory turns on, and the thing E3 measures for real.
- **Liability rule** $R:(H,s,\ell)\mapsto(t_1,\dots,t_n,t_O)$, budget-balanced ($\sum t = D$; the victim is made whole and no outside money appears).
- Properties: *care-efficient* (equilibrium at $a^\*$), *evidence-efficient* (equilibrium logging is welfare-optimal), *composition-efficient* (inclusion/entry decisions are efficient).

## Target theorems

**T1 — Fair blame is not efficient deterrence.** For any rule allocating liability proportionally to a responsibility measure satisfying the Shapley axioms (efficiency, symmetry, null-player), equilibrium care is strictly below first best whenever $n\ge2$ and $\lambda<1$, and the per-provider shortfall grows with $n$. *Safety free-riding is a corollary of fairness axioms.* This is the sentence that makes the paper quotable, and it directly indicts the existing MAS responsibility literature's use as a liability rule.

**T2 — Attribution threshold.** There is $\lambda^\*(n,D,c,\rho)$, increasing in $n$ and in $\rho$, such that first-best care is implementable by *some* budget-balanced rule iff $\lambda\ge\lambda^\*$. Corollary: past a chain length $\bar n(\lambda)$, budget balance must break — you need an external residual claimant (insurer, platform escrow) or an ex-ante instrument. This converts a philosophical debate into a **numeric design target for observability standards**.

**T3 — Logging collapse, and the price of silence.** If the rule conditions only on realized evidence and logging is costly, $\ell\equiv0$ is an equilibrium: evidence is weakly self-incriminating, so silence weakly dominates. Formalize non-disclosure via Dye (1985)-style uncertain endowment, so $\bot$ is genuinely ambiguous between "no evidence existed" and "evidence was suppressed" — which is exactly why the Grossman–Milgrom unraveling argument fails here. Then: under an **adverse-inference rule** with presumption weight $\pi$ against non-loggers, full logging is the unique equilibrium iff $\pi\ge\pi^\*(k,D,\lambda)$, and the welfare-optimal $\pi$ trades logging cost against deterrence. *You do not need to mandate logging; you need to price silence correctly.*

**T4 — Judgment-proof composition.** With liability caps $\bar L_i$, ex-post liability both under-deters and **adversely selects**: the chain fills with providers who cannot pay. Channeled liability (orchestrator primarily liable + indemnity contracts + certification bond $B$) restores care and participation iff $\lambda$ exceeds a threshold; below it, ex-ante bonding strictly dominates any ex-post rule. This is the result a regulator can act on.

Three of these four is a strong AAMAS paper. T1 and T3 are the ones to prioritize; T3 is the most defensibly novel.

## Experiments — all laptop CPU, ~$20–50 of API at most

- **E1 — Rule tournament / phase diagram.** Simulate the composition market over $(n,\lambda,D/c,\bar L,\rho)$ for five rules: strict-orchestrator, joint-and-several, Shapley-proportional, negligence with a due-care standard, and negligence + adverse inference. Output the regime map showing where each rule is welfare-optimal. Thousands of runs, pure CPU, very high figures-per-hour.
- **E2 — Learning dynamics.** Replace equilibrium reasoning with no-regret learners choosing $(a_i,\ell_i)$. Does play actually reach the predicted equilibrium, and how large is the basin of the logging-collapse equilibrium? This is the cheapest way to make the paper read as MAS rather than economics, and AAMAS reviewers reward it.
- **E3 — Measure $\lambda$ for real (the paper's money shot).** Build a 3–4 agent tool-calling pipeline, inject faults at *known* providers (poisoned tool result, bad retrieval, mis-specified sub-agent, silent tool timeout), and measure how often an attributor recovers the true culprit from the trace, at three verbosity levels: no logs / OTel GenAI semantic conventions / full I/O. Report $\hat\lambda$ per level, then plug into T2: *"today's standard traces give $\hat\lambda\approx x$, below $\lambda^\*$ for chains of length $\ge k$."* This is your established micro-parameter → theorem → macro-prediction pattern, and it is the thing that stops a reviewer writing "assumed parameters."
- **E4 — Correlated failures.** Repeat E3 with all sub-agents on the same base model vs. different ones; show $\hat\lambda$ degrades, and connect to T2's $\rho$ term. Distinctly a multi-agent finding.

## Related work to position against (check each before writing)

| Anchor | What it gives you | Your delta |
|---|---|---|
| Holmström (1982), *Moral Hazard in Teams* | budget-balance impossibility under joint production | evidence structure is endogenous, not given |
| Shavell; Shavell (1986) judgment-proof problem | care incentives under liability rules, limited assets | no composition graph, no strategic evidence |
| Dye (1985); Grossman (1981), Milgrom (1981) | disclosure with uncertain endowment / unraveling | disclosure is *about one's own fault*, and the receiver is a liability rule |
| arXiv 2605.13077; AAMAS 2023 responsibility attribution; arXiv 2107.11927 | Shapley/causal responsibility measures for MAS | they measure blame; T1 shows the measure is not incentive-efficient |
| Liability design for AVs (arXiv 1911.02405) | game-theoretic liability design precedent | single manufacturer + driver, exogenous evidence, no chain |
| arXiv 2504.03255 (principal-agent view of agentic liability) | the framing, informally | it is a workshop position paper with no theorems |
| BTLJ (2026); IMDA discussion paper (2026) | the menu of legal rules, the urgency | no model, no equilibrium, no evaluation |
| *Creating Characteristically Auditable Agentic AI Systems* (FAIR 2025) | auditability axioms, some game-theoretic log-manipulation analysis | closest overlap — **read this first** and confine your claim to liability-rule design + care/composition efficiency |

## Risks and how to kill them

- **"This is Holmström + Shavell relabeled."** The endogenous-evidence fixed point and T3's adverse-inference calibration have no counterpart in either. Make T3 the headline, not T1. Do not let the paper's abstract lead with the impossibility.
- **"Where is the multiagent system?"** E2 (learning dynamics), E3/E4 (real pipeline traces), and the composition graph. Name the MAS objects in the abstract.
- **"Parameters are arbitrary."** E3 measures the only parameter that matters; everything else is swept, not chosen.
- **Legal overreach.** Frame it as *platform/marketplace policy design*, not doctrine. Do not claim to say what a court should do.

## Six-week plan against the 8 Oct deadline

| Week | Work |
|---|---|
| 1 (Aug 17–23) | Read the eight anchors above; lock the model; prove T1 and the $\lambda^\*$ existence half of T2 |
| 2 | T3 in full (Dye-style non-disclosure, $\pi^\*$ characterization); T4 if it falls out cleanly, drop it if not |
| 3 | E1 + E2 simulator; regime maps |
| 4 | E3/E4 pipeline + fault injection + attribution measurement |
| 5 | Writing: intro, model, theorems; figures final |
| 6 (to Oct 1/8) | Polish, related work, abstract submission, buffer |

Cut order if you fall behind: T4 → E4 → E2. The paper still stands on T1+T2+T3+E1+E3.

---

# Verified alternates

Ranked by how much room is actually left in the literature, which I checked rather than assumed.

### A2 — An economic theory of orchestration topology *(gap real, framing risk)*
Port Garicano-style knowledge hierarchies to LLM agent orchestration: derive the optimal depth/branching of an agent org chart from measurable primitives (per-layer error rate, summarization information loss, latency, cost), then *predict* the best topology on held-out tasks and validate. The entire orchestration literature (surveys, Uno-Orchestra, SearchSwarm) is empirical or RL-learned; nobody has the economics. **Risk:** reads as a scaffolding/eval paper, and it needs real LLM runs — more compute than the recommendation, and GAAI is the most crowded track.

### A3 — Audit realism vs. coverage frontier for evaluation-aware agents *(crowded; you'd be racing labs)*
Inspection games where the auditee infers "I am being tested" from the state distribution; characterize the realism–informativeness tradeoff. Formally attractive, but FAR.AI's auditing-games work (arXiv 2512.07810), Anthropic's audit-realism work (2026), and the position paper arXiv 2508.14927 have taken the framing, and well-resourced labs are iterating fast. Only take this if you have a specific theorem they cannot get from experiments.

### A4 — Non-monetary mechanism design for a shared human overseer *(partially claimed)*
Many agents compete for one reviewer's finite attention; urgency reports are cheap talk; design a money-free allocation (karma/budgeted priority) that is approximately truthful and prove welfare bounds. The single-guard version is taken (arXiv 2606.08919 on oversight capacity, 2510.05192 on escalation channels); the *many-agents-one-human mechanism* version still looks open, but the area is filling monthly.

### Ruled out — already claimed since your last brainstorm
- Monoculture / correlated-recommendation congestion: *Price of Anarchy in Algorithmic Monoculture* (arXiv 2604.00444), *Strategic Hiring under Algorithmic Monoculture* (2502.20063).
- Peer prediction / wisdom-of-crowds breaking under shared-model correlation: *Preference Optimization Drives Monoculture in LLM Prediction Markets* (2606.26583), *Evaluating LLM-Contaminated Crowdsourcing Data* (2506.06991).
- Algorithmic-collusion detection and auditor obfuscation: *Auditing Algorithmic Collusion from Strategy Graphs* (2608.07098), *Regulation of Algorithmic Collusion, Refined* (2501.09740).

---

## Sources

- [AAMAS 2027 Call for Papers](https://warwick.ac.uk/fac/sci/dcs/aamas2027/calls/) · [AAMAS 2027 site](https://warwick.ac.uk/fac/sci/dcs/aamas2027/)
- [BTLJ — Multi-Agent AI is Outpacing the Liability Frameworks Built for Single-Agent Systems](https://btlj.org/2026/06/multi-agent-ai-is-outpacing-the-liability-frameworks-built-for-single-agent-systems/)
- [IMDA — Legal Responsibility for AI Agents (May 2026)](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/agents-legal-responsibility.pdf)
- [Inherent and emergent liability issues in LLM-based agentic systems (arXiv 2504.03255)](https://arxiv.org/html/2504.03255v1)
- [Counterfactual Reasoning for Causal Responsibility Attribution in Probabilistic MAS (arXiv 2605.13077)](https://arxiv.org/abs/2605.13077)
- [On Blame Attribution for Accountable Multi-Agent Sequential Decision Making (arXiv 2107.11927)](https://arxiv.org/pdf/2107.11927)
- [Towards Computationally Efficient Responsibility Attribution (AAMAS 2023)](https://www.ifaamas.org/Proceedings/aamas2023/pdfs/p131.pdf)
- [Liability Design for Autonomous and Human-Driven Vehicles (arXiv 1911.02405)](https://arxiv.org/pdf/1911.02405)
- [Creating Characteristically Auditable Agentic AI Systems (FAIR 2025)](https://dl.acm.org/doi/10.1145/3759355.3759356)
- [Holmström, Moral Hazard in Teams](https://www.semanticscholar.org/paper/Moral-Hazard-in-Teams-Holmstrom/cba2bb5ba762a43495fdf5ec8cf64f1fd9839045)
- [Auditing Games for Sandbagging (arXiv 2512.07810)](https://arxiv.org/abs/2512.07810) · [Anthropic — coding audit realism](https://alignment.anthropic.com/2026/coding-audit-realism/) · [AI Testing Should Account for Sophisticated Strategic Behaviour (arXiv 2508.14927)](https://arxiv.org/pdf/2508.14927)
- [Oversight Has a Capacity (arXiv 2606.08919)](https://arxiv.org/html/2606.08919) · [Escalation channels as environmental controls (arXiv 2510.05192)](https://arxiv.org/html/2510.05192)
- [Price of Anarchy in Algorithmic Monoculture (arXiv 2604.00444)](https://www.emergentmind.com/papers/2604.00444) · [Strategic Hiring under Algorithmic Monoculture (arXiv 2502.20063)](https://arxiv.org/html/2502.20063v2)
- [Preference Optimization Drives Monoculture in LLM Prediction Markets (arXiv 2606.26583)](https://arxiv.org/pdf/2606.26583) · [Evaluating LLM-Contaminated Crowdsourcing Data (arXiv 2506.06991)](https://arxiv.org/pdf/2506.06991)
- [Auditing Algorithmic Collusion from Strategy Graphs (arXiv 2608.07098)](https://arxiv.org/html/2608.07098) · [Regulation of Algorithmic Collusion, Refined (arXiv 2501.09740)](https://arxiv.org/pdf/2501.09740)
- [Uno-Orchestra: Parsimonious Agent Routing via Selective Delegation (arXiv 2605.05007)](https://arxiv.org/html/2605.05007v1) · [LLM-Based Multi-Agent Orchestration survey](https://www.mdpi.com/1999-5903/18/6/326)

# Who Pays When Agents Compose?

**AAMAS 2027 — plain-language explainer**
*Track: COINE (primary), GTEP (secondary). Written 2026-08-16.*

This file has four parts:

1. The problem
2. The theorems (with proofs)
3. The experiments
4. The real-world use

---

# 1. The problem

## 1.1 The picture

One agent alone rarely does the job now. A **main agent** (call it the orchestrator) hires other
agents and tools to help. Those helpers are built by different companies. So a single user task
runs through a chain of parts owned by different people.

Sometimes the chain causes real harm. It books the wrong flight. It deletes a database. It leaks
a customer's data. Someone has to pay for that damage.

**Who pays?**

Right now nobody knows. Lawyers are arguing about it. Regulators are writing discussion papers
about it. Marketplaces that sell agents and tools have to pick some rule and they are guessing.

## 1.2 Why this is hard

Three facts make it hard, and all three are needed for the problem to be interesting.

**Fact 1: effort is hidden.** Each company decides how careful to be — how much testing, how many
guardrails, how much red-teaming. Nobody outside can see that choice. They only see whether harm
happened.

**Fact 2: the proof of who did it is weak.** After harm, all you have is the run log (the "trace").
Often the log does not clearly show which part of the chain went wrong. Was it the bad tool result,
the bad retrieval, or the main agent ignoring a warning? Sometimes you can tell. Often you cannot.

**Fact 3 — this is the new part: the log is written by the people it would accuse.**
Logging costs money. And a good log is the thing that proves *you* were at fault. So the party
with the most reason to keep quiet is the party who has to press "record".

Every existing model misses Fact 3. In economics (Holmström's team model, Shavell's accident law)
the evidence is just handed to you by nature. In the multi-agent literature, people compute how much
*blame* each agent deserves after the fact, and never ask what that blame rule makes agents *do*
beforehand.

## 1.3 The question we answer

> Given a chain of agents built by different companies, what payment rule should the platform use
> when harm happens — so that everyone is careful, everyone keeps good logs, and good companies do
> not quit the market?

And the follow-up question, which is the one a platform can act on:

> How good do the logs have to be before **any** fair rule can work at all?

## 1.4 What we find (in one breath)

- Splitting the bill "fairly" makes everybody careless. Fair is not safe.
- There is one number, `(n−1)(1−λ)`, that controls everything. It is the number of agents minus one,
  times how often the log fails to name the culprit. It shows up in all three main results.
- Getting agents to keep logs is **free**. You do not need a law. You just have to charge more to
  whoever stayed silent.
- Getting agents to be careful is **not** free. Someone has to over-collect money. Fair splitting
  cannot do it.
- If a small company cannot pay for the damage it might cause, no after-the-fact rule works. You
  must take money up front (a deposit) or not let it in.

---

# 2. The theorems

## 2.0 The model, all in one place

Keep this list short. There are only seven symbols in the whole paper.

| Symbol | Meaning |
|---|---|
| `n` | how many parties are in the chain |
| `x_i` | the risk party `i` chooses: the chance that *its* part goes wrong on a run |
| `c(x)` | what it costs a party to hold its risk down to `x`. Lower risk costs more. |
| `D` | the money value of the harm, when harm happens |
| `λ` | how often the log names the true culprit (when the culprit kept a log) |
| `s_i` | the share of the bill party `i` pays when the log names nobody. Shares add to 1. |
| `k` | what it costs a party to keep a log |

Two more show up only where they are needed: `π` (the extra weight put on a party that kept no log)
in Theorem 3, and `L` (the most a party can actually pay) in Theorem 4.

**Assumptions, said plainly.**

- `c` is smooth, falling, and strictly convex. So there is one best care level, and it is interior.
- Each party has its own separate way of failing, and at most one thing goes wrong per run. So the
  chance of harm on a run is `x_1 + x_2 + ... + x_n`. Nothing here is a trick: this makes the parties
  **technically independent**, so any bad behaviour we find is caused by the *payment rule alone*,
  not by the parties getting in each other's way.
- Everyone is risk-neutral.
- The victim is always paid `D` in full. That is not negotiable; it is the constraint.

**What "the right amount of care" means.** Society wants to minimise
`Σ c(x_i) + D · Σ x_i`. Because the parties are independent, this splits into one problem per party:

> **First best:** every party sets `c'(x*) = −D`.

Read that as: *keep spending on safety until one more rupee of safety stops one rupee of expected
harm.* A party does the right thing exactly when it personally feels the full `D`.

**What a rule is.** After harm, the log either names some party `j`, or names nobody (write this "⊥").

- If it names `j`, the rule can charge anything it likes, as long as the charges add to `D`.
  Write `t_i^j` for what `i` pays when `j` is named.
- If it names nobody, the rule *cannot* tell who did it. So it can only use fixed shares `s_i`,
  which add up to 1.

This is the most general rule possible. We never assume a specific one.

**The one quantity to watch.** Define party `i`'s **bite**:

> `d_i` = how much extra money party `i` expects to pay if it lets its own risk `x_i` rise a little.

A party takes correct care exactly when its bite equals `D`.

---

## Theorem 1 — Fair splitting makes everyone careless

> **Statement.** Take any rule that pays the victim in full and no more (`Σ` charges `= D` in every
> case). If `n ≥ 2` and `λ < 1`, then **at most one** party takes correct care. Everyone else is too
> risky. The total shortfall in bite is exactly
>
> `(n−1)(1−λ) · D`.

**Proof.**

Party `i`'s expected payment is

```
E[pay_i] = λ · Σ_j x_j · t_i^j     +     (1−λ) · s_i · D · Σ_j x_j
           (log names someone)            (log names nobody)
```

Differentiate with respect to its own risk `x_i`. Only the `j = i` term survives in the first part:

```
d_i = λ · t_i^i + (1−λ) · s_i · D                                    (*)
```

Correct care needs `d_i = D` for every `i`. Add up (*) over all `i`:

```
Σ_i d_i = λ · Σ_i t_i^i + (1−λ) · D · Σ_i s_i
        = λ · Σ_i t_i^i + (1−λ) · D
```

Now use the budget: for each named party `j`, the charges add to `D`, so in particular the named
party's own charge satisfies `t_j^j ≤ D`. Therefore `Σ_i t_i^i ≤ nD`, and

```
Σ_i d_i  ≤  λ·nD + (1−λ)·D  =  D · [1 + (n−1)λ]
```

But correct care for everybody needs `Σ_i d_i = nD`. So we would need
`1 + (n−1)λ ≥ n`, that is `λ ≥ 1`. Contradiction when `λ < 1` and `n ≥ 2`.

The gap is `nD − D[1 + (n−1)λ] = (n−1)(1−λ)D`.

For the "at most one" part: `t_i^i ≤ D` and `s_i ≤ 1`, so (*) gives `d_i ≤ D`, with equality only if
`t_i^i = D` **and** `s_i = 1`. Since the shares add to 1, at most one party can have `s_i = 1`. ∎

**What it means in words.** The victim's bill is one fixed pie of size `D`. Correct care needs every
one of the `n` parties to feel the *whole* pie at the margin — you need `n` pies of pressure but you
only have one pie of money. The log is what lets you point the one pie at the right person. Whenever
the log fails, which is `1−λ` of the time, you are forced to spread the pie thin, and thin pressure
means careless agents.

**Why this hurts the existing literature.** Multi-agent work on responsibility computes fair blame
shares (Shapley-style). Those shares satisfy `Σ s_i = 1` — that is exactly what "fair" means. So
Theorem 1 applies to them directly: **a fair blame measure, used as a payment rule, cannot produce
correct care.** Fairness and deterrence are different jobs.

---

## Theorem 2 — How good must the logs be?

Theorem 1 says a strictly fair split can never work. So allow the rule to collect a little *more*
than `D`, and put the extra into a safety fund (or an insurer, or the platform). Let `β` be the
average extra money collected per harm, above `D`.

> **Statement.** Correct care by everyone is possible if and only if
>
> `(1−λ) · (n−1) · D  ≤  β`,
>
> that is, if and only if
>
> `λ  ≥  λ* = 1 − β / ((n−1)·D)`.
>
> `λ*` rises as the chain gets longer. With `β = 0` it demands `λ* = 1`, which is Theorem 1 again.

**Proof.**

Repeat the sum in Theorem 1, but now the shares in the "nobody named" case may add to more than 1;
write `Σ_i s_i = S`. Correct care for all needs

```
Σ_i d_i = λ·Σ_i t_i^i + (1−λ)·D·S = nD.
```

The best the first term can be is `λ·nD` (the named party pays the whole `D` itself). Putting that
in and solving gives `(1−λ)·S = n(1−λ)`, so `S = n`.

So in every "nobody named" case each of the `n` parties must pay a full `D`. Total collected is `nD`,
the victim gets `D`, and `(n−1)D` is left over. Those cases happen a fraction `(1−λ)` of the time,
so the average extra collected per harm is `(1−λ)(n−1)D`. This is affordable exactly when it is
`≤ β`. Rearranging gives `λ ≥ λ*`. ∎

**What it means in words.** Every party must fully feel the harm it might cause. When the log cannot
say who did it, the only way to make everyone feel it is to charge everyone. That collects too much
money. Someone must be allowed to hold the extra. If nobody is, the system cannot be safe. The
formula is the design target: it tells a platform, for a chain of length `n`, exactly how sharp its
traces have to be.

---

## Theorem 3 — Logs vanish, and how to bring them back for free

Now let each party decide whether to keep a log, at cost `k`. The log only helps if the *guilty*
party kept one: if the culprit kept no log, nobody can be named.

### Part (a): nobody logs

> **Statement.** Under any rule that only looks at what the log says, keeping a log is a strictly
> dominated choice for every party with `s_i < 1`. So no logs are kept, the effective `λ` falls to
> zero, and by Theorem 1 the bite collapses to the smallest value it can take.

**Proof.**

Compare party `i`'s two options, holding everything else fixed. Keeping a log changes nothing about
harms caused by *other* parties. It only matters in the runs where `i` itself is the culprit, which
happen with chance `x_i`. In those runs:

- with a log: `i` is named with chance `λ` and pays `D`; otherwise pays `s_i·D`;
- without a log: `i` is never named, and pays `s_i·D` every time.

So the extra cost of keeping a log is

```
k  +  x_i · λ · (D − s_i·D)  =  k  +  x_i · λ · D · (1 − s_i)   >   0.
```

It is positive whenever `s_i < 1`. Strictly dominated. ∎

**What it means in words.** You are asking someone to buy the rope you will hang them with. Of course
they refuse. This is the trap that no earlier model can see, because in earlier models the evidence
just appears on its own.

### Part (b): price the silence

Fix it with one small change to the rule. When the log names nobody, do not split evenly. Give a
party that kept no log a heavier weight `π ≥ 1`, and a party that logged a weight of 1. So a lone
non-logger pays a share

```
s' = π / (π + n − 1).
```

Note this rule is still perfectly fair in the budget sense: the shares still add to 1. **It costs
nothing.**

> **Statement.** Everybody logging is an equilibrium if and only if
>
> `π ≥ π* = (n−1)·(1 + k/(Dx))  /  [ (n−1)(1−λ) − k/(Dx) ]`,
>
> and such a `π*` exists (is finite and positive) if and only if
>
> `k  <  D·x·(n−1)·(1−λ)`.

**Proof.**

Take the symmetric case where everyone runs risk `x` and consider one party thinking about dropping
its log while the others keep theirs.

*If it keeps the log*, shares are `1/n` each. Its expected payment is

```
x·[ λ·D + (1−λ)·D/n ]        (harm it caused)
+ (n−1)·x·(1−λ)·D/n          (harm others caused, log named nobody)
+ k
= D·x·[ λ + (1−λ)·(1 + n − 1)/n ] + k
= D·x + k.
```

*If it drops the log*, it can never be named, so it never pays the full `D`. But the log now fails
in more cases: always for its own harms, and a fraction `(1−λ)` of the time for other people's.
Its expected payment is

```
D · s' · [ x + (n−1)·x·(1−λ) ]  =  D·x·s'·[ 1 + (n−1)(1−λ) ].
```

Logging wins when `D·x + k ≤ D·x·s'·[1 + (n−1)(1−λ)]`, that is when

```
s'  ≥  A,      where   A = (1 + k/(Dx)) / (1 + (n−1)(1−λ)).
```

Since `s' = π/(π+n−1)` climbs from `1/n` to 1 as `π` grows, such a `π` exists exactly when `A < 1`,
which rearranges to `k < D·x·(n−1)(1−λ)`. Solving `π/(π+n−1) ≥ A` gives `π ≥ A(n−1)/(1−A)`, and
substituting `A` gives the stated `π*`. ∎

**What it means in words.** Two clean sentences come out of this, and they are the paper's headline.

> **You do not need to force anyone to keep logs. You need to charge the right price for silence.**

> **Evidence you can buy back for free. Care you cannot** — Theorem 2 says care costs real money
> (`β`), Theorem 3 says logs cost nothing but a change in how you split the same bill.

And notice the existence condition. Logging becomes self-enforcing exactly when its cost is below
`D·x·(n−1)(1−λ)` — the very same `(n−1)(1−λ)` from Theorems 1 and 2. Long chains and blurry logs
make the problem worse for care, but they make the presumption *easier* to enforce, because a silent
party in a long chain is exposed to everybody else's accidents too. That tension is a good paper.

---

## Theorem 4 — Small companies break every after-the-fact rule

Let `L` be the most a party can actually pay before it goes bankrupt.

> **Statement (a).** If `L < D`, no rule of any kind gives correct care, no matter how good the logs
> are. Even with a perfect log (`λ = 1`) you need `L ≥ D`.
>
> **Statement (b).** Worse, the market picks the weakest payers. Between two companies with identical
> technology, the one with the smaller `L` has a lower expected cost, so it can quote a lower price
> and win the slot in the chain — while choosing higher risk.

**Proof of (a).** A party can never be charged more than `L`, so in equation (*) of Theorem 1 we have
`t_i^i ≤ L`. Then

```
Σ_i d_i  ≤  λ·n·L + (1−λ)·D.
```

Correct care needs `nD`. So we need `λ·n·L ≥ nD − (1−λ)D`, that is
`L ≥ D·(n − 1 + λ)/(n·λ)`. Put `λ = 1` and this is `L ≥ D`. For `λ < 1` the requirement is
strictly harder. ∎

**Proof of (b).** A party's private expected cost is `c(x) + λ·x·min(D, L) + (its share of the rest)`,
which is increasing in `L`. So the party with the smaller `L` pays less for the same behaviour, and
its own first-order condition `c'(x) = −[λ·L + ...]` sets a *higher* risk. It is cheaper and more
dangerous at the same time. Cheaper wins the bid. ∎

**The fix, and it must be before the fact.** Take a deposit at the door. A party posts a bond `B`
held in escrow, forfeited when the log names it. This turns `L` into `B`, and part (a) says you need
`B ≥ D`. Anyone who will not or cannot post it should not be in the chain.

**What it means in words.** After-the-fact liability quietly assumes the guilty party has money. Tiny
tool vendors do not. So the safety of the whole chain gets set by the poorest link, and the market
actively rewards being poor. This is the one result a regulator can act on tomorrow: *composition
markets need an entry deposit, not just a liability rule.*

---

## 2.5 The four results in one line each

| # | Result | One line |
|---|---|---|
| T1 | fair split ⇒ careless | one pie of money cannot apply `n` pies of pressure |
| T2 | `λ ≥ 1 − β/((n−1)D)` | to be safe, somebody must be allowed to over-collect |
| T3 | `π ≥ π*` | do not mandate logs, just charge for silence — it is free |
| T4 | need `B ≥ D` | if the guilty cannot pay, only a deposit works |

Everything is governed by the same number: `(n−1)(1−λ)`.

---

# 3. Experiments to run

All of this runs on a laptop. The only money spent is a small amount of API credit in E3, and even
that can be a local 8B model.

## E1 — Which rule actually wins? (pure simulation, CPU, half a day)

Simulate the market. Parties pick risk, harm happens, a rule charges them, repeat.

- **Rules compared:** (1) main agent pays everything; (2) everyone jointly on the hook; (3) fair
  Shapley-style shares; (4) negligence — you pay only if you fell below a set care standard;
  (5) negligence plus the silence charge from Theorem 3.
- **Sweep:** `n` from 2 to 8, `λ` from 0 to 1, `D/c` ratios, and the cap `L`.
- **Output:** a coloured map showing which rule gives the highest welfare in which region. This is
  the figure people will screenshot.
- **What confirms the theory:** the boundaries of the coloured regions should sit exactly where
  `λ*` and `π*` say they should.

## E2 — Do learning agents find these equilibria? (CPU, one day)

Theorems assume everyone computes the equilibrium. Real agents learn. Replace the parties with
simple no-regret learners choosing care and logging, and watch.

- **Question 1:** does play settle where the theory predicts?
- **Question 2:** how big is the trap? Start some runs in the "nobody logs" state of Theorem 3(a)
  and see whether the silence charge pulls them out, and how long it takes.
- **Why it matters:** this is what makes it a multi-agent paper and not an economics paper. It is
  also cheap.

## E3 — Measure `λ` for real (the important one; ~$20 of API)

`λ` is the number the whole theory turns on. Do not assume it. Measure it.

- Build a small pipeline: a main agent plus three sub-agents/tools.
- Inject a fault at a **known** party: a poisoned tool result, a bad retrieval, a wrong sub-agent
  spec, a silent tool timeout. You know the ground truth because you planted it.
- Try to recover the culprit **from the trace only**, at three log settings:
  (i) no logs, (ii) standard OpenTelemetry GenAI-style logs, (iii) full inputs and outputs.
- Report `λ̂` for each setting, with error bars over a few hundred runs.
- **Then close the loop:** put `λ̂` into Theorem 2 and state the result as a sentence, for example:
  *"today's standard traces give `λ̂ ≈ 0.6`, which is below `λ*` for any chain longer than 3, so no
  fair rule can make today's agent marketplaces safe."*

That single sentence is what turns this from a maths paper into a paper people cite.

## E4 — Same base model, worse evidence (CPU + the E3 harness, half a day)

Repeat E3 twice: once with all sub-agents running on the same base model, once on different ones.

- **Prediction:** when everyone shares a base model, failures happen together and look alike, so the
  trace names the culprit less often. `λ̂` should fall.
- **Why it matters:** this is a finding that only exists in a multi-agent world, and it says
  something uncomfortable and useful — *building your whole chain on one model does not just
  correlate the failures, it also destroys your ability to prove who caused them.*

**Cut order if time runs short:** E4, then E2. The paper still stands on T1–T3 with E1 and E3.

---

# 4. What it is used for in the real world

## 4.1 Agent marketplaces (the most direct user)

Tool registries and agent stores have to write a payment policy, and they are writing it by
guesswork. This paper hands them three concrete things:

1. **A number to hit.** `λ* = 1 − β/((n−1)D)` tells the marketplace how good its traces must be for
   chains of a given length. It converts "we should have better observability" into a target.
2. **A rule to ship.** The silence charge from Theorem 3 is a one-line change to how a bill is split,
   it costs nothing, and it makes good logging happen by itself. No mandate, no audit team.
3. **An entry policy.** Theorem 4 says a deposit at the door is not optional. A marketplace that lets
   in vendors who cannot cover the damage they might cause is unsafe no matter what rule it writes.

## 4.2 Companies deploying agents

If you are the company whose name is on the product, you are the deep pocket. Theorem 4(b) is a
direct warning: when you pick the cheapest sub-agent vendor, you are probably picking the one that
can least afford to be careful, and the price gap is partly *made of* that carelessness. The model
tells you what to demand in the contract instead: a bond, and logging fidelity high enough to hit
`λ*` for your chain length.

## 4.3 Insurers

Insurance for AI agents is being built right now and the products are priced on gut feeling.
Theorem 2 identifies the insurer's real economic role: it is the party that holds `β`, the extra
money that fair splitting cannot hold. That is not a side detail — it is the thing that makes safe
operation possible at all. And `λ` is the underwriting variable: an insurer should price a chain on
how well its traces attribute fault, and E3 shows how to measure that.

## 4.4 Regulators

The current debate is about picking a legal rule off a menu: everyone jointly liable, or split by
fault, or blame the orchestrator first. This paper says the menu is the wrong argument, because
every item on it splits one fixed pie and Theorem 1 kills all of them equally. The things that
actually matter are:

- how good the evidence is (`λ`),
- whether anyone is allowed to hold the surplus (`β`),
- and whether the parties can pay at all (`L`).

That reframing — *stop arguing about the split, start setting the evidence standard and the
deposit* — is the policy contribution, and it is falsifiable, which is more than the current legal
literature offers.

## 4.5 Why AAMAS should care

Multi-agent systems have spent years computing who is responsible after something goes wrong.
This paper shows that the responsibility measure and the payment rule are different objects, and
that using a fair one as the other guarantees careless agents. That is a result about institutions
for agent societies, which is what the field is for.

# The Validity Horizon

**AAMAS 2027 — plain-language explainer**
*Track: SIM (Modeling and Simulation of Artificial Societies). Written 2026-08-16.*

This file has four parts:

1. The problem
2. The theorems (with proofs)
3. The experiments
4. The real-world use

---

# 1. The problem

## 1.1 The picture

People build computer models of societies. A crowd of fake people, each following a simple
rule, all bumping into each other, run for many steps. This is called an agent-based model.

People build these models for one reason: to ask **"what if?"**

- What if we close the schools?
- What if we change how the feed ranks posts?
- What if we give this group a subsidy?

You cannot try these things on the real world first. That is the whole point. So you try them
on the fake world, look at what comes out, and then act.

## 1.2 Why this is hard

Here is the trap, and it is very simple.

**You check your model against the world as it is. You then use it to ask about a world that
does not exist.**

That is the only thing you can ever do. There is no data from the world where the policy already
happened, because the policy has not happened. So "does my model match reality?" can only be
answered in the old world, and the question you care about is about the new one.

Everybody in the field knows this. Nobody has written down what it costs you.

## 1.3 Two facts that fight each other

**Fact 1: your rule is a little bit wrong.** You wrote down how one person behaves. Real people
are not exactly like that. Call the size of this mistake `ε` (a small number).

**Fact 2: the society multiplies things.** One person changes their mind, they tell two friends,
those friends tell more. A small nudge becomes a big wave. Call this multiplier `L`.

Now put the two facts together.

> **The society does not know the difference between your signal and your mistake.
> It multiplies both by the same `L`.**

That is the entire paper in one sentence. Every step, your small error gets multiplied along with
everything else. Run the model for a long time and the error is no longer small.

And here is the sting: `L > 1` is exactly the case where agent-based models are worth building.
`L > 1` is what a cascade *is*. It is what a tipping point *is*. It is why you did not just use a
simple average. So the thing that makes the model interesting is the same thing that breaks it.

## 1.4 The question we answer

> How many steps can I run my simulated society before the answer it gives me is worthless?

We call that number the **validity horizon**, written `H*`. We give a formula for it. It uses
only things the modeller can measure without ever knowing the truth.

## 1.5 What we find (in one breath)

- Your error grows like `L^H`. After `H*` steps, your answer cannot see the effect you are
  looking for.
- Two models can be **exactly identical** on every piece of data you will ever have, and still say
  the policy helps versus the policy hurts. Opposite answers. This is not a "hard to tell apart"
  problem. No amount of data fixes it, because the data is literally the same.
- Running the model for longer never helps. The signal and the error grow at the same speed. You
  learn nothing extra from step 500 that you did not know at step 50.
- Models where `L < 1` are safe forever — but in those models nothing interesting happens, and a
  simple formula would have given you the same answer.
- One thing still works: **if your policy pushes in only one direction, the direction of the
  answer is always right**, no matter how bad your model is. But real policies have trade-offs,
  and trade-offs are exactly where it breaks.

---

# 2. The theorems

## 2.0 The model, all in one place

Six symbols. That is the whole paper.

| Symbol | Meaning |
|---|---|
| `x` | one number describing the society right now — e.g. what fraction of people are infected, or have adopted, or hold opinion A |
| `ε` | how wrong the model's rule is, in one single step |
| `L` | the multiplier — if two societies differ by `d` today, they differ by at most `L·d` tomorrow |
| `H` | how many steps you run the simulation |
| `δ` | how far the policy pushes the society into territory you have never observed |
| `τ` | the size of the effect you are trying to detect |

Two more appear only inside one corollary: `p` (chance one person passes something on) and
`λ` (how well-connected the network is).

**Set-up, said plainly.**

- The world updates by a rule. Write it `f*`. Your model updates by a rule `f̂`.
- They are close: in any one step, they disagree by at most `ε`.
- Both multiply differences by at most `L` per step. This `L` is a fact about the society, not
  about you. You cannot choose it.
- You read one number off the society at the end. Reading it out does not blow anything up.
- **The one rule you cannot escape:** you have seen the world only under the status quo.

**What "the answer" is.** You want the **policy effect**:

> `Δ` = (what the number is at step `H` if we do the policy) − (what it is if we do not).

Your model gives you `Δ̂`. The world's real answer is `Δ*`. You never see `Δ*`. The question
is how far apart they are.

---

## Lemma — how fast the model drifts away from the world

> **Statement.** Start the model and the world in the same place. After `H` steps they are apart by
> at most
>
> `E(H) = ε · (L^H − 1)/(L − 1)`.

**Proof.**

Let `d_t` be how far apart they are at step `t`. They start together, so `d_0 = 0`.

Go one step. Two things happen, and we just add them up:

```
d_{t+1}  =  distance( f̂(model) , f*(world) )
         ≤  distance( f̂(model) , f*(model) )   +   distance( f*(model) , f*(world) )
         ≤            ε                        +          L · d_t
```

The first piece is the fresh mistake you make this step (at most `ε`, by assumption).
The second piece is the old gap, carried forward and multiplied (at most `L · d_t`).

So `d_{t+1} ≤ ε + L·d_t`. Unroll it from `d_0 = 0`:

```
d_H  ≤  ε · (1 + L + L² + ... + L^(H−1))  =  ε · (L^H − 1)/(L − 1).   ∎
```

**In words.** Every step you make a small new mistake, and every old mistake gets multiplied.
That is a geometric series, and geometric series with `L > 1` explode.

---

## Theorem 1 — the error in your answer, and the validity horizon

> **Statement (a).** The error in your policy answer is at most
>
> `|Δ̂ − Δ*|  ≤  2 · E(H)  =  2ε · (L^H − 1)/(L − 1)`.
>
> **Statement (b).** If `L < 1`, this is at most `2ε/(1 − L)` — **no matter how long you run it.**
> Long runs are safe.
>
> **Statement (c).** If `L > 1`, it grows like `L^H`. The last step at which your answer can still
> see an effect of size `τ` is
>
> `H*  =  log( 1 + τ(L−1)/(2ε) ) / log L`.

**Proof.**

(a) The policy effect is a difference of two runs: one with the policy, one without. Each of those
two runs drifts away from its true version by at most `E(H)`, by the Lemma. Two runs, so at most
`2·E(H)` in total.

(b) Put `L < 1` into `(L^H − 1)/(L − 1)`. As `H` grows, `L^H → 0`, so the whole thing rises to
`1/(1 − L)` and stops. It never gets worse than that.

(c) Set the bound in (a) equal to `τ` and solve for `H`:

```
2ε (L^H − 1)/(L − 1) = τ
     L^H = 1 + τ(L−1)/(2ε)
       H = log( 1 + τ(L−1)/(2ε) ) / log L.    ∎
```

**What it means in words.** `H*` is a real number you can compute for your own model, today,
without knowing anything about the true world. If you ran your simulation for 500 steps and your
`H*` is 23, you have no grounds for the thing you wrote in your abstract.

---

## Theorem 2 — two models, same data, opposite answers

This is the important one. Theorem 1 is only an upper bound. An upper bound on its own proves
nothing about reality — maybe the real error is tiny and the bound is just loose. Theorem 2 shows
the bound is **real**: the bad case actually happens, and it happens with ordinary-looking rules.

> **Statement.** There are two rules `f̂` and `f*` such that:
>
> **(a)** they are *identical* on everything the status quo ever shows you — not similar, identical,
> so no amount of data of any kind can tell them apart;
> **(b)** they never disagree by more than `ε` in one step;
> **(c)** they give **opposite answers** — one says the policy helps, the other says it hurts.
>
> The set of policies for which this happens has width `E(H)`, which grows like `L^H`.

**Proof.**

*The two rules.* Say the society has never in history gone above the level `a`. Below `a`, let the
two rules be exactly the same — anything you like. Above `a`, write `u = x − a` for how far past
the historical line we are, and set

```
f̂(u) = L·u + ε/2          (the model)
f*(u) = L·u − ε/2          (the world)
```

Check the three conditions on the rules. They are the same below `a`, so **(a)** holds: every
observation ever recorded is the same under both. They differ by exactly `ε` anywhere, so **(b)**
holds. And both multiply by `L`, as assumed.

*The policy.* A realistic policy does two things, one good and one bad:

- it **directly** removes a fixed, known, measured amount of harm — call it `m`;
- it **also** pushes the society `δ` past the historical line, into the region nobody has data on.

*Run it forward.* Starting at `u_0 = δ`, unroll both rules for `H` steps:

```
model:  û_H  = L^H·δ + (ε/2)·(L^H − 1)/(L − 1)
world:  u*_H = L^H·δ − (ε/2)·(L^H − 1)/(L − 1)
```

They are apart by exactly `ε·(L^H − 1)/(L − 1) = E(H)` — which is *exactly* the Lemma's bound.
So the Lemma is tight. Nothing was thrown away.

*The flip.* The net effect of the policy is (harm it causes indirectly) − (harm it removes
directly), which is `u_H − m`. Now pick the policy whose direct benefit is `m = L^H·δ`. Then:

```
model says:  û_H − m  = + (ε/2)·(L^H−1)/(L−1)  >  0   →  "the policy makes things WORSE"
world says:  u*_H − m = − (ε/2)·(L^H−1)/(L−1)  <  0   →  "the policy makes things BETTER"
```

Opposite. And this happens for every `m` in a window of width `E(H)` around `L^H·δ`. That window
grows like `L^H`. ∎

**What it means in words.** Two modellers, same data, same tests, both pass every check anyone
knows how to run. One tells the government to do it. The other tells them not to. Both are being
honest. Both are being careful. The data cannot break the tie, because **for the two of them the
data is the same data.**

And it gets worse the longer you run. The set of policy questions you cannot answer grows like
`L^H`.

**Why you cannot fix this by collecting more data.** Look at condition (a) again. It does not say
"you would need a lot of data." It says the two models produce *the same observations*. A bigger
sample of the same thing is still the same thing. This is not a budget problem. It is a
"the information does not exist" problem.

---

## Theorem 3 — running it longer never helps

You might think: fine, my error grows, but so does the effect I am measuring, so maybe it comes out
even. It does. That is the problem.

> **Statement.** The true policy effect at step `H` is at most `L^H·δ`. The error is about
> `ε·L^H/(L−1)`. Their ratio is
>
> `(true effect) / (error)  ≤  δ(L−1) / ε`.
>
> **The `L^H` cancels.** The ratio does not depend on `H` at all.

**Proof.** The policy displaced the society by `δ`. Displacements grow by at most `L` per step, so
after `H` steps the true effect is at most `L^H·δ`. From the Lemma the error is
`ε(L^H − 1)/(L−1)`, which for `L > 1` is close to `ε·L^H/(L−1)`. Divide one by the other and
`L^H` cancels top and bottom, leaving `δ(L−1)/ε`. ∎

**What it means in words.** Three things fall out and each one is worth a sentence in the abstract.

> **1. Simulating for longer buys you nothing.** Signal and error grow at the same speed, because
> they are the same `L`. Step 500 tells you nothing that step 50 did not.

> **2. There is a pass/fail line, and it has three symbols in it.** You can answer the question
> only if `ε < δ(L−1)`. Your model's error must be smaller than how far the policy pushes you,
> times how strongly the society multiplies. Check it before you run anything.

> **3. The safe zone is the useless zone.** If `L < 1` your model is trustworthy forever
> (Theorem 1b) — but `L < 1` means small nudges die out, so there are no cascades, no tipping
> points, no emergence. A simple average would have told you the same thing. **The model is
> reliable exactly when you did not need to build it.**

---

## Theorem 3′ — the better connected the society, the sooner it breaks

This is where being *multi-agent* actually bites. For anything that spreads between people —
disease, rumours, adoption, panic — the multiplier `L` is not a free parameter. It is

```
L = p · λ
```

where `p` is the chance one person passes it to a neighbour, and `λ` measures how well-connected
the contact network is (formally, its largest eigenvalue).

Put that into Theorem 1:

> **Corollary.** `H*  ≈  log(...) / log(p·λ)`.
> **A denser network means a bigger `λ`, which means a shorter validity horizon.**

And now notice something.

`p·λ = 1` is the famous epidemic threshold — the line between "it fizzles out" and "it takes off".
It is also, by Theorem 1, exactly the line between `L < 1` (safe forever) and `L > 1` (error
explodes).

> **The point where the society becomes interesting is the same point where the simulation stops
> being trustworthy. They are not two different lines. They are one line.**

A one-agent model has no network and no `λ`. This result only exists because there is a society.

---

## Theorem 4 — what still works

Everything above is bad news, so here is the good news, and it is worth as much as the rest.

> **Statement.** Suppose (i) the rule is **monotone** — more adopters today means never fewer
> adopters tomorrow; and (ii) the policy pushes in **one direction only** — it never makes things
> worse anywhere.
>
> Then the model gets the **direction** of the answer right. Always. No matter how big `ε` is, how
> big `L` is, or how long you run it.

**Proof.**

The policy starts the society at `x'_0 ≥ x_0`. The rule is increasing, so if `x'_t ≥ x_t` then
`f(x'_t) ≥ f(x_t)`, which is `x'_{t+1} ≥ x_{t+1}`. By induction `x'_H ≥ x_H`.

Nothing in that argument used *which* rule it was. So it is true under `f̂` and true under `f*`,
separately. Both the model and the world say "the policy increases it." The directions agree. ∎

**What it means in words.** This is why experienced modellers say *"trust the direction, never
trust the number."* Theorem 4 says they are right, and says exactly when.

Now compare it with Theorem 2 and you get the punchline of the whole paper. Look at what the
policy did in Theorem 2: it removed harm directly (`m`) **and** caused harm indirectly (`δ`). It
pushed in **two directions at once**. That is precisely condition (ii) failing.

> **A policy that only pushes one way is safe to simulate. A policy with a trade-off is not.
> And every real policy has a trade-off.**

That is the sentence the paper is built to earn.

---

## 2.5 The results in one line each

| # | Result | One line |
|---|---|---|
| Lemma | `E(H) = ε(L^H−1)/(L−1)` | small mistakes get multiplied every step |
| T1 | `H* = log(1 + τ(L−1)/2ε) / log L` | a real number telling you when to stop trusting your own model |
| T2 | opposite answers, same data | this is not a data problem; the information does not exist |
| T3 | ratio `= δ(L−1)/ε` | longer runs never help; safe means useless |
| T3′ | `L = p·λ` | better connected society, shorter horizon; the tipping point *is* the trust boundary |
| T4 | one-way policies keep their sign | directions survive, numbers do not — and trade-offs kill it |

Everything is governed by the same number: **`L`**.

---

# 3. Experiments to run

All of this runs on a laptop. Classic models finish in seconds. Only E4 costs money, and even
that can be a small local model.

## E1 — Check the bound is tight (CPU, one hour)

Build the two rules from Theorem 2's proof directly. Run them. Plot the gap between them against
the number of steps, on a log scale.

- **What confirms the theory:** the gap should lie exactly on the line `ε(L^H−1)/(L−1)`, not below
  it. A straight line on a log plot with slope `log L`.
- **Why it matters:** it proves the bound is not loose. An upper bound nobody attains is worthless.

## E2 — A real sign flip in a real model (CPU, two days) — **the crown jewel**

This is the figure people will screenshot.

- Take an ordinary, published-style model — a contagion or a segregation model on a network.
- Build **two** versions of it. Fit both properly to the same status-quo data. Run every validation
  check the field uses. Both must pass. Both must look equally reasonable to a referee.
- Then propose two interventions and rank them with each model.
- **Show one model ranks them A > B and the other ranks them B > A.**
- The figure: two curves sitting exactly on top of each other before the intervention, then peeling
  apart and **crossing** after it.

The rules must be natural. Nobody is impressed by a contrived counterexample. The whole force of
this experiment is that it looks like a normal Tuesday for a normal modeller.

## E3 — Audit the classics (CPU, three days) — **the money shot**

Take five to seven famous, freely available models: Schelling segregation, Granovetter threshold
cascades, disease spread on a network, Deffuant and Hegselmann–Krause opinion dynamics, Axelrod
culture, Sugarscape wealth. Add one reproduced LLM-agent society.

For each one, measure the two numbers:

- **Measure `L`:** run the model twice, identical in every way except flip one single agent. Watch
  how far apart the two runs' macro numbers get, step by step. Plot on a log scale. The slope is
  `log L`. That is it — a few hundred paired runs, seconds each.
- **Measure `ε`:** compare the model's prediction of one person's next action against held-out real
  data on one person's next action. How often it is wrong is your `ε`.

Then compute `H*` for each, and compare it against the number of steps that model's own literature
runs before drawing conclusions. Target sentence:

> *"Of the k classic artificial societies we audited, j report conclusions past their own validity
> horizon, by a median factor of m."*

## E4 — Measure `ε` for LLM agents (optional, ~$20–50, or free with a local model)

Everyone is now building societies out of language models, at a million agents, run for long
horizons. Nobody has measured their `ε`.

- Take an existing public dataset of real people behaving in a repeated social setting — repeated
  games, opinion updating, public-goods contributions. **No new human subjects needed.**
- Ask the LLM agent to predict the next action. Compare with what the real person did.
  `ε` = how often it is wrong.
- Put that `ε` into Theorem 1 with the `L` of the matching society.
- Emit the sentence: *"the best LLM micro-fidelity we can measure today gives `H* ≈ h` steps for
  this society. Published LLM-society papers report conclusions at 10h."*

**Cut order if time runs short:** E4, then E1. The paper stands on T1–T4 with E2 and E3.

---

# 4. What it is used for in the real world

## 4.1 Anyone running a policy simulation (the most direct user)

Epidemic models, traffic models, city planning models, energy transition models, financial
stability models. These are used by real governments to make real decisions.

This paper hands them three concrete things:

1. **A number to report.** `H*`. It sits next to your result like an error bar. Right now these
   papers report a horizon of 500 steps and no statement at all about whether step 500 means
   anything.
2. **A check to run before you start.** Is `ε < δ(L−1)`? If not, stop. Your model cannot answer
   this question and running it will not change that.
3. **A better question to ask.** Theorem 4 says ask for the direction, not the number. Ask "does
   this help or hurt?" and not "by how much?" — unless you are inside `H*`.

## 4.2 Reviewers and journals

Right now a referee looking at a simulation paper has no principled way to push back. "I don't
believe it" is not a review. This gives them one line to ask for:

> *"What is your model's validity horizon, and is your reported horizon inside it?"*

Both numbers are cheap to compute and neither requires knowing the truth. That makes it an
adoptable standard rather than a complaint.

## 4.3 The LLM-society boom

There are now simulated societies with a million agents, and digital twins of whole economies.
The selling point is scale. This paper says scale is the wrong axis:

- More agents does not reduce `ε`. It is a per-agent-rule error, not a sample-size error.
- More agents usually makes the network denser, which raises `λ`, which raises `L`, which by
  Theorem 3′ makes `H*` **shorter**.

> **Bigger simulated societies are not more trustworthy. They are less trustworthy, and for a
> reason you can compute.**

That is a genuinely uncomfortable finding aimed straight at the fastest-growing part of the field,
and it follows from a three-line corollary.

## 4.4 Modellers deciding what to spend effort on

Look at where the two numbers sit in the formula. `ε` is multiplied. `L` is raised to a power.
So:

- Making your agent rules twice as accurate halves your error. Useful, but linear.
- Shortening your horizon or working in a less connected setting attacks the exponent.

**The advice this produces:** stop polishing the agent rule and start shortening the question.
Most modelling effort in this field goes into micro realism, and the theory says the micro rule is
the *cheap* lever. You cannot model your way out of an exponent.

## 4.5 Why AAMAS should care

The field has spent years saying "validating agent-based models is the central open problem." It
is stated in reviews, in position papers, and in the future-work section of the field's own 2026
robustness paper — which asks, in those words, how micro-level instability propagates to macro
outcomes.

This paper answers that question with a formula, proves the formula is tight, shows the honest
limit is a hard one that data cannot cross, and then says clearly which claims *do* survive.

That is what a science needs from its own methodology: not a warning that the tool is imperfect,
but a boundary line, with a proof, and a way to check which side of it you are standing on.

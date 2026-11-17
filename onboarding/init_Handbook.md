# Handbook

# Smart Grid Project Handbook

November 11, 2026 · @Dawid

## How to use this handbook

This is the working reference for the project: one place to learn the material, plan the work and report on it. The [Executive Summary](https://claude.ai/artifact/TVrUPkgQFGumk8zJdXY3kN) says *why* the project exists; [Direction 1](https://claude.ai/artifact/GGLu3Y8rxXAwbiwLxT5Mpx) is the original detailed plan; this handbook says *how* to do it and what to know first.

It is organized around four things you will come here to do:

| When you want to… | Start with | Then |
| --- | --- | --- |
| **develop yourself** (become fluent enough to lead) | Study path | the four primers, then the papers it points to |
| **study the material** (understand a concept or a paper) | the matching primer | the **Paper notes** tab for the in-depth summaries |
| **write tasks for developers** | Research directions, to pick the work | the **Backlog** tab: ready-to-adapt issues with learning steps, checklists and acceptance criteria |
| **write a checkpoint summary** | Checkpoint summaries: template and cadence | the metrics in Primer 4 and the gates in Research directions |

The two companion tabs: Paper notes (in-depth summaries of the key papers, with a reading order) and Backlog (draft issues for every milestone and spike).

Conventions used throughout:

- **Must know / Go deeper.** Each primer separates what everyone on the team needs from what only the person implementing a component needs. When a topic runs beyond this document, it links out instead of summarizing badly.
- **Issue IDs** such as `M1-03` refer to the Backlog tab: milestone 1, issue 3. Milestones match the phases of the plan.
- **Claims carry sources.** Anything that came from a paper links to it; anything that is a judgment or an estimate says so.

The handbook is meant to change. When a decision is made, a paper read or a milestone passed, update the relevant section rather than writing a parallel note elsewhere.

## The project at a glance

**The question.** When a power system's generation mix shifts from coal toward wind, solar and storage, how much worse does a reinforcement-learning grid operator trained on today's mix perform, and what makes it robust?

**Why Poland makes the question sharp.** Renewables produced about 29–31% of Polish electricity in 2025, depending on the source, with wind and solar together at 25% ([Ember](https://ember-energy.org/countries-and-regions/poland); [Forum Energii](https://www.forum-energii.eu/en/2025_wrapped)). That is already the *upper edge* of the 10–30% range that the 2020 L2RPN competition used to test agents on unseen mixes, where the highest-renewable scenarios were the ones agents failed ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)). Single months go much further: in June 2025 renewables reached about 45%. The ambitious 2040 pathway in Instrat's PyPSA-PL model reaches 84% ([Instrat](https://instrat.pl/en/poland-2040/)). The shift we study is not hypothetical; it is the next fifteen years.

**The gap.** Cross-mix generalization was tested once, at low shares, with leaderboard scores. Since then the field gained a standardized benchmark, RL2Grid, whose authors name robustness to renewable-driven non-stationarity as an open direction ([RL2Grid](https://arxiv.org/html/2503.23101v2)). Nobody has measured the generalization gap against in-distribution references, over a realistic pathway, with a controlled comparison of fixes.

**The deliverables.**

1. A **degradation matrix**: agents trained on each of four mixes (today, and three 2040 scenarios) and evaluated on all four.
2. A controlled comparison of **robustness interventions**, from training across mixes to an uncertainty-gated handover to a rule-based expert.
3. An open, versioned **Polish-calibrated scenario pack** and evaluation harness for RL2Grid.

**The plan** runs in five gated phases from November 2026: foundations (literature check, reproduced baselines, tracking), scenario pack, degradation matrix, robustness, scale-up and release. The decisive gate is after the matrix: a small gap redirects the work toward forecast errors and extreme weeks rather than ending it.

**The scope** is quasi-static: Grid2Op steps through steady-state AC power flows every 5 minutes. Nothing here concerns frequency, inertia or transient stability, and every write-up should say so.

## Primer 1: power grids for ML people

You do not need a power-engineering degree for this project, but you need enough vocabulary to read the papers, interpret an agent's failures and talk to a power engineer without embarrassment. This primer covers that much and no more.

### Must know: the grid as a graph

A transmission grid is a graph. **Substations** are the nodes and **lines** are the edges. Attached to substations are **generators** (inject power), **loads** (consume it) and, in some grids, **storage** units (either). RL2Grid's smallest grid has 14 substations, 20 lines, 6 generators and 11 loads; its largest has 118 substations and 186 lines ([RL2Grid](https://arxiv.org/html/2503.23101v2)).

The subtle part is that a substation is not one electrical node. Inside it are **busbars**: in Grid2Op every substation has two, and each line end, generator or load attached to the substation connects to bus 1 or bus 2. If everything sits on bus 1, the substation behaves as one node. Moving some elements to bus 2 — a **bus split** — turns one node into two and changes the graph's electrical structure without building anything.

> **Why topology is the interesting lever.** Power does not go where you send it. Flows follow physics (Kirchhoff's laws and line impedances): given where power is injected and withdrawn, and how the network is wired, the flow on every line is determined. An operator cannot "route" power down a line; they can only change the wiring or the injections, and the flows redistribute everywhere at once. That non-local effect is what makes grid control hard for both humans and agents.
> 

### Must know: limits, overloads and failure

Every line has a **thermal limit**, the current it can carry before overheating. Grid2Op exposes each line's loading as a ratio, conventionally called *rho*:

```latex
\rho_\ell = \frac{\text{flow on line } \ell}{\text{thermal limit of line } \ell}
```

A line at rho above 1 is overloaded. In RL2Grid, an overload persisting for more than three steps triggers automatic disconnection; the flow then redistributes onto neighbouring lines, which may overload in turn. That chain is a **cascading failure**, and an episode ends when demand can no longer be met or the grid splits into disconnected islands ([RL2Grid](https://arxiv.org/html/2503.23101v2)).

Operators plan for failures before they happen. **N-1 security** means the system must survive the loss of any single component. Grid2Op approximates this with **maintenance** (scheduled, visible outages) and an **opponent** (random, unannounced line disconnections standing in for faults and weather).

### Must know: the operator's levers

| Lever | What it does | Cost | In RL2Grid |
| --- | --- | --- | --- |
| Topology: bus split | reassigns elements within a substation | nearly free, a switch | discrete topology tasks |
| Topology: line switching | disconnects or reconnects a line | nearly free | discrete topology tasks |
| Redispatch | moves a dispatchable generator's output up or down | paid to the producer | continuous tasks |
| Curtailment | caps a wind or solar unit's output | paid compensation, wasted clean energy | continuous tasks |
| Storage | charges or discharges a battery | wear and losses | 118-bus grids with batteries |

Generators also have **ramping limits**: they cannot change output arbitrarily fast. That matters for this project, because high-renewable mixes demand faster swings from the remaining dispatchable fleet.

### Must know: energy-mix vocabulary

These terms define the axes along which our scenarios shift:

- **Installed capacity vs. energy share.** A country can have half its capacity in renewables and still get under a third of its energy from them, because wind and solar produce only when the weather allows. Poland in 2025 is exactly that case: over 50% of capacity, about 31% of generation ([intellinews](https://www.intellinews.com/renewables-exceed-50-of-poland-s-installed-power-capacity-in-2025-426683/)).
- **Capacity factor:** average output divided by maximum possible output. Low and seasonal for solar, higher and weather-driven for wind.
- **Variability and ramps:** how fast output changes. More wind and solar means faster, less predictable swings in flows.
- **Residual (net) load:** demand minus wind and solar. This is what dispatchable plants must cover, and its peaks (winter evenings with little wind) are the hard moments of a high-renewable system.
- **Dunkelflaute:** a stretch of dark, windless weather, the stress test of a weather-driven system.

### Must know: what is out of scope

Grid2Op is **quasi-static**: each 5-minute step solves a steady-state AC power flow. Phenomena on the scale of seconds or below, such as frequency deviations, inertia, inverter control and transient stability, are not modelled. When a teammate says "real grid dynamics", check which meaning they have in mind.

### Go deeper

- The white paper written for L2RPN newcomers, [Reinforcement learning for electricity network operation](https://arxiv.org/abs/2003.07339) (Kelly et al., 2020).
- Section 1.2 of the [van der Sar, Zocca and Bhulai survey](https://arxiv.org/abs/2504.08210v1), a gentle introduction to grids and topology optimization written for ML readers.
- The [Grid2Op documentation](https://grid2op.readthedocs.io/) and its getting-started notebooks, especially the ones on observations and actions.

### Self-check

1. Why can't an operator simply reduce the flow on one overloaded line?
2. What does a bus split change, physically and in the graph?
3. Why does a higher renewable share raise the importance of ramping limits?
4. What is the difference between 50% renewable capacity and 50% renewable energy?

## Primer 2: grid operation as an RL problem

This primer maps the grid onto the reinforcement-learning vocabulary, using RL2Grid's choices as the reference, since our study inherits them unchanged. Everything below is from the [RL2Grid paper](https://arxiv.org/html/2503.23101v2) unless marked otherwise.

### Must know: the MDP

| RL concept | In RL2Grid |
| --- | --- |
| Episode | one month of operation in 5-minute steps, about 8,000 steps; each episode starts at a random point of the time series |
| State | generator outputs, loads, line loadings (rho), line status and cooldowns, overflow counters, the current step; plus the topology vector for topology tasks, or dispatch targets, curtailment and ramp limits for redispatch tasks |
| Action | either one discrete topology action from a fixed list, or a continuous vector with one value per generator |
| Transition | random opponent outage → agent action → cooldowns and maintenance → AC power flow → lines overloaded for over three steps disconnect |
| Termination | demand can no longer be met, or the grid splits into islands |
| Reward | survival + overload term + cost term, weighted |

The **survival rate**, the fraction of the month the grid stays operational, is the headline metric: 1.0 means a full month with no blackout.

### Must know: the action spaces and "difficulty"

The number of possible bus-split configurations explodes with substation size: a substation with 7 elements has 63 configurations, and one substation in the larger grids has over 65,000. RL2Grid therefore offers **difficulty levels**: it simulated a huge number of random topology actions, ranked them by how long they kept the grid alive, and took the top 50, then more for each harder level.

| Grid | Topology actions per difficulty level (0 / 1 / 2 / 3 / 4) | Redispatch dimensions |
| --- | --- | --- |
| bus14 | 50 / 209 / – / – / – | 6 |
| bus36 | 50 / 302 / 1,829 / 11,071 / 66,978 | 22 |
| bus118 | 50 / about 309 / about 1,915 / about 11,850 / about 73,350 | 69 |

The lesson for us: a "topology agent" is really an agent choosing among a pre-selected list. Changing the energy mix could make that list less suitable, which is a hypothesis worth testing in its own right.

### Must know: the reward

```latex
R_t = \alpha\,R_{\text{survive},t} + \beta\,R_{\text{overload},t} + \eta\,R_{\text{cost},t}
```

The survival term pays a constant for each step alive. The overload term penalizes flows above limits and disconnected lines. The cost term penalizes redispatch, curtailment, storage use and losses, scaled by the marginal generation cost. Changing these weights changes behaviour, so the study keeps RL2Grid's values fixed across all mixes; otherwise a reward change would be confounded with the mix change.

### Must know: the heuristics

RL2Grid builds two operator habits into the environment:

- **Idle:** while every line is below 95% of its limit, the agent's action is replaced by "do nothing".
- **Recovery:** when the grid is safe but its topology differs from the original, the environment restores it, one substation per step.

The agent is therefore only consulted in risky situations. This shortens the effective horizon and makes learning far easier: PPO with the idle heuristic survives 99% of a month on bus14, against 74% without it. The same habits appear in essentially every winning L2RPN solution: do nothing unless lines near their limits, and reconnect lines when allowed ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)).

### Must know: the baseline numbers

Survival at difficulty 0 on topology tasks, the reference our study starts from:

| Grid | Idle | MILP | DQN + idle | PPO | PPO + idle | PPO + recovery | SAC + idle |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bus14 | 0.18 | 0.06 | 0.86 | 0.74 | **0.99** | 0.97 | 0.56 |
| bus36-MO-v0 | 0.03 | 0.06 | 0.14 | 0.06 | 0.17 | **0.29** | 0.10 |
| bus118-MOB-v0 | 0.10 | 0.05 | 0.19 | 0.04 | 0.18 | **0.28** | 0.15 |

Two things to notice. On bus14 the best agents are near the ceiling, so any degradation under a new mix will be visible. On the larger grids everything is near the floor, so a degradation study there would be measuring noise. That is why our matrix starts on bus14. Redispatch tasks are harder still: PPO survives only 17% of a month on bus14.

### Must know: simulate before you act

Grid2Op lets an agent run a power flow on its observation with a candidate action *before* committing to it. Every top L2RPN team used this to validate actions ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)), and it is the core of our greedy expert baseline. RL2Grid exposes it inside its Gymnasium interface too.

```python
import grid2op
from lightsim2grid import LightSimBackend

env = grid2op.make("l2rpn_case14_sandbox", backend=LightSimBackend())
obs = env.reset()
print("worst line loading:", obs.rho.max())

do_nothing = env.action_space({})
sim_obs, sim_reward, sim_done, sim_info = obs.simulate(do_nothing)  # look ahead
obs, reward, done, info = env.step(do_nothing)                      # act
```

### Must know: the algorithms, in one line each

- **DQN / Double DQN:** learns the value of each discrete action; Double DQN reduces over-optimistic value estimates. Topology only.
- **PPO:** learns a policy directly, clipping each update so it cannot change too much at once. Works for both action types and is the strongest RL2Grid baseline.
- **SAC:** off-policy actor-critic that also rewards randomness in the policy, to keep exploring.
- **TD3:** deterministic actor-critic for continuous actions, with noise added for exploration.
- **Lagrangian PPO:** PPO plus learned penalty weights that grow while constraints are violated. In RL2Grid it failed to learn effective control even on bus14.

### Practical notes on the code

RL2Grid's [repository](https://github.com/emarche/RL2Grid) is CleanRL-based. You unzip `env/action_spaces.zip`, then run, for example, `python main.py --env-id bus14 --action-type topology --alg PPO`; heuristics are toggled in `env/config.py`. Three things matter for our setup: it ships a conda environment where we use uv, it logs to Weights & Biases where we use MLflow, and its README says a Grid2Op modification broke macOS compatibility. That last point is one more reason the dev container (Linux) is the supported environment.

### Go deeper

- [Spinning Up in Deep RL](https://spinningup.openai.com/) for DQN, PPO and SAC, and the [CleanRL](https://github.com/vwxyzjn/cleanrl) single-file implementations to read alongside.
- Chapter 3 of the [van der Sar survey](https://arxiv.org/abs/2504.08210v1): design choices for action spaces, observations, normalization, reward, curriculum and activation thresholds, with a comparative study.
- Grid2Op's getting-started notebooks on observations, actions and the `simulate` function.

### Self-check

1. Why does the idle heuristic make learning easier, in terms of horizon and exploration?
2. What is a difficulty level, and how were its actions chosen?
3. Why would a degradation study on bus118 at difficulty 0 tell us little?
4. Why must the reward weights stay fixed across mixes?

## Primer 3: generalization and distribution shift in RL

This primer gives the conceptual frame for the research questions. The reference text is the survey by [Kirk, Zhang, Grefenstette and Rocktäschel](https://arxiv.org/abs/2111.09794) (JAIR, 2023), summarized in the Paper notes tab.

### Must know: from supervised learning to RL

In supervised learning, generalization means: train on samples from one distribution, test on samples from another (or the same), and compare errors. RL adds a twist: the agent's own actions decide which states it visits, so the training data depends on the policy, and a small change in the environment can push the agent into states it never saw.

> **Contextual MDP.** A family of environments indexed by a *context* c. Each context selects one MDP; the agent trains on contexts from a training set and is tested on contexts from a test set. **Zero-shot generalization** is performance on test contexts without any further training ([Kirk et al.](https://arxiv.org/abs/2111.09794)).
> 

In our project the context is the **energy mix**: generator capacities, the shape of the load profiles and the variability of wind and solar. Each mix M0–M3 is one context, and each cell of the degradation matrix is a zero-shot test.

### Must know: interpolation vs. extrapolation

Testing on a context *between* the training contexts is interpolation; testing *outside* them is extrapolation. The 2020 L2RPN adaptability track trained on mixes from 10% to 30% renewables and tested mostly inside that range; its one extrapolated mix, 32%, already proved hard ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)). An agent trained on today's Polish mix and tested on an 84% mix is extrapolating far, which is exactly the regime nobody has measured.

### Must know: what actually shifts

"The mix changes" decomposes into several concrete shifts, and telling them apart is half of RQ2:

| Shift | What the agent experiences | Example in our setting |
| --- | --- | --- |
| Observation shift | states outside the training range | flows of a magnitude or direction never seen in training |
| Dynamics shift | the same action has different consequences | a bus split that relieved congestion under coal-heavy flows worsens it under wind-heavy flows |
| Action-set mismatch | the pre-selected action list fits the new conditions worse | RL2Grid's top-50 actions were ranked under the original time series |
| Scaling shift | the network's normalized inputs drift out of range | normalization statistics computed on the training mix |

The last row is the cheapest to test and the easiest to overlook, which is why recalibrated normalization is the first intervention on our list.

### Must know: the generalization gap, and its confound

A future mix may simply be *harder* for every agent: more volatile flows, tighter margins. If an agent trained on M0 survives less on M3, that alone does not show poor generalization. The project's central measurement separates the two effects:

```latex
\text{Gap}(A \rightarrow B) = \text{Perf}_B(\pi_B) - \text{Perf}_B(\pi_A)
```

The policy trained on B, evaluated on B, is the reference. The do-nothing and greedy baselines on B measure how hard B is on its own.

### Must know: the families of fixes

Kirk et al. group methods for zero-shot generalization roughly into three families. Our interventions map onto them:

| Family | Idea | Our intervention |
| --- | --- | --- |
| Make training look more like testing | train on more varied contexts | training on a mixture of mixes; a curriculum over renewable share |
| Build in the right assumptions | architectures and regularization that ignore irrelevant variation | graph neural network encoders; recalibrated normalization |
| Adapt or defer | update on the new context, or hand over when uncertain | short fine-tuning; uncertainty-gated fallback |

Fine-tuning is strictly not zero-shot, but it is what an operator would actually do, so we measure its cost: how many training steps it takes to recover.

### Must know: knowing when you don't know

Two kinds of uncertainty matter. **Aleatoric** uncertainty is noise in the world, such as unpredictable wind; more data does not remove it. **Epistemic** uncertainty is the agent's own ignorance, high in states unlike its training data, and it is the useful signal for detecting distribution shift. A simple, robust estimate is an **ensemble**: train several agents with different seeds, and treat their disagreement as epistemic uncertainty ([Lakshminarayanan et al.](https://arxiv.org/abs/1612.01474)). The power-grid community has framed exactly this as an operator-facing feature: agents that send an *alarm* when their confidence is low, under a limited "attention budget" ([Marot et al., trust](https://arxiv.org/abs/2110.12908)). RQ4 tests whether ensemble disagreement is an early enough alarm under mix shift.

### Go deeper

- [Kirk et al., A Survey of Zero-shot Generalisation in Deep RL](https://arxiv.org/abs/2111.09794): Sections 3 (formalism) and 5 (methods).
- [Domain randomization](https://arxiv.org/abs/1703.06907) (Tobin et al.), the origin of "train on many variations" in robotics.
- The robust-RL review cited by RL2Grid: Moos et al., *Robust Reinforcement Learning: A Review of Foundations and Recent Advances*, 2022.

### Self-check

1. In the contextual-MDP language, what is the context in our project, and what are the training and test sets of a matrix cell?
2. Why is "the M0 agent survives less on M3" not enough to claim poor generalization?
3. Which of the four shifts could a recalibrated normalization fix, and which could it not?
4. Why is ensemble disagreement a better out-of-distribution signal than a single agent's value estimate?

## Primer 4: evaluating RL agents honestly

Our main product is a measurement, so how we measure is not a detail. Deep RL results are notoriously noisy, and the field has learned this the hard way ([Agarwal et al.](https://arxiv.org/abs/2108.13264)).

### Must know: three sources of variation

1. **Training seed.** Two runs of the same algorithm with different seeds can produce very different policies. A result from one seed is an anecdote.
2. **Evaluation scenario.** Some months are harder than others: winter peaks, low wind. Two agents tested on different scenarios cannot be compared.
3. **Environment randomness.** Opponent outages are random within an episode.

The protocol controls each one: at least five seeds per configuration (RL2Grid used ten), a **frozen** set of test scenarios per mix shared by every agent, and fixed environment seeds for evaluation, so that differences between agents are differences between agents.

### Must know: aggregate robustly, report intervals

Agarwal et al. showed that comparing point estimates such as the mean over a handful of runs routinely produces conclusions that do not replicate. Their recommendations, which we adopt:

- **Interquartile mean (IQM):** the mean of the middle 50% of runs. Less sensitive to one lucky or broken seed than the mean, and less noisy than the median.
- **Stratified bootstrap confidence intervals:** resample runs *within* each task or mix, recompute the metric many times, and report the 2.5th–97.5th percentile range.
- **Probability of improvement:** the chance that a randomly chosen run of method X beats one of method Y. It is often easier to interpret than a difference of means.

Their library, [rliable](https://github.com/google-research/rliable), implements all three; use it rather than writing your own.

### Must know: paired comparisons

Because every agent sees the same test scenarios, compare agents *scenario by scenario*: the difference in survival on scenario 1, on scenario 2, and so on. Paired differences cancel out scenario difficulty and need far fewer runs than comparing two independent averages. For our gap, the pairing is natural: on mix B's scenarios, compare the B-trained and A-trained agents scenario by scenario.

### Must know: how many runs is enough

Decide before running the matrix. For a paired comparison, a standard approximation for the number of paired observations needed is:

```latex
n \approx \frac{(z_{1-\alpha/2} + z_{1-\beta})^2 \, \sigma_d^2}{\delta^2}
```

Here δ is the smallest difference worth detecting and σ_d is the standard deviation of the paired differences, which you estimate from a pilot. With the usual 5% significance and 80% power, the numerator constant is about 7.8. If the pilot gives σ_d = 0.10 survival and you care about δ = 0.05, you need about 31 scenario-and-seed pairs per comparison. A difference of 0.10 needs about 8. This calculation decides how many evaluation scenarios each mix needs and is worth doing in the first pilot.

### Must know: the metrics for this study

| Metric | Definition | Answers |
| --- | --- | --- |
| Survival rate | fraction of the month operated without blackout | headline performance |
| Gap | Perf_B(π_B) − Perf_B(π_A) on B's test scenarios | RQ1, RQ2 |
| Normalized gap | gap divided by Perf_B(π_B) | comparing mixes of different difficulty |
| Baseline survival | do-nothing and greedy agents on each mix | how hard each mix is on its own |
| Operational signals | line margin, overload penalty, topology changes (as defined in RL2Grid) | *why* an agent fails |
| Failure type | islanding, unmet demand, or cascade, per lost episode | qualitative diagnosis |
| Handover share | fraction of steps passed to the fallback | RQ4: the cost of the safety net |

### Must know: experimental hygiene

- **Validation is not test.** Tune hyperparameters and thresholds (for example, the ensemble disagreement threshold) on validation scenarios only. Test scenarios are touched once, for the final numbers.
- **Write the analysis plan first.** Before the full matrix runs, record the metrics, the comparisons and the run counts in a decision record. It prevents choosing the analysis that flatters the result.
- **Keep failed runs.** A crashed or diverged run is data about stability; drop it only with a written reason.
- **Report negative results.** "Interventions X and Y did not help" is a finding, and so is "the gap is small".

### Go deeper

- [Agarwal et al., Deep RL at the Edge of the Statistical Precipice](https://arxiv.org/abs/2108.13264), NeurIPS 2021: summarized in the Paper notes tab.
- [Henderson et al., Deep Reinforcement Learning that Matters](https://arxiv.org/abs/1709.06560): the classic on seeds, implementations and reproducibility.
- [Patterson et al., Empirical Design in Reinforcement Learning](https://arxiv.org/abs/2304.01315): a long, practical guide to designing RL experiments.

### Self-check

1. Why does pairing by scenario reduce the number of runs needed?
2. A pilot shows σ_d = 0.2. How many pairs do you need to detect a 0.05 difference, and what does that imply for the design?
3. Why should the ensemble threshold for RQ4 be chosen on validation scenarios?

## Research directions and open problems

The core study is four linked directions (D1–D4). Around it sit extensions (E1–E9) that reuse the same scenario pack and evaluation harness, so each costs far less than the core. Use this section to pick work, then go to the Backlog tab for the matching issues.

[embedded content: research directions · filled = core study, hollow = extensions; positions are judgments]

The positions are judgments, not measurements; revisit them at each checkpoint. Effort assumes the platform from milestone M0 exists.

### D1. The degradation matrix (core)

- **Question:** how large is the generalization gap when agents trained on one mix meet another, as the renewable share rises from today's ~30% to 84%?
- **Why it is open:** the only prior test stopped at 30% and reported leaderboard scores, not gaps against in-distribution references ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)).
- **Approach:** four mixes on bus14, crossed with PPO and Double DQN, with and without the idle heuristic, at least five seeds each; paired evaluation on frozen test scenarios (Primer 4).
- **Needs:** Primers 2–4; milestones M0 and M1. **Issues:** M2-01 to M2-04.
- **Success looks like:** a 4×4 gap matrix with confidence intervals, and a plot of gap against distance between mixes.

### D2. Which axis of the shift matters (core)

- **Question:** is the gap driven by the renewable share, by variability and ramps, by the shape of demand, or by storage?
- **Why it is open:** no study has decomposed a mix shift into its components for grid agents.
- **Approach:** single-axis variants of the scenario pack: hold everything at M0 and change one parameter at a time (Primer 3's “what actually shifts” table).
- **Needs:** D1's pipeline. **Issues:** M1-04 (variants), M2-03.
- **Success looks like:** an attribution of the M0→M3 gap across axes, even a rough one.

### D3. Robustness interventions (core)

- **Question:** which training changes close the gap, and what do they cost on the original mix?
- **Approach:** cheapest first: recalibrated normalization, heuristic scaffolding, training on a mixture of mixes, a curriculum over renewable share, short fine-tuning; graph encoders last (E5).
- **Needs:** D1 results. **Issues:** M3-01 to M3-05.
- **Success looks like:** a table of interventions against gap closed, in-distribution cost and compute cost.

### D4. Knowing when it doesn't know (core)

- **Question:** does disagreement within an ensemble of agents rise *before* failures under mix shift, early enough to hand control to a rule-based expert?
- **Why it matters:** it turns a robustness failure into a usable design, echoing the alarm-and-attention-budget framing of the [trust competition](https://arxiv.org/abs/2110.12908).
- **Approach:** five-member ensembles; a threshold chosen on validation scenarios; report the hybrid's survival together with its handover share.
- **Issues:** M3-06.
- **Success looks like:** a curve of survival against handover share for each mix.

### E1. Forecast error as an axis

Grid2Op agents observe forecasts, and chronix2grid controls their noise. Degrading forecast quality as renewables grow is realistic and costs one parameter. It is also the natural redirect if D1 finds a small gap. **Issue:** S-03.

### E2. Continual learning along the pathway

Instead of jumping from M0 to M3, update one agent mix by mix and measure both its performance on the new mix and its retention on the old ones (catastrophic forgetting). This is how a deployed assistant would actually live. High effort, high value; a natural follow-up paper.

### E3. Re-ranking the action set

RL2Grid's discrete action lists were ranked by survival under the original time series (Primer 2). Re-run that ranking under M3 and compare the lists. If the useful actions differ, part of the gap is the action set, not the policy. Cheap, and a clean diagnostic. **Issue:** S-04.

### E4. The storage axis

The 118-bus grids include batteries. Does storage offset the volatility of high-renewable mixes for an RL operator? Needs the scale-up. **Issue:** M4-01.

### E5. Graph encoders

Replace the flat input network with a graph neural network over buses and lines. De Jong et al. found GNNs generalize better than fully connected networks to unseen network configurations ([de Jong et al.](https://arxiv.org/abs/2501.07186v3)); whether that carries over to unseen *injection profiles* is open. Graph libraries add real engineering cost. **Issue:** M3-07.

### E6. Offline RL on expert logs

Run the greedy expert across many scenarios, log its decisions, and train from the dataset (behaviour cloning, offline RL or a Decision Transformer). It mirrors the imitation-then-RL pipeline of the 2020 runner-up ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)) and asks whether data diversity generalizes better than online training. **Issue:** S-01.

### E7. Evolution strategies

The 2020 winner broke a performance plateau with evolutionary black-box optimization ([Marot et al.](https://ar5iv.labs.arxiv.org/html/2103.03104)). Evolution strategies are trivially parallel across CPU cores, which suits our hardware. Low risk, modest novelty. **Issue:** S-02.

### E8. Tree search with the simulator

AlphaZero-style search uses Grid2Op's simulator as the model. An AlphaZero-based agent won the 2022 L2RPN competition, and RL2Grid lists model-based methods as a promising direction ([RL2Grid](https://arxiv.org/html/2503.23101v2)). Every simulated step is a power flow, so compute is the obstacle.

### E9. A Polish network model

MATPOWER ships historical models of the Polish transmission system. They are old, their data quality is uncertain, and they are large; turning one into a Grid2Op environment is a project of its own. A stretch goal for a reduced regional model, not for year one.

## Study path

A sequenced curriculum: a shared core for everyone in the first six weeks, then a track per role. Each week ends with a small, concrete exercise in the dev container, because reading without running code does not stick. Roughly 6–8 hours a week.

### Shared core (everyone)

| Week | Learn | Do | Done when you can… |
| --- | --- | --- | --- |
| 1 | RL foundations: MDPs, value functions, TD learning. [Spinning Up](https://spinningup.openai.com/), Part 1, or [Sutton & Barto](http://incompleteideas.net/book/the-book-2nd.html), chapters 3–6 | Run a tabular Q-learning agent on a toy environment | explain the Bellman equation without notes |
| 2 | Policy gradients and PPO. Spinning Up's PPO page; the policy-gradient and REINFORCE-with-baseline lectures of the "A Quest to Conquer RL" playlist | Read [CleanRL](https://github.com/vwxyzjn/cleanrl)'s `ppo.py` line by line; train it on CartPole and log the run to MLflow | explain what the clipping in PPO prevents, and what the value function is for |
| 3 | Grid basics and Grid2Op: Primers 1 and 2; Grid2Op's notebooks on observations, actions and `simulate` | Run the do-nothing agent on `l2rpn_case14_sandbox`, plot the worst line loading over an episode, then write a greedy agent that simulates candidate actions | say why the greedy agent beats do-nothing, and what it costs in compute |
| 4 | RL2Grid: the paper's Sections 3–4; Primer 4 | Run a short bus14 PPO + idle training through our wrapper; compare its curve with the paper's | read a training curve and say whether it is still improving |
| 5 | Distribution shift: Primer 3; [Kirk et al.](https://arxiv.org/abs/2111.09794), Sections 3 and 5 | Evaluate one trained agent on two different scenario sets and compute a paired difference | define the generalization gap and its confound |
| 6 | Our literature: the Paper notes tab, in its suggested order | Write a half-page summary of one paper for the team | explain what is new in our project in three sentences |

### Role tracks (from week 5 on, in parallel)

**Scenario engineering** (owns M1)

- Time-series statistics with pandas: capacity factors, ramp distributions, daily and seasonal profiles.
- The ENTSO-E Transparency Platform and the [entsoe-py](https://github.com/EnergieID/entsoe-py) client; registering for an API token.
- [ChroniX2Grid](https://github.com/BDonnot/ChroniX2Grid): its notebooks and configuration files, especially generator characteristics and noise parameters.
- PyPSA basics ([pypsa.org](https://pypsa.org)) enough to read Instrat's scenario outputs.

**Agents and training** (owns the agent side of M0, M2 and M3)

- RL2Grid's `alg/` and `env/` code; how its configs map to the paper's settings.
- Vectorized environments and throughput: how many environment steps per second a CPU core gives, and why that decides the compute budget.
- Ensembles and seeds; later, graph neural networks ([PyTorch Geometric](https://pytorch-geometric.readthedocs.io/) tutorials) for E5.

**Evaluation and statistics** (owns the harness and the analysis plan)

- [rliable](https://github.com/google-research/rliable) and its Colab; the bootstrap; paired comparisons; the power calculation in Primer 4.
- [Patterson et al., Empirical Design in RL](https://arxiv.org/abs/2304.01315), the chapters on comparing algorithms and on hyperparameters.

**Platform and MLOps** (owns M0's infrastructure; the team lead's natural track)

- [MLflow](https://mlflow.org/docs/latest/) tracking: experiments, runs, parameters, metrics, artifacts, and a shared tracking server.
- Versioning data artifacts (the scenario pack): content hashes and an immutable release layout; [DVC](https://dvc.org/doc) if plain artifact storage stops being enough.
- GitHub Actions for CI; a job runner for the matrix (start with a simple queue of independent jobs).
- SLURM basics for PLGrid (Cyfronet) batch jobs, since the matrix is a large set of independent CPU jobs.
- From *Designing Data-Intensive Applications*: the chapters on encoding and evolution, batch processing, and derived data, read against our scenario pack and results store.

### How to study a paper

1. Read the abstract and conclusion, then the figures and tables. Stop and write down what you think the paper claims.
2. Read the method section with one question: what exactly did they measure, and against what?
3. Read the Paper notes entry for it, if there is one, and compare it with your reading.
4. Write three lines: the claim, the evidence, and what it means for our project. Paste them into the paper's entry in the Paper notes tab.

## Engineering architecture and conventions

(edit::Dawid, 16/11): take with a grain of salt, proj structure will emegre based on our work)

The platform has one job: any number in a write-up must lead back to the exact scenario pack, code commit, environment and seed that produced it. Conventions here are defaults; change one by writing a decision record (next section), not by drifting.

[embedded content: platform · data flows down into training and evaluation; every run reports to one tracker]

### Where things live

The repository already has `src/core` as an installable package with `agents`, `envs`, `evaluation`, `training` and `utils`, plus `scripts/`, `tests/` and `sandboxes/` at the root. Responsibilities:

| Location | Holds | Does not hold |
| --- | --- | --- |
| `core/envs` | wrappers around RL2Grid environments; loading a scenario pack into Grid2Op; observation normalization | training logic |
| `core/agents` | the agent interface; do-nothing, greedy and MILP baselines; loaders for trained policies; ensembles; the fallback wrapper | environment construction |
| `core/training` | the training entry point; the config schema; the bridge from RL2Grid's algorithms to MLflow | evaluation |
| `core/evaluation` | frozen scenario sets, the paired evaluation loop, metrics, rliable aggregation | plotting for papers |
| `scripts/` | thin command-line entry points: `train`, `evaluate`, `build-scenarios` | logic of any kind |
| `sandboxes/` | personal notebooks and experiments | anything another module imports |

### RL2Grid as a dependency

Pin RL2Grid as a git dependency at an exact commit in `pyproject.toml`, so the lockfile captures it like any other package. Two adaptations need a decision record each: unzipping `env/action_spaces.zip` (a script run once per environment build), and logging. RL2Grid logs to Weights & Biases; we either disable it and log through our own callback to MLflow, or patch its logger. Disable-and-wrap is less invasive, so it is the default proposal.

### The agent interface

Every agent, from do-nothing to an ensemble with fallback, implements one small contract, so the harness never needs to know what it is evaluating:

```python
from typing import Protocol

class Agent(Protocol):
    name: str

    def act(self, obs) -> "Action":
        """Choose an action for a Grid2Op observation."""

    def uncertainty(self, obs) -> float | None:
        """Optional: epistemic uncertainty for RQ4; None if not supported."""
```

### One config per run

A run is fully described by one committed config file; the tracker stores it with the results. Reward weights live in the config but are fixed for the whole study.

```yaml
study: matrix-bus14
grid: bus14
action_type: topology
difficulty: 0
algorithm: PPO
heuristics: [idle]
scenario_pack: pl-v1.0.0
train_mix: M0
seed: 3
total_steps: 5_000_000
```

### The scenario pack

Scenario packs are immutable: a recalibration is a new version, never an edit. They are release artifacts, not files in git.

```
scenario-packs/
  pl-v1.0.0/
    manifest.json        # mix definitions, source-data versions, generator params, seeds, content hash
    M0/train/  M0/val/  M0/test/     # Grid2Op chronics folders
    M1/...  M2/...  M3/...
```

Every run records `scenario_pack` and its mix; the evaluation harness refuses a pack whose content hash does not match its manifest.

### Tracking and results

- **One MLflow experiment per study** (`matrix-bus14`, `interventions-bus14`), one run per training job.
- **Tags on every run:** git commit, scenario pack, train mix, seed, algorithm, heuristics.
- **Artifacts:** the config, the final and best checkpoints, the evaluation episodes.
- **A tidy results table:** evaluation writes one row per evaluated episode (run, train mix, evaluation mix, scenario, seed, survival, operational metrics) to a Parquet file. Every figure and statistic is computed from this table and nothing else, so an analysis can be rerun from scratch at any time.

### Environments

| Environment | Use |
| --- | --- |
| Dev container (`dev` stage) | everyday development; the supported setup on every host OS |
| Runtime image (`runtime` stage) | batch training and evaluation jobs |
| A separate pinned environment for chronix2grid | scenario generation only; its old PyPSA dependency must not leak into the main lockfile |
| PLGrid (Cyfronet) | the full matrix. HPC centres usually run containers through Apptainer, not Docker; check Cyfronet's documentation before planning around images |

### Continuous integration

On every pull request: `uv lock --check`, linting, unit tests, a smoke training run on bus14 (a few hundred steps) and a smoke evaluation on two scenarios. A pull request that breaks the smoke run does not merge.

### Compute

The simulator is CPU-bound and the networks are small, so the matrix is a queue of independent single-core or few-core jobs, not a GPU workload. Measure environment steps per second per core in the first week; that number turns the matrix size into a compute budget. Jobs must be idempotent and resumable: a job that dies at hour 40 of 48 should restart from its last checkpoint, not from zero.

## Working as a team

The practices here exist so that a team of busy students, some more senior than the person coordinating them, can work in parallel without stepping on each other or losing decisions.

### Roles

| Role | Owns | Decides |
| --- | --- | --- |
| Scientific lead (the thesis author) | the research questions, hypotheses and interpretation | what the study claims |
| Technical and project lead | the platform, the backlog, the process, checkpoint reports | how work is run, tracked and released |
| Scenario engineer | milestone M1 and the scenario pack | how mixes are built and validated |
| Agents engineer | training code, baselines, interventions | how agents are trained |
| Evaluation owner | the harness, the analysis plan, the statistics | how results are measured |
| Power-engineering reviewer (external) | sign-off on scenarios and claims about grids | whether the physics is right |

One person can hold several roles. What matters is that every decision has exactly one owner.

### Writing an issue

(edit::Dawid, 16/11/2026: this is the “golden path” of issues. In my opinion they can be as throwaway as “examine external data sources”  if they need to be - if we don’t yet know the depth or want to point out a to-do pathway)

An issue is a small, self-contained learning-and-doing unit. It should let someone new to the topic learn just enough and finish the job without asking the lead. Every issue in the Backlog tab follows this template:

```markdown
## Context
Why this exists. Link the research direction (D1–D4, E1–E9) and any decision record.

## Learn first
The minimum reading, with links: a primer section, a paper note, a doc page.

## Tasks
- [ ] Concrete, checkable steps.

## Acceptance criteria
Observable conditions: a number reproduced, a file produced, a test passing.

## Pitfalls
What usually goes wrong and how to notice it.

## Out of scope
What this issue deliberately does not do.

Size: S (≤ 1 week) / M (2–3 weeks) / L (split it) · Depends on: … · Labels: …
```

A weak issue says "set up MLflow". A strong one says what will be logged, where the server runs, and that it is done when a CartPole run from the dev container appears with its config and commit tag. If you cannot write the acceptance criteria, the issue is not ready.

**Labels:** `infra`, `data`, `agents`, `evaluation`, `analysis`, `writing`, `spike` (time-boxed exploration), and `good-first-issue` for onboarding.

### Definition of done

An issue is closed when:

- the code is merged through a reviewed pull request, with CI green;
- any run it produced is logged in MLflow with its config, commit and scenario-pack tags;
- results, if any, are in the results table, not only in a notebook;
- the README or this handbook is updated if behaviour or conventions changed;
- a three-line closing comment states what was done, what was found, and what follows.

That closing comment is what makes checkpoint summaries cheap to write.

### Decision records

(edit::Dawid, 16/11/2026: we can keep a dirty log on the wiki and make an outwards-facing one when the need arises. discussion probably held on discord) 

Whenever the team chooses between real alternatives (a logging backend, a distance metric, a seed count), write a short decision record and keep it in `docs/decisions/` in the repository:

```markdown
# ADR-004: Log RL2Grid runs to MLflow by disabling Weights & Biases
Status: accepted, 2026-11-20 · Owner: technical lead

## Context
RL2Grid logs to Weights & Biases; the team uses MLflow.

## Options
1. Disable W&B and log through our own callback.
2. Patch RL2Grid's logger.

## Decision
Option 1: it leaves RL2Grid unmodified, so upstream updates stay easy.

## Consequences
RL2Grid's built-in plots are unavailable; our callback must log the same metrics.
```

A settled question stays settled. Meetings stop relitigating, and newcomers can see why things are the way they are.

## Glossary

| Term | Meaning |
| --- | --- |
| ADR | architecture (or decision) record: a short note recording a choice, its alternatives and its reasons |
| Aleatoric uncertainty | randomness in the world that more data cannot remove, such as wind |
| Bus, busbar | an electrical node inside a substation; Grid2Op substations have two |
| Bus split | reassigning a substation's elements across its two busbars, turning one electrical node into two |
| Cascading failure | overloads causing disconnections that overload further lines |
| Chronics | Grid2Op's name for the time series of loads and generation that drive an episode |
| chronix2grid | RTE's generator of synthetic chronics, used to build our scenario pack |
| Contextual MDP | a family of MDPs indexed by a context; ours is the energy mix |
| Curtailment | capping wind or solar output below what the weather allows |
| Difficulty level | an RL2Grid topology task with a larger pre-selected action list |
| Dunkelflaute | a period of little sun and wind |
| ENTSO-E | the association of European transmission operators; its Transparency Platform publishes load and generation data |
| Ensemble | several independently trained agents; their disagreement estimates epistemic uncertainty |
| Epistemic uncertainty | the agent's own ignorance, high far from its training data |
| Generalization gap | Perf_B(π_B) − Perf_B(π_A): how much a policy trained on A loses on B relative to one trained on B |
| Grid2Op | RTE France's open-source simulator for sequential grid-operation decisions |
| Heuristic (idle, recovery) | rules built into RL2Grid that act for the agent in safe situations |
| In-distribution | evaluated on the same distribution of scenarios it was trained on |
| IQM | interquartile mean: the mean of the middle 50% of runs |
| L2RPN | Learning to Run a Power Network, RTE's competition series since 2019 |
| lightsim2grid | a fast C++ power-flow backend for Grid2Op |
| MILP agent | Grid2Op's optimization-based topology agent using a linearized (DC) power flow |
| Mix (M0–M3) | one of our four energy-mix scenarios: today and three 2040 pathways |
| N-1 security | the requirement that the system survive the loss of any single component |
| Opponent | Grid2Op's random line outages standing in for faults and weather |
| Paired comparison | comparing two agents scenario by scenario on identical test scenarios |
| PyPSA-PL | Instrat's open energy-system model of Poland, source of our 2040 targets |
| Quasi-static | simulated as a sequence of steady states; no fast dynamics |
| Redispatch | changing a dispatchable generator's output to relieve congestion, at a cost |
| Residual load | demand minus wind and solar output |
| Rho (ρ) | a line's flow divided by its thermal limit; above 1 means overloaded |
| RL2Grid | the standardized RL benchmark built on Grid2Op that this project extends |
| Scenario pack | our versioned, immutable set of chronics for all mixes, split into train, validation and test |
| Survival rate | fraction of an episode (a month) the grid stays operational |
| Thermal limit | the maximum current a line can carry without overheating |
| Zero-shot generalization | performance in new contexts without further training |
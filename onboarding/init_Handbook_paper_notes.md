# Paper notes

## How to use these notes

Each in-depth note goes further than the abstract but stays readable in ten minutes: the problem, what was done, the results that matter, what it means for us, the caveats, and what to cite it for. They are a guide to the papers, not a replacement: before quoting a number in a submission, check it in the paper itself.

When a team member reads a paper, they add their three-line summary (claim, evidence, meaning for us) under its note, signed and dated.

### Suggested reading order

| # | Paper | Why read it | Priority | Time |
| --- | --- | --- | --- | --- |
| 1 | RL2Grid (Marchesini et al., 2025) | our benchmark: tasks, heuristics, baselines, open directions | everyone | 2 h |
| 2 | L2RPN retrospective (Marot et al., 2021) | the adaptability track is our closest prior work | everyone | 1.5 h |
| 3 | Statistical precipice (Agarwal et al., 2021) | how we report results | everyone | 1 h |
| 4 | Zero-shot generalisation survey (Kirk et al., 2023) | the vocabulary of our research questions | everyone, Sections 1–3 | 2 h |
| 5 | Energies of the future challenge (Serré et al., 2022) | the high-renewable environment that already exists | scientific lead, scenario engineer | 1 h |
| 6 | Learning to run a power network with trust (Marot et al., 2022) | the operator-facing frame for RQ4 | evaluation owner, agents engineer | 45 min |
| 7 | GNNs for topology control (de Jong et al., 2025) | the closest robustness study, and the case for E5 | agents engineer | 1 h |
| 8 | Topology optimization survey (van der Sar et al., 2025) | design choices across the whole field | as a reference | dip in |
| 9 | chronix2grid and Instrat's PyPSA-PL report | how our scenarios are built | scenario engineer | 1.5 h |

## Our foundations

### RL2Grid: Benchmarking Reinforcement Learning in Power Grid Operations

Marchesini, Donnot, Crozier, Dytham, Merz, Schewe, Westerbeck, Wu, Marot, Donti · 2025 · [arXiv 2503.23101](https://arxiv.org/html/2503.23101v2) · [code](https://github.com/emarche/RL2Grid) · MIT, RTE France, National Grid ESO, 50Hertz, Edinburgh, Georgia Tech

**In one line:** a standardized RL benchmark on top of Grid2Op, built with transmission operators, with tuned baselines showing that standard RL is far from operating realistic grids.

**The problem.** Six years of L2RPN competitions produced strong agents, but each used its own features, action subsets and time series, so nothing was comparable and newcomers had no clear starting point. RL methods also struggle with long horizons, hard constraints and huge discrete action spaces.

**What they built.**

- *Tasks.* Seven base grids from 14 to 118 substations, with maintenance (M), random opponent outages (O) and batteries (B) in various combinations. Each grid has topology tasks at up to five difficulty levels (32 in total) and one continuous redispatch-and-curtailment task (7 in total), plus 64 constrained variants.
- *Episodes.* A month of operation at 5-minute steps, about 8,000 steps, starting at a random point of chronix2grid-generated time series. Earlier L2RPN work mostly used weekly episodes.
- *Difficulty levels.* Topology actions were ranked by how long each kept the grid alive in extensive simulation (72 hours of cluster time); level 0 keeps the top 50, harder levels keep more, up to tens of thousands.
- *Reward.* Survival, plus a penalty for overloads and disconnected lines, plus a cost term for redispatch, curtailment, storage and losses scaled by the marginal generation cost.
- *Heuristics.* Idle (no-op while all lines are under 95% loading) and recovery (restore the original topology one substation per step when safe), embedded in the environment so any RL library can use them.
- *Constraints.* Load shedding and islanding as a hard constraint; thermal overloads as a soft one.

**What they found.**

- Without heuristics, only PPO learns an effective policy, and only on bus14 (0.74 survival).
- Heuristics help every algorithm: PPO + idle reaches 0.99 on bus14; DQN + idle 0.86.
- On bus14, idling beats recovery; on the larger grids, recovery is slightly better, but nothing exceeds 0.29 survival.
- Redispatch is harder than topology: the best agent on bus14 survives 0.17 of the month.
- Lagrangian PPO fails to learn under constraints even on bus14 and violates them more than unconstrained agents.
- Successful agents keep large line margins and actively reconfigure the grid.
- The experiments took over 180,000 CPU hours, each run capped at 48 hours, ten runs per method.

**Open directions they list.** Safe RL; human-in-the-loop; hierarchical and multi-agent control; **robust RL for the non-stationarity introduced by renewables**; model-based RL, including AlphaZero-style search; graph-neural-network representations; hybrids with optimization. For realism: larger grids, **real or more realistic data**, exhaustive N-1, realistic storage modelling and operator-specific practices.

**What it means for us.** RL2Grid is our environment, baselines and hyperparameters, unchanged; our contribution plugs into two of its stated open directions (robustness to renewable-driven non-stationarity, more realistic data). Its numbers tell us where a degradation study is informative: bus14 is near the ceiling, the larger grids near the floor.

**Caveats.** The reported survival rates are averages over the last training episodes, not evaluations on a separate frozen test set; our protocol evaluates separately, so our numbers will not be directly comparable and should be labelled as such. The data are synthetic. The repository supports Linux only and logs to Weights & Biases.

**Cite it for:** the benchmark, the heuristics, baseline numbers, compute scale, and the open problems that motivate us.

### Learning to Run a Power Network Challenge: a Retrospective Analysis

Marot, Donnot, Dulac-Arnold, Kelly, O'Sullivan, Viebahn, Awad, Guyon, Panciatici, Romero · NeurIPS 2020 Competition Track (PMLR, 2021) · [arXiv 2103.03104](https://ar5iv.labs.arxiv.org/html/2103.03104)

**In one line:** the organizers' analysis of the NeurIPS 2020 L2RPN competition, whose adaptability track is the closest prior work to our study.

**The problem.** Would RL-based agents stay robust to unexpected outages, and adapt to a changing energy mix, on a realistic grid derived from the IEEE 118-bus system?

**What they did.** Two tracks. The *robustness* track added an adversary that disconnects heavily loaded lines. The *adaptability* track trained agents on five energy mixes with renewable shares from 10% to 30% and tested them on unseen scenarios from mixes in that range, including one at 32%, slightly beyond it.

**What they found.**

- In the adaptability track, the failed test scenarios all came from the two highest-renewable mixes, and the 32% mix proved difficult: agents struggled at, and just past, the edge of their training range.
- In the robustness track, training against the adversary produced more robust agents.
- Winning solutions converged on the same recipe: reduce the action space to at most about a thousand useful actions, validate candidate actions with the simulator, do nothing unless lines approach their limits, and reconnect lines when allowed.
- The winner used evolutionary black-box optimization to break through a plateau in its RL training; a runner-up pre-trained by imitating a search-based expert before RL fine-tuning.

**What it means for us.** This is the paper reviewers will compare us with. Our differences: (1) range: up to 84% renewables, where 2020 stopped at 30%; (2) method: gaps measured against agents trained in-distribution, separating "harder" from "worse generalization", where 2020 reported scores; (3) interventions: a controlled comparison of robustness methods. Today's Polish mix sits at the top of 2020's range, which makes a neat narrative link.

**Caveats.** Competition results are confounded by each team's custom features, action sets and engineering effort; they show what is possible, not why. Check the exact mixes and grids in the paper before describing them in a submission.

**Cite it for:** prior evidence that mix shift hurts agents; the standard operator heuristics; competition context.

### Reinforcement Learning for Energies of the Future and Carbon Neutrality: a Challenge Design

Serré et al. (RTE France and partners) · 2022 · [arXiv 2207.10330](https://arxiv.org/pdf/2207.10330)

**In one line:** the design of the WCCI 2022 L2RPN challenge, set on a 2050 carbon-neutral French energy mix.

**What they did.** Built an environment from a 2050 scenario of RTE's long-term study, with fossil generation under 3% of the mix, large renewable and nuclear shares, and storage, plus decades' worth of training scenarios. They provided baselines and studied how training data affects agents.

**What they found.** Among other things, that training a baseline on a carefully chosen difficult week worked better than training on all available scenarios, and they flagged curriculum design as open work.

**What it means for us.** A high-renewable Grid2Op environment already exists, so "agents in a decarbonized grid" is not our novelty; *transfer between mixes along a pathway* is. Their training-data finding supports our curriculum and mixture interventions (D3). The winning agent of this competition was AlphaZero-based, relevant to extension E8. One structural difference worth stating: their future is nuclear-heavy France; ours is a coal-to-renewables transition.

**Cite it for:** the existing high-renewable benchmark; evidence that training-scenario choice matters.

## Generalization, robustness and trust

### A Survey of Zero-shot Generalisation in Deep Reinforcement Learning

Kirk, Zhang, Grefenstette, Rocktäschel · Journal of Artificial Intelligence Research 76 (2023), 201–264 · [arXiv 2111.09794](https://arxiv.org/abs/2111.09794)

**In one line:** the standard map of generalization in RL: a common formalism, a taxonomy of benchmarks and methods, and recommendations.

**The problem.** Classical RL trains and tests in the same environment. Real deployment means facing situations unseen in training, and the literature on this used inconsistent terms and settings.

**What they did.**

- *Formalism.* Environments as a **contextual MDP**: a context selects one environment from a family; agents train on one set of contexts and are tested, without further training, on another. They distinguish what varies (observations, dynamics, rewards, initial states) and how test contexts relate to training ones (same distribution, interpolation, extrapolation).
- *Benchmarks.* A catalogue of generalization benchmarks, classified by what varies and how controllable the variation is.
- *Methods.* Roughly: make training more like testing (data augmentation, domain randomization, generating more diverse environments); build in useful assumptions (architectures, regularization, learning invariant representations); and address RL-specific obstacles to generalization in the optimization itself.

**Key recommendations.** They argue that benchmarks built purely from procedural content generation, where the factors of variation are opaque, are not conducive to progress, and they encourage benchmarks with controllable, interpretable variation. They point to underexplored settings such as offline RL and reward-function variation, and to fast online adaptation as a direction for methods.

**What it means for us.** Our design is close to what they recommend: a context (the energy mix) built from interpretable, controllable factors (share, variability, demand shape, storage), varied one at a time in D2. The survey supplies the vocabulary for the paper's framing section and the taxonomy behind our intervention list (Primer 3).

**Cite it for:** definitions (contextual MDP, zero-shot generalization, interpolation and extrapolation); the classification of interventions.

### Graph Neural Networks for Transmission Grid Topology Control

de Jong, Viebahn, Shapovalova · 2025 · [arXiv 2501.07186](https://arxiv.org/abs/2501.07186v3)

**In one line:** graph-neural-network policies for topology control, studied in particular for how they generalize to network configurations unseen in training.

**What it means for us.** This paper is the reason to separate two axes of robustness: unseen networks (theirs) and unseen injection profiles (ours, the energy mix). Their result motivates E5, testing graph encoders under mix shift, but it does not answer it: better generalization over topologies need not mean better generalization over injections. Read their representation choices before implementing E5.

**What they did.** Identified a *busbar information asymmetry* in the popular homogeneous graph representation of the grid and proposed a heterogeneous representation that resolves it. They then trained GNNs with both representations, and a fully connected network as a baseline, on an **imitation learning** task (predicting an expert's topology actions), evaluating classification accuracy and the ability to actually operate the grid, on both in-distribution and **out-of-distribution network configurations**.

**What they found.** In-distribution, heterogeneous GNNs performed best, followed by the fully connected network, with homogeneous GNNs last. Out of distribution, *both* GNN types generalized better than the fully connected network ([abstract](https://arxiv.org/abs/2501.07186v3)). In their framing of related work, a competition had addressed out-of-distribution injection profiles, but out-of-distribution networks had not been studied.

**Caveat.** The models were trained by imitation, not RL; graph representation and training method should not be conflated when carrying the result over to our agents.

**Cite it for:** GNNs and out-of-distribution networks; the distinction between network and injection-profile shift.

### Learning to Run a Power Network with Trust

Marot, Donnot, Chaouache, Kelly, Huang, Hossain, Cremer · Electric Power Systems Research 212 (2022), 108487; presented at PSCC 2022 · [arXiv 2110.12908](https://arxiv.org/abs/2110.12908)

**In one line:** agents should not only act but also warn the human operator ahead of time when they are not confident, within a limited budget of the operator's attention.

**The problem.** Fully autonomous grid agents will not be deployed soon; operators remain in charge. An assistant is useful only if the operator can trust it, which requires knowing when *not* to trust it.

**What they did.** Proposed a formulation in which the agent can raise **alarms** about upcoming problems when its proposed actions are of low confidence, and modelled the operator's available **attention as a budget** that decreases with each alarm, so crying wolf has a cost. They ran an L2RPN competition on this formulation and scored agents both on operating the grid and on raising relevant, timely alarms.

**What it means for us.** It is the operator-facing frame for RQ4. Our uncertainty-gated fallback is a mechanical version of the same idea: the agent's epistemic uncertainty decides when control passes to an expert. Their attention budget suggests a sharper way to report our results: survival as a function of how often the fallback is triggered, not survival alone.

**Cite it for:** the motivation for uncertainty-aware agents in grid operation; alarm scoring under an attention budget.

### Optimizing Power Grid Topologies with Reinforcement Learning: a Survey of Methods and Challenges

van der Sar, Zocca, Bhulai · Foundations and Trends in Electric Energy Systems 9(1), 2025 · [arXiv 2504.08210](https://arxiv.org/abs/2504.08210v1)

**In one line:** a long, structured survey of the L2RPN solutions and the design choices behind them, with its own comparative experiments.

**What it covers.** An introduction to grids and RL for each audience; the history of L2RPN challenges and solutions; design choices (algorithms, action-space reduction, observation spaces, normalization, reward design, imitation learning, replay, exploration, curriculum learning, factorized action spaces, rule-based components); benchmarks, metrics and baselines; and experiments comparing action spaces, observation spaces, reward functions, curriculum training and the **activation threshold** (the loading level at which the agent is allowed to act).

**What it means for us.** Use it as a reference when a design question comes up, for example how others normalized observations. The activation threshold is RL2Grid's idle threshold (95%) under another name; whether its best value shifts with the energy mix is a cheap, relevant side question.

**Cite it for:** the state of the field; design-choice comparisons; background for reviewers new to grid RL.

## Methodology

### Deep Reinforcement Learning at the Edge of the Statistical Precipice

Agarwal, Schwarzer, Castro, Courville, Bellemare · NeurIPS 2021 (Outstanding Paper Award) · [arXiv 2108.13264](https://arxiv.org/abs/2108.13264) · [rliable library](https://github.com/google-research/rliable)

**In one line:** most published deep-RL comparisons ignore the uncertainty from using only a few runs, and many conclusions do not survive proper interval estimates; here is how to report results instead.

**The problem.** As benchmarks became more expensive, papers moved to few runs per task and compared point estimates such as mean or median scores. The mean is dominated by a few outlier tasks; the median barely moves even if half the tasks score zero; neither shows uncertainty.

**What they did.** Re-analysed results from widely used benchmarks (the Arcade Learning Environment, Procgen, the DeepMind Control Suite) with interval estimates, showing that uncertainty is often large enough to reverse or erase claimed improvements. They then proposed a toolkit:

- **Stratified bootstrap confidence intervals** for aggregate metrics: resample runs within each task, recompute the aggregate, repeat, and report the spread.
- **Interquartile mean (IQM)**: the mean of the middle half of all runs; robust to outliers and statistically more efficient than the median.
- **Performance profiles**: the fraction of runs above each score threshold, shown as a curve, which reveals the whole distribution.
- **Probability of improvement** and **optimality gap** as complementary summaries.

**What it means for us.** Our headline claim is a difference between two agents' performance. Without intervals, a gap of 0.05 survival from five seeds means nothing. We adopt IQM with stratified bootstrap intervals (strata: the test mixes), and probability of improvement for intervention comparisons. The library is a dependency, not something to reimplement.

**Caveat.** The paper targets aggregates over many tasks; our matrix has few cells, each with paired scenario-level data, so we combine their tools with paired comparisons and a power calculation (Primer 4).

**Cite it for:** the reporting protocol, in every results section.

### Companions, briefly

- **[Deep Reinforcement Learning that Matters](https://arxiv.org/abs/1709.06560)** (Henderson et al., AAAI 2018). Showed that random seeds, hyperparameters, network sizes, reward scaling and even different implementations of the same algorithm change results enough to flip conclusions. Read it once to develop healthy suspicion of single runs; cite it for why we fix and report seeds and pin implementations.
- **[Empirical Design in Reinforcement Learning](https://arxiv.org/abs/2304.01315)** (Patterson, Neumann, White, White). A long practical guide to designing RL experiments: how to choose what to compare, how to treat hyperparameters fairly between methods, how many runs to use and how to present results. The most useful companion when writing the analysis plan.

## Data and scenarios

### ChroniX2Grid: the scenario generator

RTE France · [PyPI](https://pypi.org/project/chronix2grid/) · [GitHub](https://github.com/BDonnot/ChroniX2Grid)

**What it is.** The tool that generated the synthetic time series ("chronics") behind Grid2Op's grids, and therefore behind RL2Grid. Given a grid and its generators' characteristics, it produces, step by step: load time series with daily, weekly and seasonal patterns plus noise; wind and solar series with spatially and temporally correlated noise, so neighbouring units move together; and a dispatch of the thermal units that balances the system, computed as an economic dispatch with PyPSA. It also has a KPI module that compares generated series with reference statistics.

**Why it matters for us.** It is the only route to new mixes that stay consistent with how RL2Grid's own data were made. Change the installed capacities and the noise parameters, regenerate, and the agent sees a different mix on the same network.

**Caveats.** The last PyPI release is 1.2.0.post1 (July 2023), and its dispatch step pins an old PyPSA version (0.17.0), which is why it gets its own environment. Its weather model is statistical, not real weather, so it reproduces averages and correlations better than rare extremes such as a two-week Dunkelflaute: the extremes axis may need hand-built stress weeks.

### Poland Approaching Carbon Neutrality (PyPSA-PL)

Instrat · policy paper, December 2023 · [report and data](https://instrat.pl/en/poland-2040/)

**What it is.** Scenarios for the Polish power system to 2040 from PyPSA-PL, Instrat's open energy-system model of Poland built on the PyPSA framework, with input and output data published openly.

**Key content for us.** Several pathways that differ in the speed of the transition. The most ambitious one reaches about 84% renewable generation in 2040, with nuclear around 14% and gas covering the rest; slower pathways keep more fossil generation. Each provides annual installed capacities and generation by technology, which become the targets that define our mixes M1–M3.

**How to use it.** Take installed capacities and annual energy shares per technology for each scenario and year; translate them into chronix2grid parameters for the grid's existing units; then check, with the KPI module and our own statistics, that the generated year reproduces the targets. Record the exact report version and data release in the scenario pack's manifest.

**Caveats.** It is a policy scenario, not a forecast; we use it to make the shift *realistic in kind and size*, not to predict 2040. Mapping a national capacity mix onto a 14-bus test grid is an approximation that must be stated in every write-up.

### ENTSO-E Transparency Platform

[transparency.entsoe.eu](https://transparency.entsoe.eu/) · Python client: [entsoe-py](https://github.com/EnergieID/entsoe-py)

**What it is.** The public platform where European transmission operators publish market and system data, including for Poland: actual total load, actual generation per production type, and installed capacity per production type, at hourly or finer resolution. Programmatic access needs a free API token, requested by email after registering.

**Use for us.** Calibrating M0 (today's mix): normalized load profiles, capacity factors and ramp statistics of Polish wind and solar, and the real extremes against which synthetic years are checked.

### Polish statistics to quote correctly

Figures for 2025 differ slightly by source because of definitions (gross vs. net generation, treatment of biomass). Quote a range or name the source:

- Renewables: 29.4% (estimates based on Forum Energii and ARE data) to 31.4% (Ministry of Climate and Environment) of generation ([Notes from Poland](https://notesfrompoland.com/2026/02/19/renewables-pass-50-of-polands-installed-power-capacity-for-first-time/); [Forum Energii](https://www.forum-energii.eu/en/2025_wrapped)).
- Wind and solar together: 25% of generation; coal about 51% ([Ember](https://ember-energy.org/countries-and-regions/poland)).
- Installed capacity: renewables passed 50% of capacity at the end of 2025, with about 24.8 GW of solar and 10.6 GW of wind ([intellinews](https://www.intellinews.com/renewables-exceed-50-of-poland-s-installed-power-capacity-in-2025-426683/)).
- A single month went much further: in June 2025 renewables produced about 44–46% of electricity and, for the first time, more than coal ([Forum Energii](https://www.forum-energii.eu/en/2025_wrapped)).

## Algorithm papers: short pointers

For algorithms, learn from a good explainer first ([Spinning Up](https://spinningup.openai.com/), [CleanRL](https://github.com/vwxyzjn/cleanrl)'s code), then read the original paper for what to cite and for details that matter in practice.

| Paper | Why it is here | Read for |
| --- | --- | --- |
| [Proximal Policy Optimization](https://arxiv.org/abs/1707.06347) (Schulman et al., 2017) | our main agent | the clipped objective; advantage estimation |
| [Double DQN](https://arxiv.org/abs/1509.06461) (van Hasselt et al., 2016) | our second agent | why plain DQN overestimates values |
| [Soft Actor-Critic](https://arxiv.org/abs/1801.01290) (Haarnoja et al., 2018) | RL2Grid baseline | maximum-entropy RL |
| [TD3](https://arxiv.org/abs/1802.09477) (Fujimoto et al., 2018) | redispatch baseline | twin critics, delayed updates |
| [PID Lagrangian methods](https://arxiv.org/abs/2007.03964) (Stooke et al., 2020) | RL2Grid's constrained baseline | why plain Lagrangian methods oscillate |
| [CleanRL](https://arxiv.org/abs/2111.08819) (Huang et al., 2022) | the code base RL2Grid extends | single-file implementations |
| [Deep Ensembles](https://arxiv.org/abs/1612.01474) (Lakshminarayanan et al., 2017) | D4 | ensembles as an uncertainty estimate |
| [Domain Randomization](https://arxiv.org/abs/1703.06907) (Tobin et al., 2017) | D3 | training on many variations |
| [Decision Transformer](https://arxiv.org/abs/2106.01345) (Chen et al., 2021) | E6 | RL as sequence modelling on logged data |
| [Evolution Strategies](https://arxiv.org/abs/1703.03864) (Salimans et al., 2017) | E7 | ES as a scalable alternative to RL |
| [AlphaZero](https://arxiv.org/abs/1712.01815) (Silver et al., 2017) | E8 | search guided by learned value and policy |

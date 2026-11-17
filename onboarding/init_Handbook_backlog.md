# Backlog

## How to use the backlog

Every entry is a draft GitHub issue in the handbook's template (Working as a team): context, what to learn first, tasks, acceptance criteria, pitfalls and scope. Copy an entry into GitHub when the work is about to start, adjust it to what is known by then, and assign one owner. Entries for later milestones are deliberately less detailed, because their exact shape depends on earlier results.

Sizes: **S** up to a week, **M** two to three weeks of part-time work. Anything larger is split.

| Milestone | Phase and dates (tentative) | Ends at | Issues |
| --- | --- | --- | --- |
| M0 | Foundations, Nov–Dec 2026 | Gate 1 | M0-01 to M0-09 |
| M1 | Scenario pack v1, Jan–Feb 2027 | Gate 2 | M1-01 to M1-07 |
| M2 | Degradation matrix, Mar–Apr 2027 | Gate 3 (decisive) | M2-01 to M2-06 |
| M3 | Robustness, May–Aug 2027 | Gate 4 | M3-01 to M3-08 |
| M4 | Scale and share, Sep–Dec 2027 | release and paper | M4-01 to M4-04 |
| Spikes | any time after Gate 1, time-boxed | a short write-up | S-01 to S-04 |

The critical path runs M0-02 → M0-03 → M0-08 → M1-04 → M1-05 → M2-02. Everything else can move in parallel around it.

## M0 Foundations

### M0-01 Finish the dev container and runtime image

`infra` · S · depends on: nothing

- **Context:** the dev container works; four loose ends remain from its build-out.
- **Learn first:** the repository README's quickstart; Docker Compose [profiles](https://docs.docker.com/compose/how-tos/profiles/) and [build arguments](https://docs.docker.com/reference/compose-file/build/#args).
- **Tasks:**
  - [ ] Pass `EXTRAS` to the `runtime` service as a build argument, from the same variable as the dev service.
  - [ ] Move the GPU reservation into `docker-compose.gpu.yml`, so CPU-only runs of `runtime` work.
  - [ ] Add `.env.example`; confirm `.env` is git- and docker-ignored.
  - [ ] Build the runtime image and run one command in it.
  - [ ] Retest without the Buildx workaround on the current Docker Desktop and record the tested versions in the README.
- **Acceptance:** a teammate on another OS builds both images from a fresh clone following only the README.
- **Pitfalls:** recreating vs. rebuilding the container (extras are read at creation).

### M0-02 Integrate RL2Grid into the uv project

`infra` `agents` · M · depends on: M0-01

- **Context:** RL2Grid ships a conda environment and is installed with `pip install .`; we need it inside our locked uv environment ([repository](https://github.com/emarche/RL2Grid)).
- **Learn first:** Primer 2's practical notes; RL2Grid's `conda_env.yml` and `setup.py`; [uv's git dependencies](https://docs.astral.sh/uv/concepts/projects/dependencies/#git).
- **Tasks:**
  - [ ] List RL2Grid's dependencies and versions; compare with ours (especially grid2op, lightsim2grid, gymnasium, torch, numpy).
  - [ ] Add RL2Grid as a git dependency pinned to an exact commit; relock; commit `pyproject.toml` and `uv.lock` together.
  - [ ] Write `scripts/setup_action_spaces.py` to unzip `env/action_spaces.zip` into a known location, idempotently.
  - [ ] Run `main.py --env-id bus14 --action-type topology --alg PPO` for a few minutes with Weights & Biases disabled (`WANDB_MODE=disabled`).
  - [ ] Document any modification RL2Grid needs in a decision record.
- **Acceptance:** a fresh container runs the short training command without errors; the lockfile captures RL2Grid's commit.
- **Pitfalls:** RL2Grid's README notes a Grid2Op modification that broke macOS, so check whether it depends on a patched Grid2Op; version conflicts with our torch extras; the action-space files are large.
- **Out of scope:** MLflow logging (M0-05).

### M0-03 Reproduce the bus14 baselines

`agents` · M · depends on: M0-02

- **Context:** before measuring anything new, show the setup reproduces published numbers. RL2Grid reports bus14, difficulty 0: PPO + idle 0.99, PPO 0.74, DQN + idle 0.86 ([RL2Grid](https://arxiv.org/html/2503.23101v2)).
- **Learn first:** Primer 2; the RL2Grid note in Paper notes, including its caveat on how survival is reported.
- **Tasks:**
  - [ ] Train the three configurations with RL2Grid's hyperparameters, 5 seeds each.
  - [ ] Record environment steps per second per core and wall-clock time per run.
  - [ ] Compare learning curves with the paper's figure.
- **Acceptance:** final survival within the spread of the paper's results for all three; throughput numbers recorded in the tracker.
- **Pitfalls:** comparing our evaluation numbers with their training-episode averages; stopping runs before convergence; seeds not actually varying.

### M0-04 Expert baselines

`agents` · S–M · depends on: M0-02

- **Context:** the gap's confound is difficulty; non-learning baselines on every mix measure it (Primer 3).
- **Learn first:** Grid2Op's `simulate`; the greedy-agent exercise of study week 3.
- **Tasks:**
  - [ ] Do-nothing agent behind the common `Agent` interface.
  - [ ] Greedy agent: when the worst line exceeds the idle threshold, simulate each action of the RL2Grid difficulty-0 list and take the one minimizing the worst loading.
  - [ ] Optionally wrap Grid2Op's MILP agent.
  - [ ] Measure the greedy agent's cost in simulations per step.
- **Acceptance:** both agents evaluated on bus14; greedy clearly beats do-nothing.
- **Pitfalls:** greedy agents are slow; cap the number of candidate actions.

### M0-05 Experiment tracking with MLflow

`infra` · S · depends on: M0-02

- **Context:** every run must be traceable (Engineering architecture). RL2Grid logs to Weights & Biases.
- **Learn first:** [MLflow tracking](https://mlflow.org/docs/latest/); ADR-004's example in Working as a team.
- **Tasks:**
  - [ ] Run a shared MLflow tracking server with artifact storage reachable from the dev container.
  - [ ] Write a callback that logs RL2Grid's metrics, the run config and tags (commit, scenario pack, mix, seed).
  - [ ] Write and accept the decision record.
- **Acceptance:** a bus14 training run appears in MLflow with its config, tags and final checkpoint.
- **Pitfalls:** logging every step floods the server; log every N updates.

### M0-06 Continuous integration

`infra` · S · depends on: M0-02

- **Tasks:**
  - [ ] GitHub Actions workflow: `uv lock --check`, linting, unit tests.
  - [ ] A smoke training run of a few hundred steps and a smoke evaluation on two scenarios.
  - [ ] Cache the uv cache and the action-space files between runs.
- **Acceptance:** a pull request that breaks training fails CI within 15 minutes.

### M0-07 Systematic literature check

`writing` `analysis` · M · depends on: nothing

- **Context:** Gate 1 requires that the novelty claim survive a systematic search, not just the targeted one behind the Executive Summary.
- **Learn first:** the Paper notes tab; the related-work section of the Executive Summary.
- **Tasks:**
  - [ ] Collect every paper citing the 2020 retrospective, the 2022 challenge design and RL2Grid (Semantic Scholar or Google Scholar "cited by").
  - [ ] Add keyword searches: distribution shift, generalization, non-stationarity, renewable share, together with Grid2Op or L2RPN.
  - [ ] Screen titles and abstracts into a table: include, related, exclude, with one line of reason.
  - [ ] Read the included papers fully; add notes for the relevant ones to the Paper notes tab.
  - [ ] Restate the novelty claim in light of what was found.
- **Acceptance:** a screening table with search date and queries; a one-paragraph verdict on the novelty claim, reviewed by the scientific lead.
- **Pitfalls:** stopping at the first page of results; ignoring power-systems venues (IEEE Transactions, Electric Power Systems Research).

### M0-08 Evaluation harness v0

`evaluation` · M · depends on: M0-02, M0-04

- **Context:** the harness is the instrument of the whole study (Primer 4, Engineering architecture).
- **Learn first:** Primer 4; [rliable](https://github.com/google-research/rliable)'s Colab.
- **Tasks:**
  - [ ] Define frozen validation and test sets from the existing bus14 chronics (later: from the scenario pack).
  - [ ] Evaluate any `Agent` on a set with fixed environment seeds; write one row per episode to the Parquet results table.
  - [ ] Paired-difference and IQM-with-bootstrap functions over the table.
  - [ ] Unit tests: two runs of the same agent give identical rows.
- **Acceptance:** do-nothing, greedy and one PPO agent evaluated; a script prints IQM with intervals and a paired comparison.
- **Pitfalls:** hidden randomness making evaluation non-deterministic; test scenarios leaking into tuning.

### M0-09 Pilot and power analysis

`evaluation` `analysis` · S · depends on: M0-03, M0-08

- **Tasks:**
  - [ ] Evaluate two agents on the same scenarios; estimate the standard deviation of paired differences.
  - [ ] Apply the formula in Primer 4 to choose the number of test scenarios and seeds for the matrix.
  - [ ] Write the analysis plan as a decision record: metrics, comparisons, run counts, stopping rules.
- **Acceptance:** the analysis plan is accepted by the scientific lead before M2 starts.

## M1 Scenario pack

### M1-01 Polish data pipeline from ENTSO-E

`data` · S–M · depends on: nothing (can start in M0)

- **Context:** M0, today's mix, is calibrated on measured Polish data (Paper notes: ENTSO-E).
- **Learn first:** Primer 1's energy-mix vocabulary; [entsoe-py](https://github.com/EnergieID/entsoe-py)'s README; request an API token early, as it takes a few days.
- **Tasks:**
  - [ ] Download hourly actual load, generation per production type and installed capacity for Poland, 2023–2025.
  - [ ] Store raw downloads unchanged, with download date; derive a processed dataset separately.
  - [ ] Compute normalized daily and seasonal load profiles, capacity factors and ramp distributions for wind and solar, and residual-load statistics.
  - [ ] Plot each statistic; flag gaps and outliers.
- **Acceptance:** a script regenerates the processed statistics from raw files; a notebook shows the plots; numbers roughly match published annual shares (Paper notes, Polish statistics).
- **Pitfalls:** time zones and daylight-saving changes; missing hours; production-type naming differing between years.

### M1-02 Targets from PyPSA-PL

`data` · S · depends on: nothing

- **Context:** M1–M3 are defined by Instrat's 2040 pathways (Paper notes: PyPSA-PL).
- **Tasks:**
  - [ ] Extract installed capacity and annual generation by technology for each pathway, for 2040 (and 2030 for a possible intermediate mix).
  - [ ] Map technologies onto Grid2Op generator types (thermal, nuclear, wind, solar, hydro) and write the mapping as a decision record.
  - [ ] Produce a targets table: one row per mix, with energy shares and capacity ratios.
- **Acceptance:** the targets table, with the exact report version and data release recorded.
- **Pitfalls:** mixing gross and net figures; how to treat biomass and imports.

### M1-03 chronix2grid environment and the bus14 configuration

`data` `infra` · M · depends on: M0-01

- **Context:** chronix2grid needs its own environment because of its old PyPSA pin (Engineering architecture).
- **Learn first:** [ChroniX2Grid](https://github.com/BDonnot/ChroniX2Grid)'s notebooks and the parameter files for an existing case.
- **Tasks:**
  - [ ] Build a separate pinned environment (or container stage) for chronix2grid.
  - [ ] Locate or reconstruct the configuration that generated bus14's existing chronics.
  - [ ] Regenerate a year with the original configuration and compare its statistics with the shipped chronics.
- **Acceptance:** regenerated chronics match the shipped ones statistically (load profile, renewable capacity factors, dispatch shares) within agreed tolerances.
- **Pitfalls:** if the original configuration cannot be found, record that and define the baseline from the closest available case; do not silently invent one.

### M1-04 Generate M0–M3 and single-axis variants

`data` · M · depends on: M1-01, M1-02, M1-03

- **Context:** the core of the scenario pack; the rules are in the Direction 1 document: fixed generator count, capacities rescaled, "Polish statistics on a standard grid".
- **Tasks:**
  - [ ] For each mix, set capacities of the grid's existing units to reproduce the target shares; set noise parameters from M1-01 statistics.
  - [ ] Generate enough years for training, validation and test splits; split by whole months, never by random steps.
  - [ ] For D2, generate single-axis variants of M0 (renewable share only, variability only, demand shape only).
  - [ ] Write the manifest: parameters, seeds, source-data versions.
- **Acceptance:** all mixes generated reproducibly from the manifest by one command.
- **Pitfalls:** a mix that needs more dispatchable capacity than the grid's units allow; reference dispatch infeasible in some hours. Both must be caught, not hidden.

### M1-05 Validate the scenario pack

`data` `evaluation` · M · depends on: M1-04, M0-04, M0-08

- **Tasks:**
  - [ ] Compare each mix's annual energy shares with its targets; agree a tolerance (for example ±2 percentage points).
  - [ ] Compare capacity factors, ramp distributions and residual-load peaks with M1-01's statistics for M0.
  - [ ] Run do-nothing and greedy agents on every mix: a usable mix is neither trivially safe nor impossible.
  - [ ] Produce a validation report: one page of plots per mix.
- **Acceptance:** every mix within tolerance, or deviations explained; Gate 2's criteria checked.

### M1-06 Scenario pack format and release

`infra` · S · depends on: M1-04

- **Tasks:**
  - [ ] Implement the layout from Engineering architecture, with a content hash in the manifest.
  - [ ] A loader in `core/envs` that points Grid2Op at a pack and mix and checks the hash.
  - [ ] Publish version `pl-v1.0.0` to the agreed storage; document how to fetch it.
- **Acceptance:** the harness evaluates an agent on any mix by name and refuses a modified pack.

### M1-07 Power-engineering review

`writing` · S · depends on: M1-05

- **Tasks:**
  - [ ] Prepare a review packet: method, targets, validation report, limitations.
  - [ ] Hold the review with a power engineer; record feedback and resulting changes in a decision record.
- **Acceptance:** written sign-off or an agreed list of changes.

## M2 Degradation matrix

### M2-01 Matrix runner

`infra` · M · depends on: M0-05, M0-08, M1-06

- **Context:** the matrix is a set of independent jobs; running them by hand guarantees mistakes (Engineering architecture, Compute).
- **Learn first:** SLURM job arrays in PLGrid's documentation; the chapter on batch processing in *Designing Data-Intensive Applications*.
- **Tasks:**
  - [ ] From one study config, expand the job list (mixes × algorithms × heuristics × seeds), each with a deterministic ID.
  - [ ] Submit locally or as a SLURM array; skip jobs whose results already exist.
  - [ ] Resume from the last checkpoint after a crash or time limit.
  - [ ] After training, run the evaluation on all mixes' test sets automatically.
- **Acceptance:** killing and restarting a small study (2 mixes × 1 algorithm × 2 seeds) completes without duplicate or lost results.
- **Pitfalls:** non-idempotent jobs writing partial results; job IDs that change when the config is reordered.

### M2-02 Run the bus14 matrix

`agents` · M (mostly waiting) · depends on: M2-01, M0-09

- **Context:** D1's main experiment: 4 training mixes × PPO and Double DQN × with and without the idle heuristic × the seed count from M0-09; about 80 runs at five seeds.
- **Tasks:**
  - [ ] Launch in two waves: one seed of everything first to catch configuration errors, then the rest.
  - [ ] Monitor learning curves weekly; flag diverged runs, but do not drop them without a written reason.
  - [ ] Record total compute used.
- **Acceptance:** every planned run trained and evaluated on all four mixes; results table complete.

### M2-03 Gap analysis and distance between mixes

`analysis` · M · depends on: M2-02

- **Context:** RQ1 and RQ2: how large is the gap, and how does it grow with distance between mixes?
- **Learn first:** Primer 3 (the gap and its confound); Primer 4.
- **Tasks:**
  - [ ] Compute the gap and normalized gap for every train–evaluation pair, with bootstrap intervals, following the analysis plan.
  - [ ] Choose and justify a distance between mixes in a decision record: candidates include the difference in renewable share and a distributional distance between residual-load profiles.
  - [ ] Plot gap against distance for each algorithm and heuristic setting.
  - [ ] With the single-axis variants, attribute the M0→M3 gap to its components.
- **Acceptance:** figures and a one-page interpretation reviewed by the scientific lead.

### M2-04 Failure taxonomy

`analysis` · S–M · depends on: M2-02

- **Tasks:**
  - [ ] Classify every lost test episode by failure type (islanding, unmet demand, cascade) and by situation (time of day, season, residual load).
  - [ ] Compare RL2Grid's operational signals (margin, overloads, topology changes) between in-distribution and shifted agents.
  - [ ] Pick three illustrative failures and describe each step by step.
- **Acceptance:** a short report answering “what goes wrong when an agent meets a new mix?”

### M2-05 Gate 3 report

`writing` · S · depends on: M2-03, M2-04

- **Tasks:** write the gate report (Checkpoint summaries); recommend continuing with D3–D4 or redirecting to E1 and extreme weeks.
- **Acceptance:** the scientific lead confirms the decision in writing.

### M2-06 First short write-up

`writing` · S–M · depends on: M2-03

- **Context:** an early, short publication fixes the claim in public and gets feedback: an extended abstract or a workshop paper.
- **Tasks:**
  - [ ] Pick a venue whose deadline fits (check current calls; Polish options include PP-RAI's extended abstracts).
  - [ ] Draft around one figure (gap against distance) and one table (the matrix).
- **Acceptance:** submitted, or a written decision to target a later venue.

## M3 Robustness

Every intervention issue reports the same three numbers, so they can be compared in one table: **gap closed** (fraction of the M0→M3 gap recovered), **in-distribution cost** (change in survival on M0), and **compute cost** (CPU hours relative to the baseline training). Each starts from the M2 baselines and the same seeds. Pitfall common to all: tuning an intervention on test scenarios. Tune on validation only.

### M3-01 Recalibrated normalization

`agents` · S · depends on: M2-03

- **Context:** the cheapest possible fix for scaling shift (Primer 3's table): recompute input normalization statistics on the target mix, without retraining.
- **Tasks:** \[ \] locate where RL2Grid normalizes observations; \[ \] recompute statistics from a few target-mix episodes; \[ \] re-evaluate the M0 agents on M1–M3.
- **Acceptance:** the three numbers reported. A null result is expected and still useful: it rules out the trivial explanation.

### M3-02 Heuristic scaffolding

`agents` · S–M · depends on: M2-03

- **Context:** heuristics decide when the agent acts. Under more volatile mixes the idle threshold may need to change; the van der Sar survey calls it the activation threshold (Paper notes).
- **Tasks:** \[ \] evaluate M0 agents with idle thresholds of, for example, 90%, 95% and 98% on every mix; \[ \] compare idle with recovery under shift.
- **Acceptance:** a table of thresholds against mixes; a recommendation.

### M3-03 Training on a mixture of mixes

`agents` · M · depends on: M2-03

- **Context:** the "make training look like testing" family (Primer 3).
- **Tasks:** \[ \] train on episodes sampled from M0–M2, evaluate on all four (M3 held out as the extrapolation test); \[ \] repeat with all four mixes for an upper bound.
- **Acceptance:** the three numbers, with M3 reported separately as held out.
- **Pitfalls:** mixing ratio matters; start with equal sampling and change it only by decision record.

### M3-04 Curriculum over renewable share

`agents` · M · depends on: M3-03

- **Context:** the 2022 challenge found training-scenario choice mattered (Paper notes); a curriculum orders training from easy to hard mixes.
- **Tasks:** \[ \] train M0 → M1 → M2 in stages; \[ \] compare with M3-03 at equal total steps.
- **Acceptance:** the three numbers; curriculum against mixture at equal compute.

### M3-05 Fine-tuning cost

`agents` · S–M · depends on: M2-03

- **Context:** not zero-shot, but what an operator would do: how much new training restores performance on a new mix?
- **Tasks:** \[ \] fine-tune M0 agents on each target mix for increasing budgets; \[ \] plot recovered survival against fine-tuning steps; \[ \] measure retention on M0 afterwards.
- **Acceptance:** recovery curves per mix, and retention numbers (the seed of extension E2).

### M3-06 Ensembles and the uncertainty-gated fallback

`agents` `evaluation` · M · depends on: M2-02, M0-04

- **Context:** D4 and RQ4; Primer 3's section on uncertainty; the trust paper's attention budget (Paper notes).
- **Learn first:** [Deep Ensembles](https://arxiv.org/abs/1612.01474).
- **Tasks:**
  - [ ] Treat five seeds of one configuration as an ensemble; define disagreement (for example, the fraction of members disagreeing with the majority action).
  - [ ] Measure whether disagreement rises before failures (lead time) on shifted mixes.
  - [ ] Build the hybrid agent: the greedy expert acts whenever disagreement exceeds a threshold chosen on validation scenarios.
  - [ ] Report survival against handover share for each mix, sweeping the threshold.
- **Acceptance:** the survival-against-handover curves; the lead-time analysis.
- **Pitfalls:** an ensemble of identical agents shows no disagreement; check that seeds actually produce different policies.

### M3-07 Graph encoder spike

`agents` `spike` · M, time-boxed to three weeks · depends on: M2-03

- **Context:** E5. Read de Jong et al.'s representation choices first (Paper notes).
- **Tasks:** \[ \] implement a graph encoder for observations with [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/); \[ \] train on M0, evaluate on all mixes.
- **Continue only if:** in-distribution survival is within the baseline's interval on bus14 within the time box. Otherwise write up and stop.

### M3-08 Check on bus36

`agents` · M · depends on: M2-03, M1-04 for bus36

- **Context:** does the bus14 picture hold on a larger grid? Use a heuristic setting where baselines survive measurably (recovery reached 0.29 on bus36-MO-v0).
- **Tasks:** \[ \] generate M0 and M3 for bus36; \[ \] run the corner cells of the matrix (M0→M0, M0→M3, M3→M3).
- **Acceptance:** the gap on bus36 with intervals, compared with bus14's.

## M4 Scale and share

### M4-01 The storage axis on bus118

`data` `agents` · M · depends on: Gate 4

- **Context:** E4: does storage offset high-renewable volatility? The 118-bus grids with batteries are the only RL2Grid grids that can answer it.
- **Tasks:** \[ \] generate M0 and M3 for bus118 with and without the storage capacity of the pathway; \[ \] run the corner cells with the best heuristic setting.
- **Acceptance:** gap with and without storage, with intervals. Beware the floor effect: baselines survive under 0.3 here.

### M4-02 Public release of the scenario pack

`infra` `writing` · S · depends on: M1-07

- **Tasks:** \[ \] choose a licence compatible with the source data's terms; \[ \] write a datasheet: sources, method, validation, limitations; \[ \] deposit on Zenodo for a DOI; \[ \] link from the repository README.
- **Acceptance:** a citable, versioned release that someone outside the team can load with RL2Grid in under an hour.

### M4-03 Full paper

`writing` · M–L (split it when it starts) · depends on: Gate 4

- **Tasks:** \[ \] outline around the three reviewer questions in the Executive Summary; \[ \] reuse checkpoint and gate reports for methods and results; \[ \] internal review by the scientific lead and the power-engineering reviewer.

### M4-04 Upstream contribution

`infra` · S–M · depends on: M4-02

- **Context:** contributing a scenario-pack loader or mix option to RL2Grid makes the work visible and reusable.
- **Tasks:** \[ \] open an issue on the RL2Grid repository proposing the feature; \[ \] submit a pull request following their conventions.

## Spikes

Spikes are time-boxed explorations of extensions, at most three weeks for one or two people, each with a continuation rule set in advance. Every spike ends with a one-page write-up, whatever the result: what was tried, what happened, and whether to continue.

### S-01 Offline RL on expert logs

`spike` · depends on: M0-04, M0-08

- **Context:** E6. Does diverse logged data generalize better than online training?
- **Tasks:** \[ \] log greedy-agent decisions across many scenarios of several mixes; \[ \] train behaviour cloning first, then one offline RL method or a Decision Transformer; \[ \] evaluate on all mixes.
- **Continue if:** behaviour cloning on bus14 reaches at least the greedy agent's survival on its training mixes.

### S-02 Evolution strategies

`spike` · depends on: M0-03

- **Context:** E7; the 2020 winner used evolutionary optimization to break a plateau.
- **Tasks:** \[ \] implement a simple evolution-strategies loop around the PPO network's weights, parallel across cores; \[ \] train on M0; evaluate on all mixes.
- **Continue if:** within the time box, it matches PPO + idle within its interval on bus14 at comparable CPU hours.

### S-03 Forecast error as an axis

`spike` `data` · depends on: M1-04

- **Context:** E1, and the redirect if Gate 3 finds a small gap.
- **Tasks:** \[ \] generate variants of a mix with increasing forecast noise; \[ \] evaluate agents that use forecasts in their observations.
- **Continue if:** survival degrades measurably as forecast noise grows.

### S-04 Re-ranking the action set

`spike` `analysis` · depends on: M1-04

- **Context:** E3. RL2Grid's top-50 topology actions were ranked under the original time series.
- **Tasks:** \[ \] rerun RL2Grid's ranking procedure (simulate, rank actions by survival) on M3; \[ \] compare the top-50 lists; \[ \] train PPO + idle on M3 with each list.
- **Continue if:** the lists differ substantially or the re-ranked list closes part of the gap. Either way, it is a clean diagnostic for the paper.

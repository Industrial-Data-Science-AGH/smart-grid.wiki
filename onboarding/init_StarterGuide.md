# RL2Grid Starter Study Guide

# RL2Grid Starter Study Guide

November 11, 2026 · @Dawid

## How to use this guide

**The goal.** By the end you can run, read and change RL2Grid inside our dev container, and the team has reproduced RL2Grid's bus14 PPO + idle baseline with every run logged to MLflow. That is milestone M0 of the [Smart Grid Project Handbook](https://claude.ai/artifact/RsUDmxYU1wxg1ydoSFkMF5), and everything else in the project builds on it.

**Who it is for.** Anyone joining with comfortable Python and basic NumPy, but little or no RL and no power-systems background. The handbook's primers explain the concepts; this guide is the practical path: what to run, in what order, and how to know it worked.

**How long.** Roughly six to eight weeks at 6–8 hours a week, an estimate to revise after the first cohort. Modules 0–3 are individual; modules 4–7 are team work that maps onto handbook issues.

| Module | Topic | Time (estimate) | Handbook issues |
| --- | --- | --- | --- |
| 0 | Working environment | 2–4 h | M0-01 |
| 1 | RL essentials, hands-on | 2 weeks | – |
| 2 | Grid2Op hands-on | 1 week | M0-04 (greedy agent) |
| 3 | From Grid2Op to Gymnasium | 3–4 days | – |
| 4 | RL2Grid anatomy | 3–4 days | – |
| 5 | Integration into our repository | 1–2 weeks | M0-02, M0-05, M0-06 |
| 6 | Reproducing the baselines | 1–2 weeks plus compute | M0-03 |
| 7 | First evaluation | 1 week | M0-08, M0-09 |

**Every module has the same shape:**

- **Goal:** what you can do afterwards.
- **Learn:** the minimum reading or viewing, with links.
- **Concepts:** the ideas that matter, explained briefly.
- **Do:** exercises to run in the dev container.
- **Check:** questions or results that prove you got there.
- **Pitfalls:** what usually goes wrong.

Work in `sandboxes/<your-name>/` for exercises; nothing there is imported by the package. When an exercise produces something reusable, such as the greedy agent, it moves into `src/core` through a pull request.

Code in this guide is written against the Grid2Op and RL2Grid APIs as documented at the time of writing. Library APIs drift: if a call fails, check the installed version's documentation before assuming the guide is right.

## Module 0: working environment

**Goal:** open the repository in the dev container, confirm the toolchain works, and land a first pull request.

**Learn:**

- The repository README's quickstart: prerequisites, opening the container, the `.env` override for extras.
- uv's guides on [projects](https://docs.astral.sh/uv/concepts/projects/) and [locking and syncing](https://docs.astral.sh/uv/concepts/projects/sync/).
- VS Code's [Dev Containers overview](https://code.visualstudio.com/docs/devcontainers/containers), only the first sections.

### Concepts

- **Image, container, volume.** The image is the recipe (Dockerfile); the container is a running instance of it; volumes hold what must survive a rebuild. Our virtual environment lives in a named volume (`smart-grid_venv`), so rebuilding the container does not reinstall everything.
- **Lockfile.** `uv.lock` pins every package version. `uv sync --locked` installs exactly what it says and fails if `pyproject.toml` and the lock disagree, which is what keeps everyone's environment identical.
- **Extras.** Optional dependency groups. The default `cpu-rl` installs CPU-only PyTorch plus Grid2Op, lightsim2grid, Gymnasium and Stable-Baselines3. The active choice is in `$SYNC_EXTRAS`.
- **Reopen vs. rebuild.** *Reopen in Container* restarts the existing container; *Rebuild Container* recreates it. Extras are read when the container is created, so changing them needs a rebuild.

### Do

1. Open the repository and choose **Reopen in Container**. The first build takes several minutes.
2. In the container's terminal, check the toolchain:

```bash
echo $SYNC_EXTRAS              # expect: --extra cpu-rl
whoami; uname -sm              # expect: nonroot, Linux x86_64
python --version; uv --version
python -c "import core, torch, grid2op; print(grid2op.__version__)"
```

1. Create `sandboxes/<your-name>/` and run a one-line script from it.
2. Make a branch, fix one small thing in the README, open a pull request, and get it reviewed.

### Known issue to settle before Module 5: Python 3.12

RL2Grid's `main.py` uses f-strings with nested quotes of the same kind (`f"{args.alg}_{"T" if …}"`), which is valid only from **Python 3.12** onwards; its conda environment pins 3.12.2. Our container currently pins 3.11, so `main.py` fails with a syntax error before anything runs. The fix is a decision record and four edits: the base image tag (the `python3.12` variant of the uv image), `requires-python` in `pyproject.toml`, `.python-version`, and a relock. Do it once, early, so everyone rebuilds at the same time.

### Check

- All four commands in step 2 succeed.
- Your pull request is merged.
- You can explain why changing extras needs a rebuild but changing code does not.

### Pitfalls

- A terminal tab opened before the container started is still on your host machine. If `uname` prints something other than Linux, open a new terminal.
- On Apple Silicon the container runs under x86 emulation: everything works, but slower.
- If the build fails with a Buildx `--allow=fs.read` error, follow the README's workaround note.

## Module 1: RL essentials, hands-on

**Goal:** understand value-based and policy-gradient RL well enough to read RL2Grid's DQN and PPO code, and to train and diagnose a PPO agent on a toy task.

**Learn** (pick one main track and use the other for reference):

- [Spinning Up](https://spinningup.openai.com/), Part 1: key concepts, kinds of algorithms, introduction to policy optimization.
- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course): units 1–3 (basics, Q-learning, DQN) and the PPO unit.
- [Sutton & Barto](http://incompleteideas.net/book/the-book-2nd.html), chapters 3 and 6, when you want the theory properly.
- [The 37 Implementation Details of PPO](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/): written by CleanRL's authors, and RL2Grid's PPO is built on CleanRL. Read it in week 2.

### Concepts

- **MDP, return, discount.** The agent maximizes the discounted sum of rewards. The discount γ sets the horizon: rewards about 1/(1−γ) steps away still count. RL2Grid uses γ = 0.9, an effective horizon of about 10 *decisions*; with the idle heuristic one decision can span many grid steps.
- **Value functions.** V(s) is the expected return from a state; Q(s, a) from a state and action. The Bellman equation says a value equals the immediate reward plus the discounted value of the next state.
- **Temporal-difference learning.** Update a value estimate towards reward plus the estimate of the next value, without waiting for the episode to end.
- **DQN.** Q-learning with a neural network, a replay buffer of past transitions and a slowly updated target network. Works only for discrete actions, so in RL2Grid only for topology tasks.
- **Policy gradients and PPO.** Learn the policy directly, pushing up actions with positive *advantage* (better than the value estimate expected). PPO clips each update so the policy cannot move too far from the one that collected the data.
- **On- vs. off-policy.** PPO learns only from data its current policy collected; DQN and SAC reuse old data from a buffer.
- **Vectorized environments.** Many environment copies step in parallel to collect data faster. RL2Grid defaults to 50 copies, which matters for your laptop (Module 6).

### RL2Grid's PPO settings, decoded

These are the defaults in `alg/ppo/config.py` and `env/config.py`. Knowing what each does turns the config file from noise into a description of the agent.

| Setting | Value | What it controls |
| --- | --- | --- |
| `total-timesteps` | 80,000,000 | total environment steps; in practice the 48-hour time limit stops runs first |
| `n-envs` × `n-steps` | 50 × 400 | each update uses 20,000 transitions |
| `gamma` | 0.9 | short horizon (see above) |
| `gae-lambda` | 0.95 | bias–variance trade-off in advantage estimates |
| `actor-lr` / `critic-lr` | 3e-5 / 3e-4 | the policy learns ten times more slowly than the value function |
| `update-epochs` × `n-minibatches` | 40 × 4 | how many gradient passes over each batch; high, so clipping matters |
| `clip-coef` | 0.2 | how far one update may move the policy |
| `entropy-coef` | 0.01 | bonus for keeping the policy random, to keep exploring |
| `actor-layers` / `critic-layers` | 256-128-64 / 512-256-128, tanh | network sizes |
| `norm-obs` | true | inputs normalized with running statistics (important in Module 7) |

### Do

1. **Week 1:** write tabular Q-learning for Gymnasium's `FrozenLake-v1` (about 50 lines). Then run CleanRL's `dqn.py` on `CartPole-v1` and read the code alongside Spinning Up.
2. **Week 2:** run CleanRL's `ppo.py` on CartPole, logging to MLflow. Then pick one setting (entropy coefficient, clip coefficient or number of environments), run three values × three seeds, and plot the nine learning curves together.

### Check

1. Why is DQN unusable for RL2Grid's redispatch tasks?
2. What does PPO's clipping prevent, and why does it matter more with 40 update epochs?
3. In your week-2 plot, which differences between settings are bigger than the differences between seeds?
4. With γ = 0.9, how much is a reward 20 decisions away worth relative to an immediate one?

### Pitfalls

- Judging a setting from one seed. Your week-2 plot should cure this.
- Confusing training returns (from a stochastic policy) with evaluation returns (deterministic). They differ.
- CartPole is solved in minutes; grid tasks take millions of steps. Do not calibrate patience on toy tasks.

## Module 2: Grid2Op hands-on

**Goal:** create a Grid2Op environment, read its observations, build and simulate actions, run full episodes, and write the do-nothing and greedy agents the project uses as baselines.

**Learn:**

- The handbook's Primer 1 (grids for ML people) and the first half of Primer 2.
- The [Grid2Op documentation](https://grid2op.readthedocs.io/): the getting-started notebooks on environments, observations, actions and `simulate`.

### Concepts

- **Environment = grid + time series + rules.** `grid2op.make("l2rpn_case14_sandbox")` loads the 14-bus grid (RL2Grid's `bus14`), its chronics (load and generation time series, one month per scenario) and the game rules: cooldowns, how many substations may change per step, overload tolerance.
- **Observation.** A Python object with named arrays. The ones you will use most: `rho` (line loadings), `line_status`, `topo_vect` (which bus every element is on), `gen_p`, `load_p`, `timestep_overflow`, and the cooldown counters.
- **Action.** Built from a dictionary: `set_bus` for topology, `set_line_status` for lines, `redispatch` for generators. The empty dictionary is do-nothing.
- **`simulate`.** Runs a power flow on the observation with a candidate action, using forecasts for the next step, without committing. It is how expert agents look ahead.
- **Episode.** Steps until the chronics end or the grid fails (`done` becomes `True` early).

### The 14-bus grid, concretely

Checked against Grid2Op 1.11.0: 14 substations, 20 lines, 11 loads and 6 generators, which are one nuclear (140 MW), one thermal (120 MW), one wind (70 MW), two solar (70 and 40 MW) and one hydro (100 MW). There are 57 elements in `topo_vect`, and substation sizes range from 2 to 7 elements. Keep the generator list in mind: it is what our scenario pack will reweight to represent the Polish mix.

### Do

**1. Create the environment and inspect it.**

```python
import grid2op
from lightsim2grid import LightSimBackend

env = grid2op.make("l2rpn_case14_sandbox", backend=LightSimBackend())
print(env.n_sub, env.n_line, env.n_gen, env.n_load)   # 14 20 6 11
print(list(env.gen_type), list(env.gen_pmax))
print(list(env.sub_info))                              # elements per substation
```

The first `make` downloads the dataset into `~/data_grid2op`. For quick experiments without downloading, `grid2op.make("l2rpn_case14_sandbox", test=True)` uses a tiny bundled copy (3 short scenarios).

**2. Run a do-nothing episode and plot the worst line loading.**

```python
obs = env.reset(seed=0, options={"time serie id": 0})
do_nothing = env.action_space({})
max_rho, done = [], False
while not done:
    obs, reward, done, info = env.step(do_nothing)
    max_rho.append(obs.rho.max())
print("survived", obs.current_step, "of", obs.max_step, "steps")
```

Plot `max_rho` over time. Find the moments it approaches 1.0, and look up the time of day and season of those moments.

**3. Build, inspect and simulate actions.**

```python
split = env.action_space({"set_bus": {"substations_id": [(1, [1, 2, 1, 2, 1, 2])]}})
print(split)                                   # readable description
cut   = env.action_space({"set_line_status": [(3, -1)]})
redis = env.action_space({"redispatch": [(0, 1.5)]})

sim_obs, sim_reward, sim_done, sim_info = obs.simulate(split)
print(sim_done, sim_obs.rho.max(), sim_info["exception"])
```

Try several bus splits on substation 1 and compare their simulated worst loading. Note how one local switch changes loadings across the whole grid.

**4. Write the greedy agent (handbook issue M0-04).** Unzip RL2Grid's `env/action_spaces.zip`; the file `bus14_action_space.npy` holds 209 topology actions as vectors (difficulty 0 uses the first 50; action 0 is do-nothing).

```python
import numpy as np

vectors = np.load("action_spaces/bus14_action_space.npy", allow_pickle=True)
actions = [env.action_space.from_vect(v) for v in vectors[:50]]

def greedy(obs, threshold=0.95):
    if obs.rho.max() < threshold:
        return actions[0]                      # idle, like RL2Grid's heuristic
    best, best_rho = actions[0], np.inf
    for a in actions:
        sim_obs, _, sim_done, _ = obs.simulate(a)
        if not sim_done and sim_obs.rho.max() < best_rho:
            best, best_rho = a, sim_obs.rho.max()
    return best
```

Run do-nothing and greedy on the same five scenarios and compare survival.

### Check

- You can print the action that changed a substation and explain it in words.
- Greedy survives at least as long as do-nothing on every scenario you ran, and you know how much slower it is.
- You can explain why the greedy agent checks the threshold first.

### Pitfalls

- **Throughput.** Measured in a test sandbox with lightsim2grid: about 900 do-nothing steps per second per core, and about 2 ms per simulated action. A greedy decision over 50 actions costs roughly 0.1 s, and over the full 209 four times more. Measure on your machine.
- **Download failures.** Grid2Op lists datasets through the GitHub API, which allows only a few unauthenticated requests per hour per IP address; behind shared networks you may hit the limit. The datasets themselves are on Hugging Face. Wait, or download the archive by hand into `~/data_grid2op`, and keep that folder in a persistent volume so it is downloaded once.
- **Version traps.** Grid2Op 1.11.0, the version RL2Grid pins, needs `setuptools<81` (it imports `pkg_resources`) and `pandas<3` (pandas 3 makes the arrays it writes read-only). Both errors surface as confusing tracebacks inside `grid2op.make`.
- Use `obs.simulate` freely in agents, but never inside a training reward: it multiplies the cost of every step.

## Module 3: from Grid2Op to Gymnasium

**Goal:** understand how a Grid2Op environment becomes something an RL library can train on, by rebuilding a small version of RL2Grid's environment yourself.

**Learn:** Grid2Op's documentation on the [Gymnasium compatibility module](https://grid2op.readthedocs.io/en/latest/gym.html); Gymnasium's pages on [spaces](https://gymnasium.farama.org/api/spaces/) and [wrappers](https://gymnasium.farama.org/api/wrappers/).

### Concepts

RL libraries expect flat arrays in and integers or vectors out. Grid2Op speaks in observation and action objects. The `grid2op.gym_compat` module translates:

- **`GymEnv`** wraps a Grid2Op environment in the Gymnasium interface: `reset()` returns `(obs, info)` and `step()` returns five values, `(obs, reward, terminated, truncated, info)`, instead of Grid2Op's four.
- **`BoxGymObsSpace`** flattens the chosen observation attributes into one vector.
- **`DiscreteActSpace`** turns a list of Grid2Op actions into integers 0…N−1; `BoxGymActSpace` does the same for continuous redispatch. `action_space.from_gym(i)` converts back.
- **Wrappers** stack behaviour on top: RL2Grid's heuristics and observation normalization are both wrappers.

### How RL2Grid assembles its environment

Read `env/utils.py` (`auxiliary_make_env`) with this outline beside it; it is the single most important function in the repository for our study.

1. `grid2op.make` with lightsim2grid and a combined reward. For training: a flat survival reward (weight 1.0), a redispatch-cost reward (0.5) and an overload reward (1.0).
2. `GymEnv` with shuffled chronics and no forecasts; game rules set so only one substation and one line may change per step.
3. Observation attributes from `env/scenario.json`: by default `gen_p`, `gen_theta`, `load_p`, `load_theta`, `rho`, `time_before_cooldown_line`; topology tasks add `topo_vect`, `line_status`, `timestep_overflow`, `time_before_cooldown_sub`. RL2Grid's config marks bus14 as having no maintenance, so those attributes are absent there.
4. Topology actions from the `.npy` list, truncated by difficulty (bus14: 50 or 209).
5. The heuristic wrapper, if enabled, then `NormalizeObservation`.

**How the idle wrapper works.** After the agent acts, the wrapper keeps stepping the grid with do-nothing for as long as every line is below 95% loading, accumulating the discounted reward of those steps. Control returns to the agent only when a line is at risk or the episode ends. `reset` does the same, so every agent decision happens in a risky state. One agent "step" can therefore be hundreds of grid steps, which is why heuristic agents learn faster and why their step counts are not comparable with non-heuristic ones.

### Do

Build a minimal RL2Grid-like environment in your sandbox, in about 60 lines:

```python
import grid2op, gymnasium as gym, numpy as np
from lightsim2grid import LightSimBackend
from grid2op.gym_compat import GymEnv, BoxGymObsSpace, DiscreteActSpace

g2o = grid2op.make("l2rpn_case14_sandbox", test=True, backend=LightSimBackend())
vectors = np.load("action_spaces/bus14_action_space.npy", allow_pickle=True)[:50]

env = GymEnv(g2o)
env.observation_space = BoxGymObsSpace(g2o.observation_space,
    attr_to_keep=["gen_p", "load_p", "rho", "topo_vect", "line_status", "timestep_overflow"])
env.action_space = DiscreteActSpace(g2o.action_space, action_list=vectors)

obs, info = env.reset(seed=0)
obs, reward, terminated, truncated, info = env.step(0)   # action 0: do-nothing
```

Then:

1. Write your own idle wrapper as a `gym.Wrapper` subclass: in `step`, after the agent's action, loop do-nothing while `env.init_env.current_obs.rho.max() < 0.95`.
2. Count agent decisions per episode with and without your wrapper on the same scenario.
3. Add `gym.wrappers.NormalizeObservation` and inspect its `obs_rms.mean` and `obs_rms.var` after a few hundred steps.
4. Train Stable-Baselines3's PPO on your environment for ten minutes, only to see the pieces connect, not to get a good agent.

### Check

- You can explain why 50 actions become integers 0–49, and what `from_gym` returns.
- Your decision counts show how much the idle wrapper shortens the agent's problem.
- You can name the two places where RL2Grid's environment differs from plain Grid2Op: the rules (one change per step) and the wrappers.

### Pitfalls

- **Normalization statistics are per environment and not saved.** RL2Grid normalizes observations with running statistics inside each environment copy, and its checkpoints store networks and optimizers but not those statistics. An agent reloaded later sees inputs normalized differently from training. Module 7 deals with this; remember it whenever you evaluate a saved agent.
- Grid2Op actions are vectors of length 166 for bus14; mixing up `from_vect` (vector → action) and `from_gym` (integer → action) gives silent errors.

## Module 4: RL2Grid anatomy

**Goal:** know where everything lives in RL2Grid, what one training run does from start to finish, and which arguments reproduce which result in the paper.

**Learn:** RL2Grid's [README](https://github.com/emarche/RL2Grid) and Sections 3–4 of the [paper](https://arxiv.org/html/2503.23101v2); the RL2Grid note in the handbook's Paper notes tab.

### The repository

Described as of commit `6cd81a1` (September 2026). It is small: about 30 Python files.

| Path | What it holds |
| --- | --- |
| `main.py` | entry point: arguments, run name, seeding, vectorized environments, dispatch to an algorithm |
| `alg/<name>/` | one folder per algorithm (`dqn`, `ppo`, `sac`, `td3`, `lagr_ppo`), each with `config.py` (hyperparameters), `agent.py` (networks) and `core.py` (training loop) |
| `env/utils.py` | `auxiliary_make_env`: builds every environment (Module 3) |
| `env/heuristic.py` | the idle and recovery wrappers |
| `env/reward.py`, `env/cmdp.py` | reward components and the constrained variants |
| `env/eval.py` | the periodic deterministic evaluation |
| `env/scenario.json` | grid IDs, observation attributes, which grids have maintenance, opponents, batteries |
| `env/action_spaces.zip` | pre-ranked topology actions for every grid (bus14 small; the 118-bus files are hundreds of MB unzipped) |
| `common/` | logger, checkpointing, seeding, shared imports |

[embedded content: RL2Grid at commit 6cd81a1 · read in this order]

### The arguments that matter

| Argument | Default | Note |
| --- | --- | --- |
| `--env-id` | `bus14` | grid task; IDs are in `env/scenario.json` |
| `--action-type` | `topology` | or `redispatch` |
| `--difficulty` | 0 | bus14 has levels 0–1 |
| `--alg` | `PPO` | `DQN`, `PPO`, `SAC`, `TD3`, `LAGRPPO` |
| `--use-heuristic` | **False** | must be `True` to reproduce the "+ idle" results |
| `--heuristic-type` | `idle` | or `reconnect`, the code's name for the paper's *recovery* heuristic |
| `--n-envs` | 50 | parallel environment processes; reduce on a laptop |
| `--seed` | 0 | change it for every run |
| `--time-limit` | 2790 | minutes, at most 2800: the paper's 48-hour cap |
| `--checkpoint`, `--resume-run-name` | off | save and resume long runs |
| `--track` | False | Weights & Biases logging; off by default |
| `--n-threads` | 12 | PyTorch threads; match the cores you have |

Run names encode the configuration, for example `PPO_bus14_T_3_0_H_I__…`: algorithm, grid, T for topology, seed, difficulty, H for heuristic, I for idle, then a timestamp. The reproduction of PPO + idle on bus14, seed 3, is therefore:

```bash
python main.py --env-id bus14 --action-type topology --difficulty 0 \
  --alg PPO --use-heuristic True --heuristic-type idle --seed 3
```

### Do

1. Read `main.py`, `env/utils.py` and `env/heuristic.py` in full; annotate them in a sandbox copy.
2. Read `alg/ppo/core.py` next to CleanRL's `ppo.py` from Module 1, and list the differences (separate actor and critic learning rates, the evaluator, checkpointing).
3. With a debugger, follow one agent step from `core.py` through the idle wrapper and `GymEnv` into Grid2Op and back.

### Check

1. Which three arguments distinguish the paper's "PPO", "PPO + idle" and "PPO + recovery" runs?
2. Where would you change the number of evaluation episodes, and why might three be too few for our study?
3. Why are topology actions shared between processes through a `Manager`, and what does that cost for the 118-bus grids?

### Pitfalls

- **Heuristics are off by default.** A run without `--use-heuristic True` reproduces the vanilla results (0.74 on bus14), not the headline 0.99.
- **Name mismatch.** The paper's "recovery" is `reconnect` in the code (`GridOpRecoAndRevertBus`).
- **Platform.** The README says RL2Grid is tested on Linux only and that a Grid2Op change broke macOS. Our Linux container makes this a non-issue, but never run it natively on a Mac.

## Module 5: integrating RL2Grid into our repository

**Goal:** RL2Grid runs from our repository, in our locked environment, logging to MLflow, with a smoke test in CI. This module is team work: it covers handbook issues M0-02, M0-05 and M0-06, and each decision below deserves its own decision record.

**Learn:** git [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules); uv's [dependency management](https://docs.astral.sh/uv/concepts/projects/dependencies/); MLflow's [tracking quickstart](https://mlflow.org/docs/latest/).

### Decision 1: vendor RL2Grid as a pinned submodule, not a package

The handbook suggested a git dependency. Reading the code changes that advice:

- `setup.py` uses `find_packages()`, so installing RL2Grid puts top-level packages named `alg`, `common` and `env` into the environment. Those generic names invite collisions.
- RL2Grid loads `scenario.json` and the unzipped action spaces relative to its own `env/` folder. Installed into `site-packages`, the action spaces would have to be unzipped inside the installed package.
- Its modules import each other as `from alg…` and `from common…`, so they expect to run from the repository root.

So: add RL2Grid as a git submodule at `third_party/RL2Grid`, pinned to a commit (`6cd81a1` at the time of writing), and run it from there. Its own dependencies go into our `pyproject.toml`. Updating RL2Grid becomes a deliberate act: move the submodule pointer, rerun the smoke test, write it down.

### Decision 2: dependencies, pinned to what RL2Grid tested

Add to the `cpu-rl` extra, then `uv lock` and commit both files together:

| Package | Pin | Why |
| --- | --- | --- |
| `grid2op` | `==1.11.0` | RL2Grid's pin (its comments allow up to 1.12.1) |
| `lightsim2grid` | `==0.9.*` | RL2Grid's pin (comments allow up to 0.10.3) |
| `gymnasium` | `==0.29.1` | RL2Grid's pin; newer versions changed wrappers |
| `stable-baselines3` | `~=2.3` | used by RL2Grid's code |
| `wandb`, `tensorboard` | any | `common/imports.py` imports `wandb` unconditionally, so it must be installed even if unused |
| `setuptools` | `<81` | Grid2Op 1.11.0 imports `pkg_resources` (Module 2) |
| `pandas` | `<3` | pandas 3 breaks Grid2Op 1.11.0's power-flow setup (Module 2) |
| `torch` | CPU build, 2.2–2.9 | RL2Grid's tested range |

And Python 3.12, from Module 0.

### Decision 3: data that lives outside git

- **Action spaces.** A script, `scripts/setup_action_spaces.py`, unzips `env/action_spaces.zip` inside the submodule, idempotently, and only the grids requested (bus14's file is 139 kB; the 118-bus files are hundreds of MB). The unzipped folder is git-ignored.
- **Grid2Op datasets.** Mount a named volume at `/home/nonroot/data_grid2op` in `docker-compose.yml`, so each dataset downloads once per machine and survives rebuilds.

### Decision 4: MLflow instead of Weights & Biases

RL2Grid only creates its `Logger` when `--track True`, and the training loop uses it through three things: `store_metrics(global_step, avg_survival, avg_return, tags)`, `close()` and a `wb_path` attribute read by the checkpoint. A drop-in replacement with the same interface keeps RL2Grid unmodified:

```python
# src/core/training/mlflow_logger.py
import mlflow, numpy as np

class MLflowLogger:
    def __init__(self, run_name, args, log_freq=1):
        mlflow.set_experiment(args.exp_tag or "rl2grid")
        mlflow.start_run(run_name=run_name)
        mlflow.log_params({k: str(v) for k, v in vars(args).items()})
        self.wb_path = ""                      # read by the checkpoint; unused here

    def store_metrics(self, global_step, avg_survival, avg_return, tags, *extra):
        record = {f"reward/{t}": float(v) for t, v in zip(tags, np.atleast_1d(avg_return))}
        record["eval/survival"] = float(avg_survival)
        mlflow.log_metrics(record, step=global_step)

    def close(self):
        mlflow.end_run()
```

Our entry point patches it in, then runs RL2Grid's own `main.py` with its own argument parsing:

```python
# scripts/train.py  (run with RL2Grid's arguments, plus --track True)
import runpy, sys
RL2GRID = "third_party/RL2Grid"
sys.path.insert(0, RL2GRID)

from core.training.mlflow_logger import MLflowLogger
import common.logger, alg.ppo.core, alg.dqn.core
common.logger.Logger = MLflowLogger
alg.ppo.core.Logger = MLflowLogger      # modules bind the name at import time
alg.dqn.core.Logger = MLflowLogger

runpy.run_path(f"{RL2GRID}/main.py", run_name="__main__")
```

Patch every algorithm module you use; check each `core.py` for how it imports `Logger`. Tag each MLflow run with the git commit and the submodule commit as well.

### Decision 5: the CI smoke test

A run small enough for CI, which still exercises every component:

```bash
python scripts/train.py --env-id bus14 --alg PPO --use-heuristic True \
  --n-envs 2 --n-steps 50 --eval-freq 100 --total-timesteps 400 \
  --time-limit 10 --track True --n-threads 2
```

Cache the uv cache, the unzipped bus14 action space and the bus14 dataset between CI runs. Check the exact constraints in `core.py` (for example, `eval-freq` must be a multiple of `n-envs`) if a smoke configuration is rejected.

### Check

- A fresh container runs the smoke command, and the run appears in MLflow with parameters and survival metrics.
- `uv lock --check` passes in CI.
- Each of the five decisions has a decision record.

### Pitfalls

- **Forgetting `--track True`:** without it no logger is created, and nothing reaches MLflow.
- **Submodules are not cloned by default:** teammates need `git submodule update --init`; put it in the README and the dev container's lifecycle command.
- **Thread oversubscription:** 50 environment processes plus 12 PyTorch threads on an 8-core laptop is slower, not faster. Match `--n-envs` and `--n-threads` to the cores you have.

## Module 6: reproducing the bus14 baselines

**Goal:** reproduce RL2Grid's main bus14 results within their spread, and measure what a run really costs, so the project's compute budget rests on numbers rather than guesses (handbook issue M0-03).

**Learn:** Section 4 of the RL2Grid paper, especially the learning curves for bus14; Primer 4 of the handbook.

### The targets

Survival on bus14, topology, difficulty 0, from the RL2Grid paper:

| Configuration | Arguments | Paper |
| --- | --- | --- |
| PPO + idle | `--alg PPO --use-heuristic True --heuristic-type idle` | 0.99 |
| PPO + recovery | `--alg PPO --use-heuristic True --heuristic-type reconnect` | 0.97 |
| DQN + idle | `--alg DQN --use-heuristic True --heuristic-type idle` | 0.86 |
| PPO, no heuristic | `--alg PPO` | 0.74 |

Start with PPO + idle (the headline number and our main agent), then PPO without the heuristic (a sanity check that heuristics matter as much as claimed), then DQN + idle.

### What the number means

The survival RL2Grid logs comes from its evaluator: three deterministic episodes every 10,000 steps, each scored as steps survived divided by episode length. The paper smooths these over many evaluations and averages ten runs. So compare the *shape and plateau* of your curves with the paper's figures, not a single logged value with a table entry. Our own, stricter evaluation comes in Module 7.

### Measure the cost before committing

The project's early estimate (80 runs, at most 48 hours each, "a few thousand CPU hours") silently assumed one core per run. RL2Grid's default runs **50 environment processes** plus up to 12 PyTorch threads per run, so a run can occupy many cores for its whole duration. The real budget is: runs × cores used per run × hours to plateau. Measure all three factors:

1. **Pilot.** One PPO + idle run for 30–60 minutes with `--n-envs` set to your core count minus one and `--n-threads 2`.
2. **Throughput.** From the logs: environment steps per second (`global_step` divided by elapsed time). Check average CPU use with `top` or `/usr/bin/time -v`.
3. **Steps to plateau.** Read from the paper's bus14 curve how many steps PPO + idle needs to reach its plateau.
4. **Budget.** Steps to plateau ÷ steps per second = hours per run; × cores used = core-hours per run; × seeds and configurations = the total. Write it in a decision record, and update the handbook's and the summary's compute claims with it.

If the budget exceeds a workstation, this is the moment to request a PLGrid compute grant, through a supervisor.

### Do

1. Run the pilot and compute the budget (above).
2. Run PPO + idle with seeds 0–4, then the two other configurations, using the runtime image or a `tmux` session so runs survive a closed laptop lid. Use `--checkpoint True` for anything longer than a few hours, so a crash can resume with `--resume-run-name`.
3. Overlay your curves on one MLflow chart per configuration.

### Check

- PPO + idle plateaus near the paper's level for most seeds; PPO without heuristics learns visibly more slowly.
- The budget decision record exists, with measured throughput and core use.
- For each configuration you can state the spread across seeds, not just the mean.

### Pitfalls

- **Comparing too early.** RL curves can plateau for a long time and then improve. Do not declare failure before the step count at which the paper's curve levels off.
- **Oversubscription.** Running several 50-process runs at once on one machine slows all of them; queue runs instead.
- **Determinism is partial.** `--th-deterministic` makes PyTorch deterministic, but multiprocess environments can still introduce small differences between identical seeds. Expect close, not identical, curves.
- **Silent defaults.** Print the merged arguments at the start of every run and check heuristics, difficulty and seed before walking away.

## Module 7: first evaluation

**Goal:** evaluate any agent, saved or rule-based, on a frozen set of scenarios, reproducibly, and compare agents with paired statistics (handbook issues M0-08 and M0-09).

**Learn:** the handbook's Primer 4; [rliable](https://github.com/google-research/rliable)'s README and Colab; the Agarwal et al. note in Paper notes.

### Why RL2Grid's evaluator is not enough

It is built for monitoring training, not for a study:

- **Three episodes** per evaluation: far too few to separate agents (Primer 4's power calculation).
- **Shuffled scenarios:** each evaluation draws different months, so two agents are never compared on the same ones.
- **Fresh normalization statistics:** the evaluation environment has its own `NormalizeObservation` wrapper, starting from zero, so the agent's inputs during evaluation are scaled differently from training.

### Concepts

- **Frozen scenario sets.** Choose the validation and test scenario IDs once, write them into a versioned file, and evaluate every agent on exactly those, with fixed environment seeds. In Grid2Op: `env.reset(seed=s, options={"time serie id": k})`.
- **Normalization is part of the agent.** A policy trained on normalized inputs is only defined together with the mean and variance used for normalization. Save them with the networks, and evaluate with them *frozen*.
- **One row per episode.** The harness writes results as data, never as plots: everything downstream reads the table.

### Do

**1. Save normalization statistics at the end of training.** Gymnasium's vector environments expose wrapper attributes, so our entry point can collect each copy's running statistics from the training environments (`envs.get_attr("obs_rms")`), combine them, and save them next to the checkpoint. Verify that this returns what you expect on the smoke run, and record the approach in a decision record.

**2. Evaluate with frozen statistics.** Gymnasium normalizes as (obs − mean) / √(var + 1e-8); a frozen version is a few lines:

```python
import gymnasium as gym, numpy as np

class FrozenNormalize(gym.ObservationWrapper):
    def __init__(self, env, mean, var, eps=1e-8):
        super().__init__(env)
        self.mean, self.std = mean, np.sqrt(var + eps)

    def observation(self, obs):
        return (obs - self.mean) / self.std
```

Build the evaluation environment the way RL2Grid does, but with `FrozenNormalize` in place of `NormalizeObservation`, and load the actor network from the checkpoint (`alg/ppo/agent.py` defines it; the checkpoint stores its state dictionary under `actor`).

**3. Write the harness loop.** For each agent, each scenario ID and each environment seed: reset to that scenario, run until done, append a row with at least `agent`, `run_id`, `train_mix`, `eval_mix`, `scenario_id`, `env_seed`, `steps_survived`, `max_steps`, `survival` and the failure reason. Save as Parquet.

**4. Compare agents.** Evaluate do-nothing, greedy and your five PPO + idle seeds on about 20 test scenarios. Compute per-scenario paired differences between PPO and greedy, then IQM with bootstrap intervals using rliable:

```python
from rliable import library as rly, metrics

# scores[agent]: array of shape (n_runs, n_scenarios) with survival rates
iqm = lambda x: np.array([metrics.aggregate_iqm(x)])
point, intervals = rly.get_interval_estimates(scores, iqm, reps=2000)
```

**5. Pilot power analysis.** From the paired differences, estimate their standard deviation and apply Primer 4's formula: how many scenarios and seeds would detect a 0.05 survival difference? That number goes into the analysis plan.

### Check

- Running the harness twice on the same agent produces identical rows.
- The same saved agent evaluated with fresh versus frozen statistics gives measurably different results; you can explain why frozen is correct.
- You have a short table: IQM survival with 95% intervals for do-nothing, greedy and PPO + idle on bus14.

### Pitfalls

- **Test leakage.** Never choose thresholds, hyperparameters or checkpoints using the test scenarios. That is what the validation set is for.
- **Hidden randomness.** Opponents, chronics shuffling and PyTorch sampling all draw random numbers; seed each one, and evaluate the policy deterministically.
- **Unmatched observation layouts.** The evaluation environment must use exactly the training environment's observation attributes in the same order, or the network silently reads garbage. Assert the observation dimension when loading an agent.

## Troubleshooting

The first four rows were reproduced while preparing this guide; the rest follow from reading RL2Grid's code.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `SyntaxError` on an f-string in `main.py` | Python older than 3.12 | move the project to Python 3.12 (Module 0) |
| `ModuleNotFoundError: No module named 'pkg_resources'` inside `grid2op` | setuptools 81 or newer | pin `setuptools<81` |
| `ValueError: assignment destination is read-only` deep inside `grid2op.make` | pandas 3 with Grid2Op 1.11.0 | pin `pandas<3` |
| `Grid2OpException: Impossible to retrieve data at "https://api.github.com/…datasets.json"` | GitHub API rate limit for unauthenticated requests | wait an hour, or download the dataset archive manually into `~/data_grid2op`; keep that folder in a persistent volume |
| `FileNotFoundError` for `action_spaces/bus14_action_space.npy` | action spaces not unzipped | run `scripts/setup_action_spaces.py` |
| `ModuleNotFoundError: No module named 'alg'` or `'common'` | RL2Grid not on the import path | run through `scripts/train.py`, not by importing RL2Grid from elsewhere |
| `third_party/RL2Grid` is empty | submodule not initialized | `git submodule update --init` |
| `AssertionError: Invalid difficulty` | bus14 has only levels 0 and 1 | use `--difficulty 0` or `1` |
| `AssertionError: Invalid eval frequency` | `--eval-freq` is not a multiple of `--n-envs` | adjust one of them |
| `ValueError: Check the constrained version of the alg/env!` | Lagrangian PPO without constraints, or constraints without it | use `--alg LAGRPPO` only with `--constraints-type 1` or `2` |
| Run finishes but nothing appears in MLflow | `--track` not set, or the logger not patched in that algorithm's module | add `--track True`; patch `Logger` in every `alg/<name>/core.py` you use |
| Machine crawls or runs out of memory | 50 environment processes and 12 threads on a small machine | lower `--n-envs` and `--n-threads`; run one job at a time |
| A saved agent evaluates far worse than its training curve | normalization statistics not reused, or a different observation layout | Module 7: frozen statistics, assert the observation dimension |
| "Numba cannot be loaded" warning | the pandapower backend wants numba | harmless with lightsim2grid; ignore it |

### When something new breaks

1. Reproduce it with the smallest configuration: the CI smoke command, `--n-envs 1`, the test dataset.
2. Print the versions in play: `python -c "import grid2op, lightsim2grid, gymnasium, torch, pandas; print(grid2op.__version__, lightsim2grid.__version__, gymnasium.__version__, torch.__version__, pandas.__version__)"`.
3. Check whether `uv.lock` or the submodule commit changed recently: `git log -p uv.lock` and `git submodule status`.
4. Open an issue with the full traceback, the command and the versions. When it is solved, add a row to this table.

## Completion checklist and next steps

### Each person (Modules 0–3)

- [ ]  Works in the dev container and has merged a first pull request.
- [ ]  Has trained CleanRL PPO on CartPole with three seeds per setting and can read the curves.
- [ ]  Has run do-nothing and greedy agents on bus14 and can explain a bus-split action in words.
- [ ]  Has built a minimal RL2Grid-like Gymnasium environment with an idle wrapper.

### The team (Modules 4–7, milestone M0)

- [ ]  The project runs on Python 3.12, with RL2Grid as a pinned submodule and pinned dependencies.
- [ ]  `scripts/train.py` logs RL2Grid runs to MLflow; the CI smoke test passes.
- [ ]  PPO + idle, PPO and DQN + idle reproduced on bus14 with five seeds each.
- [ ]  A measured compute budget is recorded.
- [ ]  The evaluation harness runs on frozen scenarios with frozen normalization statistics.
- [ ]  A pilot power analysis sets the number of scenarios and seeds.
- [ ]  Each of the decisions in Modules 0, 5, 6 and 7 has a decision record.

When every box is ticked, Gate 1 is in reach: the remaining condition is the systematic literature check (handbook issue M0-07).

### What this guide changes in the handbook

Reading RL2Grid's code surfaced four things the handbook and the summary should absorb:

1. **Python 3.12** is required; the dev container pins 3.11.
2. **A submodule, not a git dependency,** for RL2Grid (issue M0-02).
3. **The compute estimate** assumed one core per run; RL2Grid's default uses 50 environment processes. The measured budget from Module 6 replaces it everywhere, including the summary's "about 80 runs on one workstation".
4. **Normalization statistics** are not saved, and RL2Grid's evaluator re-estimates them from scratch. That interacts directly with the planned "recalibrated normalization" intervention (M3-01): an evaluator that renormalizes online is already partly adapting to the new mix. Our harness must freeze statistics by default and treat recalibration as an explicit intervention.

### Next

- The **chronix2grid spike**: generate one month for bus14, drop it into a copy of the environment folder, and evaluate the do-nothing and PPO agents on it. That de-risks milestone M1.
- The handbook's **M1 issues**: the ENTSO-E pipeline and the PyPSA-PL targets can start in parallel with Modules 6–7.
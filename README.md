# Generalist Gaming Agent (GGA)

Offline real-time gaming agent notebooks for Kaggle's **[Generalist Gaming Agent](https://www.kaggle.com/competitions/generalist-gaming-agent)** competition — playing 32 unseen browser games across 10 genres at 20 fps (200 ms decision grid) using raw screen frames and keyboard/mouse inputs.

---

## Notebooks

| Notebook | Architecture | Notes |
|---|---|---|
| [`gga_submission.ipynb`](gga_submission.ipynb) | Fast CV / heuristic baseline (`PIL` + `numpy`) | Zero-model baseline (`0.02` public LB) verifying the `GGAInferenceServer` submission pipeline. |
| [`gga_hybrid_agent.ipynb`](gga_hybrid_agent.ipynb) | Modular Dual-Speed VLM + Reflex Controller (`agent_pkg/`) | Powered by **Qwen3.8-Flash-Next** (SGLang + MTP drafter) with a fast actor, stateful thinking coach, and sandboxed per-frame Python controllers. |

---

## Hybrid Agent Architecture (`gga_hybrid_agent.ipynb`)

The notebook writes a clean modular package under `/kaggle/working/agent_pkg/`:

- **`llm_client.py`** — `SGLangClient`, `CoachConversation` (prefix-cached per-game history with proactive trimming at `40,000` tokens), and `ServerSupervisor` (automatic health checks & crash relaunch).
- **`hybrid_agent.py`** — `HybridGamingAgent` + `AsyncPlanner`:
  - **Fast Actor** (`ACT_SECONDS=0.25`, `IMG_SIDE_ACT=1024`, greedy): outputs compact 1-line command programs compiled to `sequence` actions, with `Last score` and `Currently held` context.
  - **Stateful Thinking Coach** (`COACH_THINK_TOKENS=2000`, `COACH_STALE_S=65.0`): runs asynchronously on a background thread, analyzes frame history + diff maps, and maintains persistent `SCREEN` / `SCORE` / `LEARNED` / `PLAN` notes.
  - **Guarded Stall Recovery (`_take_stall_command`)**: executes the coach's `ACT:` command directly during stalls (`frozen >= 3` or looping) only if the current frame still matches the exact snapshot that prompted the coach.
  - **Scene-Epoch Protection (`big_epoch`)**: prevents stale coach replies from spawning controllers across level transitions or game-over screens, and triggers faster re-planning (`BIG_CHANGE_MIN_GAP_S=2.5`) after major screen changes.
- **`controller.py`** — Sandboxed `control(s)` runtime (`CtlTracker`, `Blob`, `s.me()`, `s.find()`, `s.moving()`) running every 0.2 s grid point for fast real-time games, with accurate `ctl.last` motion attribution on `skip` turns.
- **`dsl.py` & `vision.py`** — Compact command parser/compiler, flat-border game-area cropping, 0–999 coordinate grid overlay, frame-diff visualization, and menu/game-over regex detection.
- **`o1_*.py` & `solvers/router.py`** — Menu-opening wrapper and scripted solvers for the 4 public sample games (`asteroid_capitalist`, `blarglike`, `cavebots`, `off_line`).

---

## Running on Kaggle

1. Import [`gga_hybrid_agent.ipynb`](gga_hybrid_agent.ipynb) into a Kaggle Notebook.
2. Attach the required inputs under **Input → + Add Input**:
   - **Competitions:** `Generalist Gaming Agent`
   - **Datasets:** `dfranzen/pennyroyal-v253` *(optional: `ozertuu/gga-sglang-cache-builder` for faster startup)*
   - **Models:** `dfranzen/intel-qwen3.8-flash-next-w4a16-autoround`, `dfranzen/albucino-qwen3-8-flash-next-drafter`
3. In **Notebook Settings**, select **RTX Pro 6000** GPU and set **Internet: Off**.
4. Click **Save & Run All**, then **Submit to Competition**.

---

## Local Setup

Place the downloaded competition dataset in `./Data/` (ignored by `.gitignore` due to Chromium/wheel binaries). Python 3.11+ with `pillow` and `numpy` can run protocol validation checks directly against `Data/gga/protocol.py`.

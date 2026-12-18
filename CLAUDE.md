# CLAUDE.md

## What this is

Public release of CRISP (ICRA 2026, "The Robot's Inner Critic: Self-Refinement
of Social Behaviors through VLM-based Replanning"). Only the local MuJoCo-side
utilities are released (`crisp_utils/`): robot structure analysis (joint and
actuator metadata), range-of-motion (ROM) visual references (negative /
default / positive, full and zoomed views), predefined trajectory execution
with state logging and MP4 recording, a keyframe-based dual-view visual
logger, and the standalone Reward-based Adaptive Search (RAS) numeric update.
The LLM/VLM modules (behavior generator, joint code generator, motion
evaluator, refiner loop), prompts and study data are not in the repository.
No robot model is bundled.

## Build / install

```bash
python -m pip install -e ".[dev]"      # mujoco>=3.2, numpy, Pillow, PyYAML, imageio(-ffmpeg)
PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 pytest -q   # one-joint synthetic MJCF fixture
```

Rendering needs an off-screen OpenGL backend (`MUJOCO_GL=egl|osmesa`).

## Run

All examples take `--config <yaml>`; `model_path`/`output_dir` are resolved
relative to the YAML file (`configs/example_robot.yaml` is a placeholder).

- `examples/inspect_robot.py` -> `metadata.json`
- `examples/visualize_joint_range.py [--target name]` -> `joint_ranges/<target>/` (6 PNG + JSON)
- `examples/run_predefined_motion.py [--trajectory file]` -> `predefined_motion/trajectory_run.json` + MP4
- `examples/extract_motion_keyframes.py [--target name]` -> `keyframes/` (full/zoom pairs + JSON)
- `examples/run_ras_demo.py` -> RAS updates with fixed rewards (no simulator)

## Architecture

- `model_loader.py` load MJCF, create `mujoco.Renderer`
- `joint_inspector.py` joints/actuators/ranges; `joint_visualizer.py` ROM images
- `camera.py` full-body and zoom cameras from scene geometry; `renderer.py` RGB helpers
- `trajectory.py` target pose / piecewise / sinusoidal / YAML-JSON-CSV trajectories
- `trajectory_runner.py` steps MuJoCo, clips ctrl, records qpos/qvel/ctrl
- `keyframe_extractor.py`, `dual_view_logger.py` keyframe selection and image pairs
- `ras.py` RAS: pick best of 3 candidates, stop at reward >= 8, resample with sigma = alpha|beta * sigma_base

## Docker (replication)

- `Dockerfile` (python:3.11-slim-bookworm, mujoco 3.3.0, OSMesa CPU rendering).
  Downloads the Unitree G1 from MuJoCo Menagerie at a pinned commit and creates
  `scene_fixed_base.xml` (freejoint and "stand" keyframe removed).
- `docker/run_demo.sh` (default CMD): pytest, then all five examples on the G1
  with `docker/g1_wave.yaml` (ROM of right shoulder roll and elbow, a
  right-arm wave trajectory, keyframes, RAS), then `docker/check_outputs.py`.
  Prints `[demo] RESULT: PASS|FAIL`. Outputs go to `$CRISP_OUTPUT_DIR` or a
  `mktemp` directory.

```bash
docker build -t osrr/limjiyu99__crisp-robot-behavior:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void --name osrr_crisp osrr/limjiyu99__crisp-robot-behavior:demo
```

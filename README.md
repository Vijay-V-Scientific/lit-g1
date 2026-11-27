# lit-g1 — sim-to-real on a humanoid (Unitree g1): the control-law trap

Part of **[LitSim](https://github.com/Vijay-V-Scientific/litsim)** by V-Scientific
— a light MuJoCo simulation, control and task layer for robotics research.

This is the humanoid experiment, and it carries the sharpest lesson in the whole
LitSim set: **you cannot copy one robot's controller onto another robot, and a
randomised simulator is what tells you so.**

## The experiment

The Unitree g1 stands. Its published Menagerie keyframe is a posture on two flat
feet with **straight, braced legs** — held up by its skeleton and the ground, like
a table, not by continuous position servoing. LitSim randomises every mass, gain,
damping and timestep *independently* and asks: which control law survives?

Two controllers, the naive one first:

- **naive joint PD (arm-style)** — what you copy from a fixed-base arm: hold every
  joint angle with a kp/kd servo.
- **gravity feed-forward** — send the model's own static holding torque every tick.

## Measured result

| | gravity feed-forward | naive joint PD |
|---|---|---|
| design model | holds (1.6 mm drift, 0.05 rad tilt) | **toppled** (729 mm, 1.44 rad) |
| 16 randomised hardware worlds | **17 / 17** | **0 / 17** |

The result is the *inverse* of the arm. On the bolted-down UR5e, open-loop dropped
94 mm and **only** feedback saved it. On the humanoid's braced legs, the arm's own
position servo is exactly what knocks it over — it commands the locked knees to
rotate and fights the contact holding the robot up — while the model's static
torque holds it through every perturbation. LitSim doesn't just test *whether* a
controller works; it tells you *which controller to write*.

**Honest scope:** a static posture controller holds gravity, not an unmodelled
lateral *push* — the example ends by pushing the standing robot with 100 N and
showing the base overfall. Rejecting a push needs an active balance law (ankle
strategy / MPC / RL): the next project, parked here deliberately.

## Install & run

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python g1_stand_s2r.py                 # add --worlds 32 for more samples
```

Headless (no display): prefix with `MUJOCO_GL=egl`.

## Files

- `g1_stand_s2r.py` — the whole experiment; prints both controllers over 16 worlds
  plus the push test.

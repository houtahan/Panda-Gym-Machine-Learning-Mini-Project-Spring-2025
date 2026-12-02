# Reinforcement Learning Mini-Project: Panda-Gym

A Machine Learning course mini-project (Spring 2025) exploring continuous-control reinforcement learning with a simulated Franka Panda robotic arm using **Panda-Gym**, **PyBullet**, **Gymnasium**, and **Stable-Baselines3**.

The project explores the `PandaReach-v3` task and trains a Deep Deterministic Policy Gradient (DDPG) agent for reaching. It then extends the experiment to `PandaPush-v3`, where the robot must interact with an object and push it toward a target.

## Project Overview

The work is organized around three main tasks from the course assignment:

1. **Explore PandaReach-v3:** initialize the environment, apply random actions, inspect the robot's behavior, and render frames.
2. **Train a DDPG agent:** train an agent on PandaReach-v3, save and reload the model, and visualize episode rewards and their 50-episode rolling average.
3. **Extend to PandaPush-v3:** train a new DDPG agent from scratch in the pushing environment and compare its training rewards with PandaReach-v3.

The notebook also includes a small visualization workflow that converts rendered frames into an animation.

## Environments and Algorithm

- **Simulation:** Panda-Gym / PyBullet
- **Environment API:** Gymnasium
- **RL algorithm:** Deep Deterministic Policy Gradient (DDPG)
- **Implementation:** Stable-Baselines3
- **Policy:** `MultiInputPolicy`
- **Reward configuration:** dense rewards in both environments
- **Exploration:** Gaussian action noise (`NormalActionNoise`)

### Recorded Training Configuration

| Setting | PandaReach-v3 | PandaPush-v3 |
|---|---:|---:|
| Training timesteps | 10,000 | 40,000 |
| Action-noise standard deviation | 0.1 | 0.2 |
| Learning rate | Stable-Baselines3 default | 0.001 |
| Replay buffer size | Stable-Baselines3 default | 1,000,000 |
| Batch size | Stable-Baselines3 default | 256 |
| Tau | Stable-Baselines3 default | 0.005 |

The values above describe the configuration in the submitted notebook. The Push experiment uses a larger exploration-noise standard deviation and explicitly sets additional DDPG hyperparameters.

## Results Summary

The notebook records episode rewards using the Stable-Baselines3 `Monitor` wrapper and plots both raw rewards and a 50-episode rolling average.

- **PandaReach-v3:** the recorded reward curve improves quickly; its smoothed reward approaches zero and becomes comparatively stable.
- **PandaPush-v3:** the recorded rewards are more variable and do not reach a sustained stable plateau comparable to PandaReach-v3.

These observations describe the training runs included in this project. They should not be interpreted as results from a separate, independent evaluation protocol. The two environments were also trained for different numbers of timesteps.

## Repository Contents

```text
Panda-Gym-RL-Mini-Project-Spring-2025

 - README.md
 
 - RL-Mini-Project.pdf (Project Document)
 
 - RL-Mini-Project.ipynb

 - RL-Mini-Project-Report.pdf
```

## Setup

Create and activate a Python environment, then install the project dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install panda-gym gymnasium "stable-baselines3[extra]" numpngw matplotlib notebook
```

> Note: The original project did not include a pinned dependency file. Package versions and simulator behavior may differ across Python environments.

## Running the Notebook

From the repository root, launch Jupyter:

```bash
jupyter notebook
```

Open:

```text
ML-Mini-Project.ipynb
```

Run the cells in order. The notebook first explores PandaReach-v3 with random actions, then trains the DDPG agents and generates the reward plots.

The training cells save model files locally using the names `ddpg_panda_reach` and `ddpg_panda_push` (Stable-Baselines3 adds the `.zip` extension). These trained model archives and the generated log directories are not included in this repository; they are created when the corresponding notebook cells are executed.

## Scope and Limitations

- The submitted implementation covers environment exploration and DDPG training for PandaReach-v3 and PandaPush-v3.
- The bonus task in the assignment asks for a dedicated success-rate analysis. The submitted notebook does not include a standalone success-rate plot or a separate evaluation loop, so this bonus task is not presented as completed.
- The reward plots are based on training logs. No multi-seed experiment, controlled hyperparameter ablation, or independent post-training evaluation is included.
- Exact results may vary between runs because random seeds and package versions are not pinned.

## Academic Information

- **Course:** Machine Learning
- **Project:** Reinforcement Learning Mini-Project
- **Semester:** Spring 2025
- **Main algorithm:** DDPG
- **Simulation environment:** Panda-Gym

---

This repository documents the original academic mini-project and its submitted experiments. It does not claim that the training results constitute a benchmark or a validated real-world robotic controller.

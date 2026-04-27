# Deep Q-Learning — CartPole

> 📚 Academic project · ITMO University · Reinforcement Learning course

Implementation of the Deep Q-Network (DQN) algorithm from scratch to solve the CartPole-v0 environment from OpenAI Gym.

---

## Overview

Built a DQN agent in PyTorch that learns to balance a pole on a cart through trial and error, using experience replay and a target network for stable training.

## What was done

- Implemented a two-layer fully connected Q-network
- Added epsilon-greedy exploration with ε = 0.7
- Experience replay buffer with capacity 20,000 and batch sampling
- Target network with periodic hard updates (every 100 steps)
- Trained for 400 episodes after filling the replay buffer

## Results

| Metric | Value |
|---|---|
| **Environment** | CartPole-v0 |
| **Solved** | ✅ Yes |
| **Criterion** | Avg reward ≥ 195 over last 100 episodes |
| **Training episodes** | 400 |
| **Final avg reward** | **≥ 195** (environment solved) |

The agent successfully learns to balance the pole indefinitely, reaching the maximum episode length consistently after training.

## Key hyperparameters

| Parameter | Value |
|---|---|
| Batch size | 128 |
| Learning rate | 0.0001 |
| Discount factor (γ) | 0.90 |
| Epsilon (ε) | 0.7 |
| Replay buffer size | 20,000 |
| Target network update freq | 100 steps |

## Tech

PyTorch, NumPy, OpenAI Gym (CartPole-v0)

## Notebook

[`Deep-Q-Learning_2025.ipynb`](Deep-Q-Learning_2025.ipynb)

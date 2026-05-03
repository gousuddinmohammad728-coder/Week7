# Week 7: Planning and Learning Integration (Dyna-Q & Dyna-Q+)

## Overview
This project implements **Dyna-Q** and **Dyna-Q+**, integrating model-free and model-based reinforcement learning. The goal is to demonstrate how planning improves learning efficiency and how exploration bonuses help in changing environments.

The implementation is based on:
- Sutton & Barto (2018), Chapter 8
- Dyna architecture (learning + planning integration)

---

## Features
- Dyna-Q implementation (Q-learning + planning)
- Dyna-Q+ with exploration bonus
- Model learning using dictionary: (state, action) → (next_state, reward)
- Dynamic environment change after 1000 steps
- Comparison of planning steps: n = 0, 5, 10, 50
- Performance evaluation using:
  - Reward per episode
  - Steps per episode
  - Sample efficiency (cumulative steps)
  - Convergence analysis

---

## Project Structure

week7_dyna_q_planning_learning.py
README.md
requirements.txt


---

## Installation
1. Clone the repository or download files
2. Install dependencies:

pip install -r requirements.txt


---

## How to Run

python week7_dyna_q_planning_learning.py
or
open in notebook and run all the cells

---

## Algorithms Implemented

### Dyna-Q
Combines:
1. Direct RL (Q-learning from real experience)
2. Model learning (store transitions)
3. Planning (simulate experience from model)

### Dyna-Q+
Extends Dyna-Q by adding an exploration bonus:

bonus = kappa * sqrt(time_since_last_visit)

Encourages revisiting rarely explored state-action pairs.

---

## Experiments

### Planning Comparison
- n = 0 (pure Q-learning)
- n = 5
- n = 10
- n = 50

### Observations
- Increasing planning steps improves convergence speed
- Dyna-Q is more sample efficient than Q-learning
- Dyna-Q+ adapts better in changing environments

---

## Environment Change
After 1000 steps:
- Reward is modified to simulate a non-stationary environment
- Used to evaluate adaptability of Dyna-Q vs Dyna-Q+

---

## Results
The following metrics are visualized:
- Reward per episode
- Steps per episode
- Sample efficiency (cumulative steps)

---

## Key Insights
- Planning significantly reduces real environment interactions
- Model-based methods improve sample efficiency
- Exploration bonus helps handle environment changes
- Trade-off: more planning increases computation cost

---
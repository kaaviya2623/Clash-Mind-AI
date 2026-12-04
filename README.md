# Clash-Mind-AI
 Self-learning Clash Royale AI using Deep Learning, Behavioral Cloning, and PPO Reinforcement Learning with Python and PyTorch.
# 🏰 ClashMind AI – The Self-Learning Royale Agent

### Don't script the strategy. Train the intelligence.

## 📌 Project Overview

ClashMind AI is a Deep Reinforcement Learning project designed to develop an intelligent agent that learns strategic decision-making in a simplified Clash Royale-style battle simulator.

Instead of relying on hard-coded strategies, the agent learns through experience, evaluates battlefield conditions, selects cards, manages elixir, and makes tactical deployment decisions.

The project combines **Behavioral Cloning (BC)** and **Proximal Policy Optimization (PPO)** to create a self-learning AI agent.

## 🎯 Objectives

- Develop a custom two-lane battle simulator.
- Build a neural network from randomly initialized weights.
- Train an AI agent using behavioral examples.
- Implement PPO reinforcement learning.
- Improve strategic decisions through repeated simulated battles.
- Evaluate performance against random and tactical opponents.
- Develop an interactive dashboard for visualizing AI decisions.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep Learning framework |
| NumPy | Numerical computation |
| Matplotlib | Training visualization |
| Streamlit | Interactive dashboard |
| PPO | Reinforcement Learning algorithm |
| Behavioral Cloning | Initial policy training |

## 🧠 System Architecture

The project follows a closed-loop learning architecture:

1. **Battle Simulator:** Simulates towers, troops, lanes and elixir.
2. **State Encoder:** Converts battlefield information into numerical features and spatial grids.
3. **Actor-Critic Network:** Processes the state and predicts actions and value estimates.
4. **Action Selection:** Chooses a card and a legal deployment location.
5. **Reward System:** Evaluates decisions based on battle outcomes.
6. **PPO Update:** Improves the policy using collected experience.

## ⚔️ Game Environment

The custom simulator includes:

- Two battle lanes.
- River and bridges.
- Tower health.
- Elixir management (0–10).
- Eight-card deck concept.
- Troop positions and health.
- Card selection and deployment.

The initial action space consists of six card choices or WAIT, together with a legal deployment cell.

## 🤖 AI Training Methodology

### Stage 1: Behavioral Cloning

- Generate tactical training scenarios.
- Create teacher actions.
- Train the network to imitate strategic examples.
- Learn card selection and placement patterns.

### Stage 2: PPO Reinforcement Learning

- Collect state, action and reward information.
- Update Actor and Critic networks.
- Train against random and tactical opponents.
- Improve decisions through repeated battles.

### Neural Network Architecture

- Input: Encoded battlefield state.
- Hidden layers: 2 × 128 neurons.
- Activation: ReLU.
- Output: Action policy and value estimation.
- Framework: PyTorch.

## 🏆 Reward System

The AI receives rewards based on its decisions:

| Event | Reward |
|---|---|
| Enemy tower damage | Positive |
| Own tower damage | Negative |
| Winning a battle | Positive |
| Losing a battle | Negative |
| Efficient elixir trades | Positive |
| Wasted elixir | Negative |
| Invalid actions | Negative |

## 📊 Performance Evaluation

The project evaluates learning through:

- Win rate.
- Tower damage.
- Elixir efficiency.
- Invalid-action rate.
- Inference latency.

Planned experiments include:

1. Random agent vs untrained network.
2. Scripted baseline vs cloned policy.
3. Cloning-only vs Behavioral Cloning + PPO.

Evaluation uses fixed random seeds and held-out scenarios to make comparisons reproducible.

## 🖥️ Interactive Dashboard

The planned Streamlit dashboard, called the ClashMind Control Room, includes:

- Live battle arena.
- Troop markers and placement zones.
- Card selection probabilities.
- Placement heatmaps.
- Decision replay.
- Reward and win-rate charts.
- Model confidence.
- Inference latency and model checkpoint information.

## ⏱️ 24-Hour Hackathon Development Plan

| Time | Development |
|---|---|
| 0–5 Hours | Simulator development |
| 5–9 Hours | Dataset and model |
| 9–15 Hours | Behavioral Cloning and PPO training |
| 15–20 Hours | Evaluation and dashboard |
| 20–24 Hours | Integration and final demonstration |

## 📁 Expected Project Structure

```text
ClashMind-AI/
│
├── simulator/
│   ├── environment.py
│   └── battlefield.py
│
├── agent/
│   ├── actor_critic.py
│   ├── behavioral_cloning.py
│   └── ppo.py
│
├── training/
│   ├── train_bc.py
│   └── train_ppo.py
│
├── evaluation/
│   ├── evaluate.py
│   └── metrics.py
│
├── dashboard/
│   └── app.py
│
├── models/
├── results/
├── requirements.txt
└── README.md
```

*This is the proposed organization; files and trained checkpoints will be added during implementation.*

## 🚀 Expected Deliverables

- Runnable custom battle simulator.
- Reproducible AI training pipeline.
- Trained model checkpoint.
- Training performance graphs.
- Baseline comparison results.
- Interactive Streamlit dashboard.
- Decision replay demonstration.

## 🔒 Responsible Development

ClashMind AI is designed to operate within its own custom simulator. It does not automate the official Clash Royale application or interact with live player accounts.

## 🔮 Future Enhancements

- More advanced troop interactions.
- Improved spatial state representation.
- Self-play training.
- Advanced reward optimization.
- Better tactical decision-making.
- More detailed battle visualization.

## 👨‍💻 Project Summary

ClashMind AI demonstrates how Deep Reinforcement Learning can be applied to strategic decision-making in a real-time strategy-inspired environment.

By combining Behavioral Cloning, PPO, and Actor-Critic neural networks, the project aims to develop an AI agent that learns from experience instead of following fixed rules.

**ClashMind AI – Don't script the strategy. Train the intelligence.**

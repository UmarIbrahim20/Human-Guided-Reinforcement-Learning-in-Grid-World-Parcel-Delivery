# Human-Guided Reinforcement Learning in Grid-World Parcel Delivery

**Dataset/Environment used:**  
A **4×4 Grid-World environment** simulating a parcel delivery task, where an agent must navigate from a warehouse to a home location while avoiding fixed obstacles.

---

## 📖 Project Overview
This project explores the integration of **human-guided learning methods** into a Q-learning agent for a **grid-world delivery task**.  
The agent starts at a warehouse, navigates through obstacles, and aims to reach the home (goal). Two guidance methods were implemented:  

- **Action Override** – human can directly correct the agent’s chosen action.  
- **Reward Shaping** – human modifies the reward signal (positive/negative feedback) to influence learning.  

Both methods were evaluated against standard Q-learning to assess their impact on **policy quality, learning efficiency, and convergence**.

---

## ⚙️ Methodology
- **Algorithm:** Q-learning (model-free RL)  
- **Grid Setup:**  
  - Start: `(3,0)` (Warehouse)  
  - Goal: `(0,3)` (Home)  
  - Obstacles: `(1,1)`, `(1,2)`, `(3,2)`  
- **Actions:** Up, Down, Left, Right  
- **Episodes:** 25 (max 15 steps per episode)  
- **Hyperparameters:**  
  - Learning rate (α): 0.4  
  - Discount factor (γ): 0.9  
  - Exploration rate (ϵ): 0.2  

- **Guidance Modes:**  
  - `"none"` → Standard Q-learning  
  - `"override"` → Human action override  
  - `"reward_shaping"` → Human modifies rewards  

---

## 📊 Results

### Training Summary
| Metric              | Action Override | Reward Shaping |
|---------------------|-----------------|----------------|
| Total Episodes      | 25              | 25             |
| Total Steps         | 150             | 207            |
| Avg Steps/Episode   | 6.00            | 8.28           |
| Total Reward        | 20.00           | 24.34          |
| Avg Reward/Episode  | 0.80            | 0.97           |
| Cumulative Reward   | 20.00           | 24.34          |

- **Action Override** → Faster convergence, fewer steps, but lower cumulative reward.  
- **Reward Shaping** → Richer exploration, higher cumulative reward, but slightly longer paths.  

---

## 🖼️ Visualizations

### Grid-World Setup
<img src="images/grid4x4.png" width="350">

### Learned Policy
<img src="images/action.png" width="300">

### Q-Value Heatmap
<img src="images/max_Q_value2.png" width="350">

### Learning Curve
<img src="images/learning_curve2.png" width="600">

### Reward per Episode
<img src="images/reward_per_episode.png" width="400">

---

## 📌 Key Insights
- **Override Method:** Best for **safety-critical** or time-constrained tasks due to immediate corrections.  
- **Reward Shaping:** Encourages exploration and long-term reward maximization.  
- **Hybrid approaches** (override for critical states + shaping otherwise) could yield even stronger results.  

---

## 🛠️ Implementation
- **Language:** Python 3  
- **Libraries:** NumPy, Matplotlib, Seaborn, Pickle, CSV  
- **Outputs:**  
  - `delivery_task_policy.pkl` → learned Q-table  
  - `delivery_task_metrics.csv` → episode metrics  
  - Visualizations → learning curves, heatmaps, policies  

---

## 📌 References
- Thomaz, A. L., & Breazeal, C. (2008). *Reinforcement learning with human feedback*. AAAI.  
- Kretzschmar, H., et al. (2016). *Interactive policy shaping for bipedal robots*. IROS.  
- Marchant, T., & Grochow, K. (2015). *Action correction from human feedback*. AAMAS.  

# Homework 2 
## Task 1
### Result
#### scenario_1
  expected: goal_1
  observed: goal_1
  trajectory: ((0, 0), (1, 0), (2, 0), (3, 0), (3, 1), (4, 1), (4, 2), (4, 3))
  actions: ('right', 'right', 'right', 'up', 'right', 'up', 'up')
  total_reward: 3.00
  start_q_values: (np.float64(1.219), np.float64(2.265), np.float64(1.219), np.float64(2.265))
#### scenario_2
  expected: goal_2
  observed: goal_2
  trajectory: ((0, 0), (1, 0), (2, 0), (3, 0), (4, 0))
  actions: ('right', 'right', 'right', 'right')
  total_reward: -3.00
  start_q_values: (np.float64(-4.996), np.float64(-3.057), np.float64(-4.996), np.float64(-4.329))
##### scenario_3
  expected: timeout
  observed: timeout
  trajectory: ((0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0), (0, 0))
  actions: ('left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left', 'left')
  total_reward: 20.00
  start_q_values: (np.float64(50.0), np.float64(50.0), np.float64(50.0), np.float64(50.0))
### An interesting detail
In scenario_3,truncation happens at the step 20,which leads to total_rewards being 20.But,q_table is refreshing for 5000 steps,when the Q reach the convergence:
r_t + γ max_{a'} Q(s_{t+1}, a') − Q(s_t, a_t) = 0
This makes Q keep approaching the fixed point of this equation,so the rewards in Q is 50.

## Task 2
(Update: 2026-12-08) Today, I finished implementing the remaining code for Task 2. Compared to my previous work on nanoGPT, reinforcement learning feels noticeably more challenging in both theoretical depth and engineering detail. I also realized there is still a real gap between understanding the underlying math and translating it cleanly into code. Below are a few interesting details I thought about, jotted down as learning notes:
### 1
1.Architecture choice for the Actor and Critic networks: Here, only a multi-layer FFN-like structure is used. Connecting this to my previous exploration of Divisive Normalization, I think the effectiveness of this architecture on the task is dictated by the underlying Markov assumption. Since the theory assumes the Markov property, attention across tokens along the temporal ($T$) dimension becomes much less important; what really matters is fitting nonlinear representations along the feature dimension to predict the next action or state.
### 2
2.PPO-Clip's "one-way brake" logic: The code design behind the clipped surrogate objective is remarkably clever.
### 3
3.Composition of the final loss: The way the loss terms are combined is elegantly designed—policy_loss pushes the policy toward actions with higher rewards; value_loss updates the critic network in sync; subtracting the distribution's entropy keeps the policy from becoming overly sharp and preserves room for exploration; and adding a KL divergence penalty acts like a smoother version of clipping, keeping the post-trained model from drifting too far from the pre-trained reference policy and preventing reward hacking.
## Task 3
To be continued
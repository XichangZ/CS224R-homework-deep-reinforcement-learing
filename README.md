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
To be continued
## Task 3
To be continued
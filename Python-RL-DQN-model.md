![RL model demo](https://github.com/user-attachments/assets/0261693c-c633-4c83-b4fa-62a3367f620d)

🔹 Overview

So, this system implements a Deep Reinforcement Learning agent that learns too by:

Receiving state + reward data via sockets (TCP)
Deciding actions using a neural network (DQN)
Learning from experience using Prioritized Experience Replay (PER)
Logging training progress and saving models

this is the following model learning loop through episodes

Learning Loop
1)Receive state from game
2)Choose action (ε-greedy)
3)Send action back
4)Store experience
5)Sample past experiences
6)Train model

[Game] → state → [Agent]
[Agent] → action → [Game]
[Game] → reward → [Agent]

+--------+       state        +--------+
| Game   | --------------->   | Agent  |
|        |                    | (DQN)  |
|        | <---------------   |        |
+--------+      action        +--------+
        ↑
        | reward
        |

STATE--->ACTION--->REWARD-->NEW STATE

It uses TCP sockets to send JSON packets of variables of obstacle distance and player speed

aside from this the file also has CSV logging to see model performance after training 

IMPORTANT: this model hadnt learnt the patterns such as lane discipline and obstacle avoidance (requires 100000+ episodes) of training to get a hold of generalized patterns


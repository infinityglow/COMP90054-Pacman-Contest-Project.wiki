# Evolution of the approach

The following line graph shows the trend of rankings of our agent(alpha), staff_team_medium and staff_team_top. We have highlighted six major version changes on this chart. The perforomance of our first version was not as expected so we aborted it even without test submitting it. We can see from the graph that our second version ranked between the staff_team_medium and staff_team_top, and after changing to version 3 we began to rank above the staff_team_top, but our ranking fluctuated a lot at this version. By applying version 4, our agent's performance didn't improve much comparing to the version 3. However, after version 5 we began to rank well above the staff_team_top and our rankings have stabilized at around the top 15% since we applied our last version.


![ranking](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ranking.jpg)

|   Version |  Evolution | Ranking ( Alpha / StaffTop / # Teams) | Percentile |
|-----------------|-----------------|-----------------|-----------------|
| V1 | A-star attack with feature-weight defense | - | - |
| V2 | MCTS attack with BFS defense| 15/8/37 | 40.54% |
| V3 | Rule-based decision tree with A-star | 13/29/76  | 17.11% |
| V4 | Defensive strategy improvement | 22/46/83 | 26.51% |
| V5 | Attack point change for offensive agent| 22/66/86 | 25.58% |
| V6 | Offensive strategy improvement | 14/42/87 | 16.09% |

----
## V1. A-star attack with feature-weight defense

During our initial development of the Pacman Agent, we followed the sample solution provided in the baselineTeam.py. We wrote an offensive agent using the A-Star heuristic search and a defensive agent using the feature-weight method.

### Offensive Agent - Astar search
The design of this agent is to use the a-star search method to find the optimal path for the goal states, namely to reach the food. The intuition for this design is to find the optimal path for the offensive agent to eat as many foods as possible in the less amount of time. 

Our first attempt is to try to set our goal state to finish eating all but 2 of the food, inspired by our first assignment. However, even if we put aside the problems like dodging opponents in this game, this goal state is not computationally acceptable within the 1-second restriction. After some experiments, we found that setting the goal state of eating 2 of the closest food would be feasible for the time restriction. The calculation is updated every step for the agent and the path would change is the current circumstance leads to a different path.

![Demo 1](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/astarfood.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| Simply and intuitive | Cannot dodge opponents  |
| Easy to compute   | Goal of this search is arbitrary |


### Defensive Agent - Feature-weight 
The design of this defensive agent is to use the features and weights method like the method using by the baselineTeam to evaluate and choose a best action for the agent. The intuition of this design comes from the baselineTeam and we improve the method by designing more customized feature-weight pairs (altogher 11 pairs, such as `eat invader`, `protect capsule`, `protect food`, `avoid STOP action` and so on, for details please check the file of `myTeam.py` defensive part).

The below demo is a good illustration of our first version feature-weight defensive agent(the orange one). It's obvious that the agent lack the ability to efficiently spot the invader. Because when there is no invader is observable, protecting capsule has a relatively higher weight so the agent kept moving around the capsule and couldn't find the invader even it was engorging our food.

![Demo 2](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/version1-def.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| easy to implement | lack the ability to spot invader |
| easy to interpretate| balance weights of features is not trivial|


----
## V2. MCTS attack with BFS defense

### Offensive Agent - MCTS

To design such an agent that it can eat food as effectively as possible, while the same time escape the chasing of the enemy ghost, we decided to apply Monte-Carlo tree search(MCTS) algorithm to our offensive agent. 

The key idea of MCTS is to build a Monte-Carlo tree and we choose an action based on the q-value stored in each MCT node.  Each node’s q-value is calculated by simulation and updated by backpropagation. The detailed implementation is presented in [Section 2.2](https://github.com/COMP90054-classroom/contest-alpha/blob/master/wiki-template/AI-Method-2.md).

We evaluate the performance of MCTS based on the following 4 criteria:

- Eat invaded pacman: The following animation shows how our agent equipped with MCTS technique senses the neighbouring pacman and then eats it. 

![eat-pacman](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/mcts-eat-pacman.gif)

- Eat food: Since the reward of eating a food dot is much higher than living reward, our agent will be attracted by a region with multiple food dots.

![eat-food](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/mcts-eat-food.gif)

- Escape enemy ghost: To avoid the enemy agent, we set the reward of bumping into a non-scared enemy as a large negative number, so that our agent can keep away from it. Meanwhile, we set the reward of eating capsule as a large positive number, thus the agent will eat capsule to relieve its dangerous situation. The following GIF animation shows the process.

![escape](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/mcts-escape.gif)

- Repeated action avoidance: However, when the reward is sparse, i.e., there are no rewards for food, capsule and ghost, the agent will take repeated action as shown in the following.

![repeating](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/mcts-repeat.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| easy to compute | not applicable to sparse reward map |
| one agent can both attack and defend| randomness is harmful for some critical move|

### Defensive Agent - BFS

The design of this defensive agent is to use `BFS` algorithm by combining with intelligently setting goal positions to choose best actions for our defensive agent. We set our goal positions according to current gameState, for example, if the invader is observable, we will set the invader's position as our defensive agent's goal position. There are also several other circumstances which are expressed thoroughly in the `AI-Method-3` and `Design-Choices` sections, please refer to those two sections if you are interested in the details. 

The demo below shows part of the implemention of our BFS method, when our defensive agent(the orange one) noticed there is an invader, it firstly set it's goal position as a random densive food position, and when it then noticed there was food eaten by the invader, it immediately changed it's goal position to the eaten food position. During our defensive agent approaching the goal position, when it was close enough to observe the invader, it changed it's goal to the invader's position. And for each step, our agent followed the action returned by using BFS method.

![Demo 3](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/version2-def.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| easy to implement| may need more than 1 second(time threshold for each action) to finish the search process |
| can always find the optimal path to attack invader|All of the connected vertices have to be stored in memory, so it consumes large memory space|

----
## V3. Rule-based decision tree with A-star

In our previous version, we observed that even though MCTS performed well in many situations, sometimes it would also return an unreasonable action, some of them are fatal to our agent, in particular when an ememy ghost is chasing our pacman agent. Thus, our team negotiated to let agent take deterministic strategy based on different situations.

Also Note that our agent would only return to its home and collect points from the foods when all but 2 of the foods have been eaten. In our third iteration, we would like our agent to go home using an optimal path when it carries a certain number of foods. We decided to implement the A-star search for this problem.

The intuition of this design is that we can use the A-star method to find the optimal path for our offensive agent to go back to its side with the goal being the agent safely return to any positions on the borderline. The heuristic of this search is the maze distance from the agent's position to the closest point on the borderline.

In addition to following the path returned by the heuristic search, the agent is also able to dodge opponent along the way and change path when another optimal path is found.

![Demo 5](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/astarhome.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| goal of this search is clear | the choice of food carrying threshold is arbitrary|
| can dodge opponents | the occasion of choosing is action is not optimised yet |


----
## V4. Defensive strategy improvement

In order to solve the timeout problem of the BFS method, we add a new strategy `maze search` to give us the best next action for the defensive agent. We noticed that when the layout of the game is complex there are chances that the BFS algorithm couldn't finish within our time threshold(1 second). Under this circumstance, if we keep using the BFS method by cutting the search precess when it reaches the time limit, we get an unoptimal action list which could lead to an arbitrary path getting away from our goal position. The method of `maze search` is that we first compute the maze distance between our agent's current position and the goal position, and then we choose the next action which can make our maze distance to the goal position shorter. This method guarantees we are approaching the goal position, however, it can not guarantee we always choose the optimal action.

For implementation, when we face the overtime problem, we immediatly change our defensive method from BFS to `maze search`. However, when we could finish BFS process within the time threshold, we will always choose using the `BFS` method.

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| can return the action within time threshold(1 second) |not always return the optimal action  |


----
## V5. Attack point change for offensive agent

One of the most critical reasons that enables our agent eating food is cross from home boarder to enemy boarder. If there is a sentinel(enemy ghost) wandering along the boarder, our agent will be stuck into our home boarder region and do some repeated action(e.g. going upwards and downward back and forth). To solve this problem, we count the number of wandering in the home boarder and check if our agent is taking repetitive action. If the number of wandering action exceeds the predefined threshold or the agent is taking repetitive action, the agent will select another valid attack point to cross the boarder. To reach this point, we implemented BFS algorithm which restricts the search area into our home territory so that our agent will never cross the boarder before reaching the alternative attack point.

![https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/change-attack-point.gif)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| avoid repeated action | it is a waste of time to detour to another attack point|

----
## V6. Offensive strategy improvement

In our final update of the solution, we aimed to optimise our strategy for choosing actions when the offensive agent is attacking (eating foods in the opponent's territory). This time, we implemented a decision tree strategy to determine how we choose our actions based on several criteria, such as whether the opponent is defending or whether the opponent is tracing our agent, just to name a few. The complete decision strategy is showed in the flow chart below.

![Demo 10](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ChooseActionStrategy.jpg)

#### Strategy summary

| Pros | Cons |
|-----------------|-----------------|
| thoughtful strategy is better than only using food carrying threshold | strategy may not be optimal |


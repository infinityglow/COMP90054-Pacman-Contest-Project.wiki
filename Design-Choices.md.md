# Design Choices

In our solution, two types of agents are designed for two purposes.
The offensive agent is responsible for attack while the defensive agent is responsible
detecting invaders from the other side. 


## General Comments

During our brainstorming phase, we have the debate of whether to write a general purpose Pacman agent, meaning both agents to perform both attack and defense, or two goal specific agents reponsible for different tasks. We end up picking the latter method as our final solution, and the pros and cons of our solution are discussed as follow:

|   Pros |   Cons |
|-----------------|:-------------|
| Simpler logic when determining what action to pick at each state |Rigid choice of action in tricky situation   |
| More detail strategy for each task     | Might not be effective when opponents use general agents           |


## Offense

### Eat Food

When our agent is in the home territory or not in danger, i.e., there is no enemy non-scared ghost nearby, the agent will find a path leading to the closest food dot in the enemy territory repetitively, until the number of remaining food is less than 2, or it is time to execute go home action. We created a method is called `eatFoodAction` to implement this function.

![eat food](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/eat-food.gif)

### Turn Back from Corridor

When the offensive agent is in the corridor position, it is susceptible to be eaten by a ghost, since if the agent does not turn back from the corridor in time, there is no positions to be escaped. Thus, we designed a function `hasToTurnBack` that determines whether the agent needs to leave the corridor now. Specifically, each time the agent enters into the corridor, we record the safe position into a class variable `self.safePos` that can guide the agent back to the safe place. If there are no food dots in this corridor or a ghost is reaching to the safe position, the agent will turn back and then execute function `turnBackAction`. After the agent is back to the safe place, we erase global information `self.safePos`. 

![turn back](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/turn-back.gif)

### Escape

When a non-scared ghost is very close to our offensive agent, say, 5 steps or closer, the agent will take `escapeAction` that keeps away from the ghost, and never enters into a corridor. In addition, if there exists some candidate escaped positions that head to the capsule(even in the corridor), our offensive agent will take that action in order to get rid of the dangerous situation. If no capsules available, instead of going back home when being chased, the offensive agent will be attracted to eat those food not into the corridor, so that we can carry more food before returning to our base.  

![escape](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/escape.gif)

### Change Attack Point

When the offensive agent is about to cross the boarder, it is likely that an enemy ghost is defending along the enemy boarder, thus our agent may be blocked in this attack point. To mitigate, we use a function `isAttack` to determine whether there is a ghost in boarder area. If it is, we will execute `wanderAction` to let our agent wander off in our territory and increment counter `self.numWander` by 1. Furthermore, if the condition `self.numWander >= 2` or repeated actions(determined by `self.isRepeatingHome`) is met, the agent will find a path to another attack point, and we implement this in `changeAttackPointAction`.

![change attack point](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/change-attack-point.gif)

### Go Home

#### Normal Case

In normal case, when the number of carrying food exceeds the pre-defined threshold, the agent will execute `getGoHomeAction` that finds the closet home point in the home territory and set it as a goal.

![go home normal](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/go-home-normal.gif)

#### In Danger Case

Under such circumstance that our agent is being chased by enemy non-scared ghost, it always keeps away from the enemy and is never stuck into corridor position. Apart from that, we implemented a function `escapeAndGoHomeAction` in which the agent will escape from ghost's chasing and return back to home simultaneously. In other words, the agent will detour to find another home point to go home. Note that in the following animation, when agent is being chased, it will find a closest capsule(if it is available) in the layout as the primary goal and then change the home point along the way.

![go home escape](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/go-home-escape.gif)

## Defense

### No invader

When there is no invader, i.e., there is no enemy in our own territory, the objective of our defensive agent is to spot the enemy in time when it invades our territory. Under this circumstance, we hope our defensive agent to wander on the border between our and the opposite's territory. So we set the goal position of our defensive agent as a random attack point. `Attack points` are a set of no wall positions at the border of our territory and the opposite's territory, which are shown below in the picture covered with green background color for illustration. 

![AttackPoints](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/AttackPoints.png)

When our defensive agent reaches the current goal attack point, then its' goal position will change randomly to another attack point. Need to be mentioned that, we use BFS search algorithm to find the optimal path from our defensive current position to the goal position, and we use the whole path returned from the BFS search algorithm until the agent arrives at it's goal position. For example, the gif shown below illustrates the goal position of our defensive agent(the orange agent) using the white square, whenever the agent reaches it's current goal position, it will randomly chose another `attack point` as next goal position when there's `no invader`.

![ToAttackPoint](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ToAttackPoint.gif)


### Has invader
#### Case 1: Invader is observable

When the invader is observable, the objective of our defensive agent is to capture the invader as soon as possible, so in such case, we set the goal position of our defensive agent as the invader's current position. We still use the BFS search algorithm to find the optimal path from our agent's current position to the invader's position. However, here instead of using the whole path returned from the BFS search algorithm, we just use the first action each time, and change goal position after each action to the invaders' new position. The gif shown below is an example of how our defensive agent(the orange one) changing goal position at each step so that it can follow the invader tightly.

![ToObservablePacmanPosition](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ToObservablePacmanPosition.gif)

#### Case 2: Invader is not observable and no food was eaten

When we notice that there is an invader, but we can't observe it and the invader has not yet eaten any food. In order to spot the invader as soon as possible, we set our defensive agent's goal position as a random `dense food position` because there are high chances that the invader will head to the position with more foods in our territory. Dense food positions are a set of positions which have more foods around it (within 3 * 3 Manhattan distance). To illustrate, the gif below shows that when our defensive agent(the orange one) noticed that there was an invader, it immediately changed it's goal position to the dense food position (the white square on the left part of our territory with 3 foods around it). However, before it reached it's goal dense food position, it noticed the invader has eaten one of our foods, so it again immediately changed it's goal position to the eaten food position which we will express in detail in the coming case.

![ToDenseFoodPosition](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ToDenseFoodPosition.gif)

#### Case 3: Invader is not observable and there was food eaten

Though the invader is not observable at the current step, we can deduce whether our foods are eaten by checking the change of our foodlist at each step. Once we notice that one of our foods is eaten, we set our goal position as the `eaten food position`, and using the BFS search algorithm to find the optimal path to it. Need to be mentioned that, during the process of heading to the current goal position(eaten food position), if there's new food was eaten, we would change our defensive agent's goal position to the new eaten food position, and when our position is close enough to observe the invader, our goal position will immediately change to the invader's position. The gif shown below is a good illustration of this case.

![ToEatenFoodPosition](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/ToEatenFoodPosition.gif)

### I am scared (capsule was eaten by invader)

When I am scared, i.e., the enemy has eaten the capsule, I couldn't be too close to the invader cause I can be eaten by it. However, I don't want to be too far away with the invader as well such that I could capture the enemy when I am back to the normal defensive agent. In order to achieve this objective, we separate our defensive agent's action into two phases. During the first phase, when the invader is not observable, I just treat myself as not being scared, execute all actions as normal so that to observe the invader as soon as possible. While during the second phase, when I am close enough to the invader and I can observe it, I will use the `features and weights` method just like the `baselineTeam` uses to choose my best action. Here I chose 11 features altogether which I will not express in detail here(you can refer to myTeam.py for detail if you are intrested), intuitively, I put the weight of getting too close to the enemy(within 2 maze distance) to the largest orders of magnitude and set the weight of getting close to the enemy(not too close, keep 2 maze distance away) as the second largest orders of magnitude. So that our scared defensive agent can keep following the enemy but not too close to it. For illustration, please see the gif shown below.

![IamScared](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/IamScared.gif)

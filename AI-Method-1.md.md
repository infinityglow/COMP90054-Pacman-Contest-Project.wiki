# AI Method 1 - A-Star Search

![Demo 1](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/astarhome.gif)

# Table of Contents
- [Governing Strategy Tree](#governing-strategy-tree)
  * [Motivation](#motivation)
  * [Application](#application)
  * [Trade-offs](#trade-offs)     
     - [Advantages](#advantages)
     - [Disadvantages](#disadvantages)
  * [Future improvements](#future-improvements)

## Governing Strategy Tree  

### Motivation  
In our Pacman solution, we divided our strategy as the following three parts: Attack, Return, and Defense. 
In the Attack and Defense strategy, our Pacman agent has to deal with situations where the goal of the agent 
is constantly changing base on the circumstance. However, in the Return strategy, the only goal for Pacman 
agent is to return to the border of its team. The situation presents the idea of using search to help our 
Pacman agent to find the optimal path home. We therefore decided to use A-star heuristic search to achieve this.

[Back to top](#table-of-contents)

### Application  
The A-star heuristic search method implemented in our strategy comes from the algorithm presented in the lecture
note from week 2. The method is an A-star with duplicate detection and re-opening method. 

```python
  def aStarSearch(self, heuristic, gameState):

    startTime = time.time()
    startState = (gameState.getAgentPosition(self.index))

    startNode = (startState, [], 0)  # position + sequence of actions + g(s)
    fringe = util.PriorityQueue()
    fringe.push(startNode, 0)
    visited = set()
    bestG = {}  # check is there a less cost to get each state

    while fringe.isEmpty() == False:
      node = fringe.pop()
      currentState, actions, cost = node[0], node[1], node[2]

      if currentState not in visited or cost < bestG[currentState]:
        visited.add(currentState)
        bestG[currentState] = cost

        if self.isGoalState(currentState) or time.time() - startTime > 0.5:
          return actions

        for successor in self.getSearchSuccessors(gameState, currentState):
          info = {}
          newHeuristicValue = cost + 1 + heuristic(successor[0], gameState, info)
          newNode = (successor[0], actions + [successor[1]], cost + 1)
          fringe.update(newNode, newHeuristicValue)
```
We tried several heuristic functions for the search algorithm to find the best path home. 
In our initial version of the A-star return strategy, we used a greedy method where the heuristic of each of the 
position is the summation of the distances to the closest border points for all the points on the border line. 
That does not work well as the agent would sometimes go the the very bottom or top of the map when the closest border point
to the agent is near the bottom of the top. 

At the end, the heuristic function used in our final submission is the calculation of the maze distance from the agent's
position to the closest position at home, which is one of the points in the border line, instead of calculating the summation.

```python
  def goHomeHeuristic(self, state, gameState, info):
    pos = state
    min_dis = float('inf')
    for border in self.homeBoarder:
      dis = self.getMazeDistance(pos, border)
      if dis < min_dis:
        min_dis = dis
    heuristic = min_dis
    return heuristic
```

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
- A-star search is a straight forward solution for the problem (Return) we are solving. The use of heuristic can help
our find a path with some intuition provided by the overall Pacman game problem.  
- The implementation of A-star algorithm is simple and only requires one function for the algorithm. 
- The goal of the "Return" actions is clear, where all the agent need to do is to reach a certain set of states, i.e., 
to be at any of the positions of the home border line.

#### *Disadvantages*
- The heuristic we used may not be the best option for the problem and the heuristic we used is actually solving the problem. 
- Additional computation time is needed for calculating the heuristic function, which makes it a set back during 
our contest where only a total of 1 second of computation time is given for each agent per step.
- The execution of the A-star steps can only be implemented for the very first step (or probably two steps) since the 
states of the game change by the movement of the opponents as well and we have to make sure the move of our agent is safe.


[Back to top](#table-of-contents)

### Future improvements  
For future improvements, we would like to spend more time on exploring a better heuristic function. The comparison 
between different heuristic functions can be conducted to have a more clear guideline on which heuristic works better
in terms of competition performance.

[Back to top](#table-of-contents)

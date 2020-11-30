# AI Method 3 - Breadth First Search

![BFS](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/version2-def.gif)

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
Breadth first search(BFS) method is mainly used for our defensive agent. As an intelligent defensive agent, it always needs to find the optimal path to attack the invader when it can observe or deduce the invader's position. Though BFS is a blind search algorithm which only uses the basic ingredients for general search, it well matches our search environment for the denfensive agent. Because the defensive agent focuses moving within our own territory without worrying about being captured by enemies, we can treat the search environment as uniform cost. Compared with other search algorithms such as A-star and DFS, BFS is not only easier to implement but also can guarantee return the optimal solution within acceptible search time. So we choose BFS as our search algorithm for the defensive agent.


[Back to top](#table-of-contents)

### Application  

#### Basic BFS search algorithm

The BFS search algorithm was implemented by using the 'queue' data structure. And need to be mentioned that, for convenience, our BFS search algorithm combines the successor nodes generating process. By constraining the successor nodes within our own territory we can ensure our defensive agent not move to our opposite's territory.

```python
def BFSSearch(self, gameState, goalPos):
    '''
    BFS search, using to find optimal path
    '''
    start = time.time()
    from util import Queue
    queue = Queue()
    visited = set()
    actions = []
    queue.push((gameState, []))
    while not queue.isEmpty():
      currState, actions = queue.pop()
      legalactions = currState.getLegalActions(self.index)
      if time.time() - start > 0.6:
        self.time = 0.6
        if actions:
          return actions[0:3]
        else:
          return [random.choice(legalactions)]
      if currState.getAgentState(self.index).getPosition() == goalPos:
        self.time = 0
        return actions
      visited.add(currState)

      # generating successors (within my home territory)
      successors = []
      for action in legalactions:
        successor = self.getSuccessor(currState, action)
        # check whether my next possition is within my territory
        mypos = successor.getAgentState(self.index).getPosition()
        if self.red:
          if mypos[0] <= self.homeBorder[1]:
            successors.append((successor, [action]))
        elif not self.red:
          if mypos[0] >= self.homeBorder[0]:
            successors.append((successor, [action]))

      # expand nodes
      if successors:
        for successor, act in successors:
          if successor not in visited:
            queue.push((successor, actions + act))
    self.time = 0
    return actions
```

#### Choose goal position

In order to create a competitive defensive agent, we also need an effective goal choose function in addition to an efficient search algorithm. The logic of our goal choose function is as below:

- When invader is observable, return the invader's position.
- When there is invader but it is not observable:
    - case1: last observation(pregameState) I saw invader, return the invader's position
    - case2: there's food eaten by the invader, return the eaten food position
    - case3: didn't see invader and no food is eaten, choose a dense food point (a position with more foods aroud it compared to other positions)
- when there is no invader, return a random border/attack point(an available position at our border with the enemy's territory).

```python
def getDefenseGoalPos(self, gameState):
    mypos = gameState.getAgentState(self.index).getPosition()
    enemies = [gameState.getAgentState(i) for i in self.opponents]
    invaders = [a for a in enemies if a.isPacman]
    observeInvaders = [a for a in enemies if a.isPacman and a.getPosition() != None]
    observeInvadersPos = []
    if observeInvaders:
      observeInvadersPos = [a.getPosition() for a in observeInvaders]

    if len(observeInvadersPos) >= 1:
      return observeInvadersPos[0]
    else:  # len(observeInvadersPos) == 0
      if len(invaders) > 0:

        foodsPos = set(self.getFoodYouAreDefending(gameState).asList())
        pregameState = self.getPreviousObservation()
        observePreinvaders = []
        prefoodsPos = foodsPos
        if pregameState:
          preenemies = [pregameState.getAgentState(i) for i in self.opponents]
          observePreinvaders = [a for a in preenemies if a.isPacman and a.getPosition() != None]
          prefoodsPos = set(self.getFoodYouAreDefending(pregameState).asList())

        # finding the food which is eaten recently
        foodsPosDiff = prefoodsPos - foodsPos

        # case1: last observation(pregameState) I saw invader, return the invader's position
        if observePreinvaders:
          ghostPos = ()
          mindistoghost = 999
          for a in observePreinvaders:
            dis = self.getMazeDistance(mypos, a.getPosition())
            if dis < mindistoghost:
              mindistoghost = dis
              ghostPos = a.getPosition()
          return ghostPos

        # case2: there's food eaten by the invader, return the eaten food position
        elif foodsPosDiff:
          mindistofood = 999
          foodPos = ()
          for food in foodsPosDiff:
            dis = self.getMazeDistance(mypos, food)
            if dis < mindistofood:
              mindistofood = dis
              foodPos = food
          return foodPos

        # case3: didn't see ghost and no food is eaten, choose a dense food point
        else:
          self.specifyGlobalInfo(gameState)
          foodDensity = self.getFoodDensityYouAreDefending(gameState)
          if foodDensity:
            maxnum = max(foodDensity.values())
            bestFoodPos = []
            for pos, num in foodDensity.items():
              if num == maxnum and pos not in self.deadEndSet['home']:
                bestFoodPos.append(pos)
            if maxnum >= 3 and bestFoodPos:
              return random.choice(bestFoodPos)
            else:
              return random.choice(self.homeBorderWithoutCorner)
          else:
            return random.choice(self.homeBorderWithoutCorner)

      else:  # len(invaders) == 0
        return random.choice(self.homeBorderWithoutCorner)

```
[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  
- Guarantee finding the optimal solution when costs are uniform.
- Simple to implement.
- Less time complexity compared to DFS.
- It's flexible, can be applied to any search problem.

#### *Disadvantages*
- All of the connected vertices have to be stored in memory, so it consumes large memory space.
- It's a blind search algorithm, when the search space is large, it's search performance will be poor compared to other heuristic searches.

[Back to top](#table-of-contents)

### Future improvements  

Our pacman agent has 1 second time constraint for each action, however, under some circumstances, the BFS search couldn't finish within the time limit. In such cases, if we still use BFS search, we have to terminate the search halfway, which will lead to the returning solution not being optimal. In order to deal with this problem, we will try to implement the search method by using the maze distance directly, which means by comparing the maze distance between our defensive agent position and our goal position we will chose the action which can shorten our distance or at least keep our distance constant. Otherwise, we may also try to use features and weights method to determine our next best action for our defensive agent.

[Back to top](#table-of-contents)

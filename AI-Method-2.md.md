# AI Method 2 - Monte-Carlo Tree Search

![mcts](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/mcts.gif)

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

To create a competitive agent that can automatically find a path to eat food and doge enemy ghosts, our second idea is to implement a Monte-Carlo tree search algorithm, which was widely used in many reinforcement learning applications in the recent years. A well-designed Monte-Carlo tree search model can make a strategic move based on agent's environment. In addition, compared with Q-learning and its variants, which requires us either a large space to store q value for each state and action pair(basic Q-learning) or computational cost to extract features(deep Q-learning), MCTS is a better choice to handle large state space, while the same time lower the time complexity.

[Back to top](#table-of-contents)

### Application  

Monte-Carlo tree search is divided into 4 stages: selection, expansion, simulation and backpropagation, which is shown in the following figure.

![Overview of Monte-Carlo Tree Search](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/MCTS.png)

In the next few sub-sections, we will introduce the theoretical basis and implement it in Python for each stage.

#### preparation


One of the principal components that constructs a Monte-Carlo tree is node, which stores predecessor, successor, estimated value, and other useful information.  

```python
class Node(object):
  """
  A class that represents nodes in Monte Carlo Tree
  """
  def __init__(self, location):
    self.children = []
    self.parent = None
    self.action = None  # which action leads to this node
    self.value = 0  # q value
    self.reward = 0  # reward of a state
    self.num_visits = 0  # number of visits
    self.location = location  # state position
```

After that, we have a class `MCTS` and also build a reward map dictionary that takes as input x and y coordinate and output the corresponding real-value reward. Before doing that, we must assign each grid to a real-value reward, which is shown in the following block.

```python
# hyperparameters
blankHomeScore = -1  # living reward at home territory
blankEnemyScore = 1  # living reward at enemy territory
foodScore = 100  # reward for a single food dot
capsuleScore = 500  # reward for a capsule
ghostScore = -10000  # reward when there is a ghost
pacmanScore = 10000  # reward when there is a pacman
```

Then we implement class `MCTS` and function `getReward`.

```python
class MCTS(object):

  def __init__(self, gameState, index, rewardMap):
    self.gameState = gameState
    self.red = True if index in [0, 2] else False
    self.index = index
    self.rewardMap = rewardMap  # static reward map not including ghosts
    self.location = gameState.getAgentPosition(self.index)
    self.root = Node(self.location)
    self.closed = [self.root.location]  # the node we have visited before
    self.episode = 1000  # number of episode
    self.depth = 20  # maximum depth when doing simulation
    self.tree_depth = 0  # current tree depth, root node is 0
    self.tree_depth_thres = 5  # maximum tree depth
    self.epsilon = 0.1  # ϵ-greedy parameter
    self.gamma = 0.9  # discounted factor

  def getReward(self, gameState, myindex, pos):
    """
    This function returns a real-value reward including ghosts in some grids
    Parameters:
    ----------------
    gameState:
      current game state
    myindex: int
      agent index
    pos: tuple
      the coordinate of a position
    Returns:
    ----------------
    a real-value reward, which can be retrieved from `reward_dict` or manually
    assigned based on different conditions.
    """
    reward_dict = self.rewardMap  # reward map in SmartAgent.getRewardMap
    opponentIndices = [1, 3] if self.red else [0, 2]  # get opponent indices
    my_state = gameState.getAgentState(myindex)

    for enemy in opponentIndices:
      enemy_state = gameState.getAgentState(enemy)

      if enemy_state.getPosition():  # has enemies near by
        if pos == enemy_state.getPosition(): # `pos` overlaps with enemy position
          if enemy_state.isPacman:
            # if we are scared, return negated `pacmanScore`
            return pacmanScore if my_state.scaredTimer == 0 else -pacmanScore
          else:
            # if enemy ghost is scared, return 0
            return ghostScore if enemy_state.scaredTimer == 0 else 0

    return reward_dict[pos]
```

In the above code block, we adjust some rewards under circumstances(e.g. ghost of our team or opponent team has been scared) by negation or alteration. 

#### selection

For each episode, we start at the root node and select a child node based on epsilon-greedy strategy that chooses the one that has the maximum q-value with probability of 1 - ε and randomly choose a child with probability of ε. The process is performed recursively until we traverse the leaf node that has not been visited before.

The selection stage is implemented by two methods: one is `traverse` that finds the leaf node recursively and `epsilonGreedyPolicy` that selects a child node based on epsilon-greedy policy. 

```python
  def epsilonGreedyPolicy(self, parent):
    """
    Choose a successor node with the maximum q value of probability
    1 - ϵ, and randomly pick the rest of them with probability ϵ.
    """
    children = parent.children
    max_q = -float('inf'); best_child = None
    # find a child node with the maximum q value
    for child in children:
      if child.value >= max_q:
        max_q = child.value
        best_child = child

    # if only one child available, do not do epsilon greedy
    if len(children) == 1:
      return best_child

    # epsilon-greedy
    children_copy = children.copy()
    children_copy.remove(best_child)  # remove the best one

    if random.random() < self.epsilon:
      return random.choice(children)

    # for random policy
    # return random.choice(children)

    return best_child

  def traverse(self, root):
    """
    Find the leaf node recursively, until it is indeed a leaf node, or
    exceed the threshold tree depth. Otherwise, invoke `epsilonGreedyPolicy` to
    get child node.
    """
    if not root.children:
      return root
    if self.tree_depth >= self.tree_depth_thres:
      return root
    child = self.epsilonGreedyPolicy(root)
    self.tree_depth += 1
    return self.traverse(child)
```

Note that if we exceed the predefined threshold of tree depth, we select the current node for expansion and simulation.

#### expansion

After selecting an appropriate node, we expand all child nodes of the selected node according to the possible actions in that state. The following block is the implementation of expansion of MCTS.

```python
  def rollout(self, leaf):
    """
    Expand all possible nodes, add them into `self.closed` and randomly pick
    a node for simulation
    Parameters:
    ----------------
    leaf: Class Node
      leaf node for simulation
    """
    neighbours = getNeighbours(self.gameState, leaf.location)
    expanded_nodes = []
    for pos, action in neighbours.items():
      if pos not in self.closed:
        expanded_nodes.append(self.expand(pos, action, leaf))

    # no expanded node, do simulation from `leaf` node
    if not expanded_nodes:
      expanded_nodes.append(leaf)

    # select a node randomly for simulation
    node_sim = random.choice(expanded_nodes)
    reward = self.simulate(node_sim)  # future reward
    node_sim.value = node_sim.reward + self.gamma * reward
```

#### simulation

The simulation is done before we randomly pick one of the generated nodes. For better performance, the reversed action is not allowable during simulation, i.e., the agent cannot turn back once it steps forward. Furthermore, if the agent is bumping into a corner or an enemy ghost, the simulation terminates and returns the discounted reward. We implement this using a function `simulate`.

```python
  def simulate(self, node):
    """
    Starting from a node, randomly pick a successor, and calculate
    accumulated discounted reward. Note that the successor cannot be
    selected when it is already in `closed`.
    Parameters:
    -----------------
    node: Class Node
      node for simulation
    Returns:
    -----------------
    discounted_reward: float
      accumulated discounted reward starting from `node`
    """
    cur_pos = node.location
    t = 0; discounted_reward = 0
    closed = self.closed.copy()
    while t < self.depth:
      closed.append(cur_pos)
      r_t = self.getReward(self.gameState, self.index, cur_pos)
      discounted_reward += self.gamma ** t * r_t
      # terminate state
      if r_t == ghostScore:
        break
      cand_pos = list(getNeighbours(self.gameState, cur_pos))
      cand_pos = [pos for pos in cand_pos if pos not in closed]
      if not cand_pos:
        break
      cur_pos = random.choice(cand_pos)
      t += 1
    node.num_visits += 1
    return discounted_reward
```  

#### backpropagation

Once a node obtains a reward by simulation, it will backpropagate to its predecessor up to the root node. For each parent node, it updates its own q-value based on the child node that has the maximum expected return. The update rule is presented in the following formula. 

![update rule](https://github.com/infinityglow/COMP90054-Pacman-Contest-Project/blob/master/images/update-rule.png)

```python
  def backprop(self, node):
    """
    Starting from the leaf node, backpropagate reward to its predecessor by
    the formula: V(s) = R(s) + γ·max_a' Q(s', a') where s is predecessor state
    and s' is successor state. For Q(s, a), we use flat Monte Carlo to update
    q value.
    Parameters:
    ---------------
    node: Class Node
      leaf node of the tree
    """
    while node:
      max_q = -float('inf')
      # choose the best child
      for child in node.children:
        if child.value > max_q:
          max_q = child.value
      value = node.value

      node.value = node.reward + self.gamma * max_q  # update rule
      node.value = (value * node.num_visits + node.value) / (node.num_visits + 1)  # flat Monte Carlo
      node.num_visits += 1  # increment the number of visit of a node
      node = node.parent
```

#### choose action

After several episodes, the agent has a good understanding of which direction may have larger reward or in danger situation, so the final step is to choose a child node from the root node with the maximum q-value. We implement a function called `choose_best`.

```python
  def choose_best(self, root):
    """
    Choose an action with the maximum q value, by comparing children's
    attribute: `value`.
    Parameters:
    ----------------
    root: Class Node
      root node of Monte Carlo tree
    Returns:
    ----------------
    best_action: str
      an action with maximum q value
    """
    best_action = None; max_q = -float('inf')
    for child in root.children:
      if child.value >= max_q:
        max_q = child.value
        best_action = child.action
    return best_action
```

Wrapping the above methods into one function, we have `mctsSearch`.

```python
  def mctsSearch(self):
    """
    Returns a best action after doing Monte Carlo tree search, including
    4 steps: selection, expansion, simulation and backpropagation.
    """
    episode = 0  # current episode
    while episode < self.episode:
      leaf = self.traverse(self.root)  # selection
      self.rollout(leaf)  # expansion and simulation
      self.backprop(leaf)  # backpropagation
      episode += 1
    best_action = self.choose_best(self.root)  # choose an action with maximum q value
    return best_action
```

[Back to top](#table-of-contents)

### Trade-offs  
#### *Advantages*  

- MCTS is a reinforcement learning algorithm which is able to learn a strategy by itself.
- MCTS is an online learning that can deal with any layouts.
- MCTS can handle large state space and does not have a large memory requirements.
- MCTS is computationally fast.

#### *Disadvantages*

- MCTS will not perform well, if some hyper-parameters are not chosen properly.
- When the reward map is sparse, MCTS is hard to find a path heading to the reward.
- Although the tradeoff between exploitation and exploration is essential to MCTS, it increases the uncertainty of the move of an agent.

[Back to top](#table-of-contents)

### Future improvements  

The performance of MCTS is not what we expected, because our agent repetitively wanders into two or three grids back and forth when there are multiple food dots nearby. No matter how we tune hyper-parameters and adjust structure of the MCTS, the performance is still bad, thus finally we abandoned this idea.

[Back to top](#table-of-contents)

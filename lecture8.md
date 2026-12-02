class: middle, center, title-slide

# Introduction to Artificial Intelligence

Lecture 8: Making decisions

<br><br>
Prof. Gilles Louppe<br>
[g.louppe@uliege.be](mailto:g.louppe@uliege.be)

---

class: middle, center

.width-50[![](figures/lec0/map.png)]

---

# Today

.center.width-50[![](figures/lec8/intro.png)]

Reasoning under uncertainty and .bold[taking decisions]:
- Markov decision processes
    - MDPs
    - Bellman equation
    - Value iteration
    - Policy iteration
- Partially observable Markov decision processes

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

# Grid world

Assume our agent lives in a $3 \times 4$ grid environment.
- Noisy movements: actions do not always go as planned.
- The agent receives rewards at each time step.
    - Small 'living' reward each step (can be negative).
    - Big rewards come at the end (good or bad).

Goal: maximize sum of rewards.

.center.width-35[![](figures/lec8/grid-world.png)]

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

.grid.center[
.kol-1-4.center[
Deterministic actions

.width-70[![](figures/lec8/grid-world-deterministic.png)]
]
.kol-3-4.center[
Stochastic actions<br><br>

.width-65[![](figures/lec8/grid-world-stochastic.png)]
]
]

- Each action achieves the intended effect with probability $0.8$.
- With probability $0.2$, the agent moves at right angles instead.
- If a wall blocks the move, the agent stays put.

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

# Markov decision processes

---

# Markov decision processes

A .bold[Markov decision process] (MDP) is a tuple $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$ such that:
- $\mathcal{S}$ is a set of states $s$;
- $\mathcal{A}$ is a set of actions $a$;
- $P$ is a (stationary) transition model such that  $P(s' \mid s,a)$ denotes the probability of reaching state $s'$ if action $a$ is done in state $s$;
- $R$ is a reward function that maps immediate (finite) reward values $R(s)$; the agent collects $R(s\_t)$ on arriving in $s\_t$, whatever the action that led there;
- $\gamma \in (0, 1]$ is the discount factor, with $\gamma < 1$ unless every run reaches a terminal state.

---

class: middle

.grid[
.kol-1-5.center[
<br><br><br><br>
$$s'$$
$$r' = R(s')$$
]
.kol-3-5.center[
$$s$$
.width-90[![](figures/lec1/loop.svg)]
$$s' \sim P(s' \mid s,a)$$
]
.kol-1-5[
<br><br><br><br><br>
$$a$$
]
]

---

class: middle

.grid.center[
.kol-1-2[.center.width-70[![](figures/lec8/grid-world.png)]]
.kol-1-2[.center.width-70[![](figures/lec8/grid-world-transition.png)]]
]
<br>

## Example

- $\mathcal{S}$: locations $(i,j)$ on the grid.
- $\mathcal{A}$: $\\{\uparrow, \downarrow, \rightarrow, \leftarrow\\}$.
- Transition model: $P(s' \mid s,a)$
- Reward:
$$
R(s) = \begin{cases}
-0.04 & \text{for non-terminal states} \\\\
\pm 1  & \text{for terminal states}
\end{cases}
$$

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

exclude: true
class: middle

.grid[
.kol-3-4[
## What is Markovian about MDPs?

Given the present state, the future and the past are independent:
$$P(s\_{t+1} \mid s\_t, a\_t, s\_{t-1}, a\_{t-1}, ..., s\_0) = P(s\_{t+1} \mid s\_t, a\_t)$$
This is similar to search problems, where the successor function could only depend on the current state.
]
.kol-1-4.center[.circle.width-100[![](figures/lec8/markov.jpg)]
.caption[Andrey Markov]]
]

---

# Policies

.grid[
.kol-2-3[
- In deterministic single-agent search problems, our goal was to find an optimal plan, or .italic[sequence] of actions, from start to goal.
- For MDPs, we want to find an optimal .bold[policy] $\pi^\* : \mathcal{S} \to \mathcal{A}$.
- Expectiminimax computed no policy, only an action for a single state.

]
.kol-1-3[
.width-100[![](figures/lec8/optimal-policy.png)]
.center[Optimal policy when $R(s)=-0.04$ for all non-terminal states $s$.]
]
]

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

.width-90.center[![](figures/lec8/sequential-decision-policies.svg)]

(a) Optimal policy when $R(s)=-0.04$ for all non-terminal states $s$.
(b) Optimal policies for four different ranges of $R(s)$.

Depending on $R(s)$, the .bold[balance between risk and reward] changes from risk-taking to very conservative.

???

Discuss the balance between risk and rewards.

---

# Utilities over time

.center.width-50[![](figures/lec8/preferences.png)]

What preferences should an agent have over state or reward sequences?
- More or less? $[2,3,4]$ or $[1, 2, 2]$?
- Now or later? $[1,0,0]$ or $[0,0,1]$?

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

.bold[Theorem.] If we assume .bold[stationary] preferences over reward sequences, i.e. such that
$$[r\_0, r\_1, r\_2, ...] \succ [r\_0, r\_1', r\_2', ...] \Rightarrow [r\_1, r\_2, ...] \succ [r\_1', r\_2', ...],$$
then there are only two ways to assign utilities $V$ to sequences that are .bold[coherent] with the preferences, i.e. such that
$$[r\_0, r\_1, ...] \succ [r\_0', r\_1', ...] \Leftrightarrow V([r\_0, r\_1, ...]) > V([r\_0', r\_1', ...])\text{:}$$

.grid[
.kol-1-3.center[
Additive utility:

Discounted utility:<br>
($0<\gamma<1$)
]
.kol-2-3[
$V([r\_0, r\_1, r\_2, ...]) = r\_0 + r\_1 + r\_2 + ...$

$V([r\_0, r\_1, r\_2, ...]) = r\_0 + \gamma r\_1 + \gamma^2 r\_2 + ...$
]
]

???

Explain what coherent means:

Coherent means that the utility assignments do not lead to contradictions in preferences.

- For example, if an agent prefers sequence A over sequence B, and sequence B over sequence C, then it should also prefer sequence A over sequence C.
- Similarly, if an agent prefers a sequence starting with reward r0 over another sequence starting with the same reward r0, then it should also prefer the remaining parts of those sequences in the same order.


---

class: middle

.grid[
.kol-1-2[

## Discounting

- Each time we transition to the next state, we multiply in the discount once.
- Why discount?
    - Sooner rewards probably do have higher utility than later rewards.
    - Will help our algorithms converge.
]
.kol-1-2[.width-100[![](figures/lec8/discounting.svg)]]
]

Example: discount $\gamma=0.5$<br>
- $V([1,2,3]) = 1 + 0.5\times 2 + 0.25 \times 3$<br>
- $V([1,2,3]) < V([3,2,1])$

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

## Infinite sequences

What if the agent lives forever? Do we get infinite rewards? Comparing reward sequences with $+\infty$ utility is problematic.

Solutions:
- Finite horizon: (similar to depth-limited search)
    - Terminate episodes after a fixed number of steps $T$.
    - Results in non-stationary policies ($\pi$ depends on time left).
- Discounting (with $0 < \gamma < 1$ and rewards bounded by $\pm R\_\text{max}$):
    $$V([r\_0, r\_1, ..., r\_\infty]) = \sum\_{t=0}^{\infty} \gamma^t r\_t \leq \frac{R\_\text{max}}{1-\gamma}$$
  Smaller $\gamma$ results in a shorter horizon.
- Absorbing state: guarantee that for every policy, a terminal state will eventually be reached.

---

class: middle

.center.width-35[![](figures/lec8/fixed-policy.svg)]

## Policy evaluation

The expected utility of executing $\pi$ from $s$ is
$$V^\pi(s) = \mathbb{E}\left[\sum\_{t \geq 0} \gamma^t R(s\_t) \mid s\_0 = s, \pi \right],$$
over the state sequences that $\pi$ generates from $s$.

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

## Optimal policies

Among all policies the agent could execute, the .bold[optimal policy] is the policy $\pi\_s^\*$ that maximizes the expected utility:
$$\pi\_s^\* = \arg \max\_\pi V^\pi(s)$$

---

class: middle

Because of discounted utilities, the optimal policy is .italic[independent] of the starting state $s$. Therefore we simply write $\pi^\*$.

.center.width-55[![](figures/lec8/optimal-policy-merge.svg)]

.center[If $\pi^\ast\_a$ and $\pi^\ast\_b$ reach the same state $c$, they choose the same action there:<br>otherwise, one of them could be improved by switching to the other at $c$.]

???

If policy $\pi^\*\_a$ is optimal for state $a$ and policy $\pi^\*\_b$ is optimal for state $b$, then, when they reach a third state $c$, both policies must prescribe the same action. Otherwise, we could improve one of the policies by switching to the other one at $c$. Therefore, the optimal policy must be the same for all states.

---

# Values of states

The utility, or value, $V(s)$ of a state is now simply defined as $V^{\pi^\*}(s)$.
- That is, the expected (discounted) reward if the agent executes an optimal policy starting from $s$.
- Notice that $R(s)$ and $V(s)$ are quite different quantities:
    - $R(s)$ is the short term reward for having reached $s$.
    - $V(s)$ is the long term total reward from $s$ onward.

---

class: middle

.center.width-50[![](figures/lec8/sequential-decision-values.svg)]

Utilities of the states in Grid World, calculated with $\gamma=1$ and $R(s)=-0.04$ for non-terminal states.

---

class: middle

.center.width-40[![](figures/lec8/policy-extraction.png)]

## Policy extraction

Using the principle of maximum expected utility, the optimal action maximizes the expected utility of the subsequent state.
That is,
$$\pi^\*(s) = \arg \max\_{a} \sum\_{s'} P(s' \mid s,a) V(s').$$

Therefore, we can extract the optimal policy provided we can estimate the utilities of states.

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

???

Point out the circularity of the argument!

---

class: middle

$$\pi^\*(s) = \arg \max\_{a} \sum\_{s'} P(s' \mid s,a) V(s')$$

.center.width-90[![](figures/lec8/how-to.png)]

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

# The Bellman equation

The utility of a state is the immediate reward for that state, plus the expected discounted utility of the next state, assuming that the agent chooses the optimal action:
$$V(s) = R(s) + \gamma  \max\_{a} \sum\_{s'} P(s' \mid s,a) V(s').$$
- These equations are called the .bold[Bellman equations]. They form a system of $n = |\mathcal{S}|$ non-linear equations with as many unknowns.
- The utilities of states, defined as the expected utility of subsequent state sequences, are solutions of the set of Bellman equations.

???

There is a direct relationship between the utility of a state and the utility of its neighbors.

The Bellman equation combines the expected utility (slide 16) with the policy extraction equation (slide 20).

---

class: middle

## Example

$$
\begin{aligned}
V(1,1) = -0.04 + \gamma \max  [& 0.8 V(1,2) + 0.1 V(2,1) + 0.1 V(1,1), \\\\
    & 0.9 V(1,1) + 0.1 V(1,2), \\\\
    & 0.9 V(1,1) + 0.1 V(2,1), \\\\
    & 0.8 V(2,1) + 0.1 V(1,2) + 0.1 V(1,1)]
\end{aligned}
$$

---

class: middle

## Rewards on transitions

Some problems reward the transition rather than the state. With $R(s,a,s')$, the Bellman equation carries the reward under the sum,
$$V(s) = \max\_a \sum\_{s'} P(s' \mid s,a) \left[ R(s,a,s') + \gamma V(s') \right].$$

Both formalisms are equivalent:
- when the reward ignores $a$ and $s'$, it comes out of the sum, which gives back $V(s) = R(s) + \gamma \max\_a \sum\_{s'} P(s' \mid s,a) V(s')$;
- conversely, letting each state carry the transition that led to it, $\tilde{s} = (s,a,s')$, puts the rewards back on states.

Either way, the algorithms are the same. Only the term under the sum changes.

???

The fourth edition of Russell and Norvig, and CS188, both write $R(s,a,s')$.

In Pacman, eating a dot on arriving in a cell is a reward on states; the cost of a move, or the bonus for eating a ghost rather than being eaten, is a reward on transitions.

---

# Value iteration

Because of the $\max$ operator, the Bellman equations are non-linear and solving the system is problematic.

The .bold[value iteration] algorithm provides a fixed-point iteration procedure for computing the state utilities $V(s)$:
- Let $V\_i(s)$ be the estimated utility value for $s$ at the $i$-th iteration step.
- The .bold[Bellman update] consists in updating simultaneously all the estimates to make them .italic[locally consistent] with the Bellman equation:
$$V\_{i+1}(s) = R(s) + \gamma \max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s') $$
- Repeat until convergence.

---

class: middle

.center.width-100[![](figures/lec8/value-iteration.svg)]

???

The stopping criterion is based on the fact that if the update is small, then the error is also small. That is, if
$$||V\_{i+1} - V\_i|| < \epsilon (1-\gamma)/\gamma$$
then $$||V\_{i+1}-V||<\epsilon$$

---

class: middle, center

(Step-by-step code example)

`demo/lec8/mdp.ipynb`

---

class: middle

## Convergence

Let $V\_i$ and $V\_{i+1}$ be successive approximations to the true utility $V$.

.bold[Theorem.] For any two approximations $V\_i$ and $V'\_i$,
$$||V\_{i+1} - V'\_{i+1}||\_\infty \leq \gamma ||V\_i - V'\_i||\_\infty.$$
- That is, the Bellman update is a contraction by a factor $\gamma$ on the space of utility vectors.
- Therefore, any two approximations must get closer to each other, and in particular any approximation must get closer to the true $V$.

$\Rightarrow$ Value iteration always converges to a unique solution of the Bellman equations whenever $\gamma < 1$.

---

class: middle

.italic[Proof.] 

.smaller[
$$\begin{aligned}
&||V\_{i+1} - V'\_{i+1}||\_\infty \\\\
&= \max\_s |V\_{i+1}(s) - V'\_{i+1}(s)| \\\\
&= \max\_s \left| R(s) + \gamma\max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s') - R(s) - \gamma\max\_a \sum\_{s'} P(s' \mid s,a) V'\_i(s') \right| \\\\
&= \gamma \max\_s \left| \max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s') - \max\_a \sum\_{s'} P(s' \mid s,a) V'\_i(s') \right| \\\\
&\leq \gamma \max\_s \max\_a \left| \sum\_{s'} P(s' \mid s,a) V\_i(s') - \sum\_{s'} P(s' \mid s,a) V'\_i(s') \right| \\\\
&= \gamma \max\_s \max\_a \left| \sum\_{s'} P(s' \mid s,a) (V\_i(s') - V'\_i(s')) \right| \\\\
&\leq \gamma \max\_s \max\_a \sum\_{s'} P(s' \mid s,a) |V\_i(s') - V'\_i(s')| \\\\
&\leq \gamma \max\_s \max\_a \sum\_{s'} P(s' \mid s,a) ||V\_i - V'\_i||\_\infty \\\\
&= \gamma ||V\_i - V'\_i||\_\infty
\end{aligned}$$
]

---

class: middle

## Performance

Since $||V\_{i+1} - V||\_\infty \leq \gamma ||V\_i - V||\_\infty$,
the error is reduced by a factor of at least $\gamma$ at each iteration.

Therefore, value iteration converges exponentially fast:
- The maximum initial error is $||V\_0 - V||\_\infty \leq 2R\_\text{max} / (1-\gamma)$.
- To reach an error of at most $\epsilon$ after $N$ iterations, we require $\gamma^N 2R\_\text{max}/(1-\gamma) \leq \epsilon$.

.center.width-100[![](figures/lec8/vi-performance.png)]

???

Figure on the right: $\gamma$ helps with convergence.

---

class: middle

.center.width-40[![](figures/lec8/policy-evaluation-tree.svg)]

## Problems with value iteration

Value iteration repeats the Bellman updates:
$$V\_{i+1}(s) = R(s) + \gamma \max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s') $$
- Problem 1: it is slow – $O(|\mathcal{S}|^2 |\mathcal{A}|)$ per iteration.
- Problem 2: the $\max$ at each state rarely changes.
- Problem 3: the policy $\pi\_i$ extracted from the estimate $V\_i$ might be optimal even if $V\_i$ is inaccurate!

---

# Policy iteration

The .bold[policy iteration] algorithm instead directly computes the policy (instead of state values). It alternates the following two steps:
- Policy evaluation: given $\pi\_i$, calculate $V\_i = V^{\pi\_i}$, i.e. the utility of each state if $\pi\_i$ is executed.
- Policy improvement: calculate a new policy $\pi\_{i+1}$ using one-step look-ahead based on $V\_i$:
$$\pi\_{i+1}(s) = \arg\max\_a \sum\_{s'} P(s' \mid s,a)V\_i(s')$$

This algorithm terminates with an optimal policy, and might converge (much) faster under some conditions.

---

class: middle

.center.width-35[![](figures/lec8/fixed-policy.svg)]

## Policy evaluation

At the $i$-th iteration we have a simplified version of the Bellman equations that relate the utility of $s$ to the utilities of its neighbors:
$$V\_i(s)  = R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_i(s)) V\_i(s')$$
These equations are now .bold[linear] because the $\max$ operator has been removed.
- for $n$ states, we have $n$ equations with $n$ unknowns;
- this can be solved exactly in $O(n^3)$ by standard linear algebra methods.

???

Notice how we replaced $a$ with $\pi\_i(s)$.

---

class: middle

In some cases $O(n^3)$ is too prohibitive. Fortunately, it is not necessary to perform exact policy evaluation. An approximate solution is sufficient.

One way is to run $k$ iterations of simplified Bellman updates:
$$V\_{i+1}(s) = R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_i(s))V\_i(s') $$

This hybrid algorithm is called .bold[modified policy iteration].

---

class: middle

## Policy improvement

.bold[Theorem.] Let $\pi\_{i+1}$ look one step ahead using $V\_i = V^{\pi\_i}$:
$$\pi\_{i+1}(s) = \arg\max\_a \sum\_{s'} P(s' \mid s,a)V\_i(s').$$
Then $V^{\pi\_{i+1}}(s) \geq V^{\pi\_i}(s)$ for all $s$.
- If $\pi\_{i+1} = \pi\_i$, then $\pi\_i$ is optimal.
- Otherwise, with ties broken in favour of $\pi\_i$, the inequality is strict for at least one state.

$\Rightarrow$ Since there are finitely many policies and none can repeat, policy iteration terminates with an optimal policy.

---

class: middle

.italic[Proof.] For all $s$,

.smaller[
$$\begin{aligned}
V\_i(s) &= R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_i(s)) V\_i(s') \\\\
&\leq R(s) + \gamma \max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s') \\\\
&= R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_{i+1}(s)) V\_i(s') \\\\
&= R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_{i+1}(s)) \Big[ R(s') + \gamma \sum\_{s''} P(s'' \mid s',\pi\_i(s')) V\_i(s'') \Big] \\\\
&\leq R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_{i+1}(s)) \Big[ R(s') + \gamma \max\_a \sum\_{s''} P(s'' \mid s',a) V\_i(s'') \Big] \\\\
&= R(s) + \gamma \sum\_{s'} P(s' \mid s,\pi\_{i+1}(s)) \Big[ R(s') + \gamma \sum\_{s''} P(s'' \mid s',\pi\_{i+1}(s')) V\_i(s'') \Big] \\\\
&\leq \cdots \leq \mathbb{E}\left[\sum\_{t \geq 0} \gamma^t R(s\_t) \mid s\_0 = s, \pi\_{i+1} \right] = V^{\pi\_{i+1}}(s).
\end{aligned}$$
]

The pattern repeats at every level; the $V\_i$ left after $k$ levels has weight $\gamma^k \to 0$.

---

class: middle
count: false

It remains to show that a stable policy is optimal. If $\pi\_{i+1} = \pi\_i$, then $\pi\_i(s)$ attains the $\max$ and the policy evaluation equation becomes

.smaller[
$$V\_i(s) = R(s) + \gamma \max\_a \sum\_{s'} P(s' \mid s,a) V\_i(s').$$
]

This is the Bellman equation, whose only solution is $V$. Hence $V\_i = V$.

---

class: middle

.center.width-100[![](figures/lec8/policy-iteration.svg)]

---

class: middle, center

(Step-by-step code example)

`demo/lec8/mdp.ipynb`

---

# Recap example: 2048

.grid[
.kol-2-3[

The game 2048 is a Markov decision process!

- $\mathcal{S}$: all possible configurations of the board (huge!)
- $\mathcal{A}$: swiping left, right, up or down.
- $P(s' \mid s,a)$: encodes the game's dynamic
    - collapse matching tiles
    - place a random tile on the board
- $R(s)=1$ if $s$ is a winning state, and $0$ otherwise.
]
.kol-1-3[
.width-100[![](figures/lec8/2048.gif)]
]
]

---

class: middle

.center.width-60[![](figures/lec8/mdp_2x2_3_with_no_canonicalization.svg)]

.center[The transition model for a $2\times 2$ board and a winning state at $8$.]

.footnote[Image credits: [jdlm.info](https://jdlm.info/articles/2018/03/18/markov-decision-process-2048.html), The Mathematics of 2048.]

---

class: middle, center

Optimal play for a $3\times 3$ grid and a winning state at $1024$.

See [jdlm.info: The Mathematics of 2048](https://jdlm.info/articles/2018/03/18/markov-decision-process-2048.html).

---

class: middle

# Partially observable Markov decision processes

---

# POMDPs

What if the environment is only .bold[partially observable]?
- The agent does not know in which state $s$ it is in.
    - Therefore, it cannot evaluate the reward $R(s)$ associated to the unknown state.
    - Also, it makes no sense to talk about a policy $\pi(s)$.
- Instead, the agent collects percepts $e \in \mathcal{E}$ through a sensor model $P(e \mid s)$, from which it can reason about the unknown state $s$.

A .bold[POMDP] is the tuple $(\mathcal{S}, \mathcal{A}, P, R, \gamma, \mathcal{E}, P(e \mid s))$.

.center.width-60[![](figures/lec8/pomdp.png)]

.footnote[Image credits: [CS188](https://inst.eecs.berkeley.edu/~cs188/), UC Berkeley.]

---

class: middle

We will assume that the agent maintains a belief state $b$.
- $b$ represents a probability distribution $\mathbf{P}(S)$ of the current agent's beliefs over  its state;
- $b(s)$  denotes the probability $P(S=s)$ under the current belief state;
- the belief state $b$ is updated as evidence $e$ are collected.

This is filtering, with the action $a$ in the transition model.

---

class: middle

.grid[
.kol-1-5.center[
<br><br><br><br><br>
$$e'$$
]
.kol-3-5.center[
$$b$$
.width-90[![](figures/lec1/loop.svg)]
$$s' \sim P(s' \mid s,a)$$
$$e' \sim P(e' \mid s')$$
]
.kol-1-5[
<br><br><br><br><br>
$$a$$
]
]

---

# Belief MDP

.bold[Theorem (Åström, 1965).] The optimal action depends only on the agent's current belief state.
- The optimal policy can be described by a mapping $\pi^\*(b)$ from beliefs to actions.
- It does not depend on the actual state the agent is in.

In other words, POMDPs can be reduced to an MDP in belief-state space, provided we can define a transition model $P(b' \mid b,a)$ and a reward function $\rho$ over belief states.

.footnote[Reference: [Åström](https://doi.org/10.1016/0022-247X%2865%2990154-X), Optimal control of Markov processes with incomplete state information, 1965.]

---

class: middle

If $b$ was the previous belief state and the agent does action $a$ and perceives $e$, then the new belief state over $S'$ is given by
$$b' = \alpha \mathbf{P}(e \mid S') \sum\_{s} \mathbf{P}(S' \mid s,a)b(s) = \alpha\, \text{forward}(b,a,e).$$

Therefore,
$$
\begin{aligned}
P(b' \mid b,a) &= \sum\_e P(b',e \mid b,a)\\\\
&= \sum\_e P(b' \mid b,a,e) P(e \mid b,a) \\\\
&= \sum\_e P(b' \mid b,a,e) \sum\_{s'} P(e \mid b,a,s') P(s' \mid b,a) \\\\
&= \sum\_e P(b' \mid b,a,e) \sum\_{s'} P(e \mid s') \sum\_{s} P(s' \mid s,a) b(s)
\end{aligned}
$$

where $P(b' \mid b,a,e)=1$ if $b'=\text{forward}(b,a,e)$ and $0$ otherwise.

---

class: middle

We can also define a reward function for belief states as the expected reward for the actual state the agent might be in:
$$\rho(b) = \sum\_{s} b(s) R(s)$$

---

class: middle

.grid[
.kol-1-5.center[
<br><br><br><br>
$$b'$$

$$\rho(b')$$
]
.kol-3-5.center[
$$b$$
.width-90[![](figures/lec1/loop.svg)]
$$b' \sim P(b' \mid b,a)$$
]
.kol-1-5[
<br><br><br><br><br>
$$a$$
]
]

---

class: middle

Although we have reduced POMDPs to MDPs, the Belief MDP we obtain has a .bold[continuous] (and usually high-dimensional) state space.
- None of the algorithms described earlier directly apply.
- In fact, solving POMDPs remains a difficult problem for which there is no known efficient exact algorithm.
- Yet, most real-world decision making problems are partially observable.

---

class: middle

.center.width-80[![](figures/lec8/ddn-1.svg)]

Exact POMDP solutions are out of reach, but an agent can decide .bold[online], by looking ahead. It unrolls its .bold[dynamic Bayesian network] up to a horizon, here $t+3$.

---

class: middle
count: false

.center.width-80[![](figures/lec8/ddn-2.svg)]

Add the .bold[actions] $A$ (squares), which steer the transitions $P(\mathbf{X}\_{t+1} \mid \mathbf{X}\_t, A\_t)$.

---

class: middle
count: false

.center.width-80[![](figures/lec8/ddn-3.svg)]

Add the .bold[rewards] $R$ and, at the horizon, the estimated value $U\_{t+3}$ of $\mathbf{X}\_{t+3}$ (diamonds). The result is a .bold[dynamic decision network].

---

class: middle

.grid[
.kol-1-2[.width-100[![](figures/lec8/pomdp-tree.svg)]]
.kol-1-2[
Looking ahead in the dynamic decision network builds an expectiminimax tree over belief states:
- triangles .bold[maximize] over the actions; each belief $b$ follows by filtering;
- circles .bold[average] over the next percept, with $P(e \mid b, a)$ computed by inference;
- leaves evaluate the beliefs at the horizon.
]
]

???

There are no chance nodes for the outcomes of actions: given $a$ and $e$, the next belief is determined.

Notice that there are no chance nodes corresponding to the action outcomes; this is because the belief-state update for an action is deterministic regardless of the actual outcome.

That is, we transition from $b$ to $b'$, instead of $s$ to $s'$.

---

class: middle

## Deciding online

At every time step $t$, the agent
1. perceives $e\_t$ and filters, $b\_t = \text{update}(b\_{t-1}, a\_{t-1}, e\_t)$;
2. searches the tree from $b\_t$ to the horizon and backs up the values;
3. executes the best action $a\_t$, and discards the tree.

At $t+1$, the horizon moves one step further: the agent searches again from its new belief, as a chess engine does after every move.

---

# Summary

- An MDP $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$ is solved by a policy $\pi^\*$ that maximizes the expected discounted reward $V^\pi(s)$ in every state.
- The optimal values satisfy the Bellman equation
$$V(s) = R(s) + \gamma \max\_{a} \sum\_{s'} P(s' \mid s,a) V(s'),$$
and $\pi^\*$ takes the maximizing action.
- Value iteration iterates the Bellman update; policy iteration alternates evaluation and improvement.
- A POMDP is an MDP over belief states. An online agent filters its belief and looks ahead with a dynamic decision network.

---

class: end-slide, center
count: false

The end.

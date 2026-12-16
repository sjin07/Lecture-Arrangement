# Formalizing Reinforcement Learning

Agent is interacting with environment consistently
- It gets state $s_0\in S$
- It does action $a_0\in S$
- It gets reward from $r_1\in R$, new state $s_1\in S$

In general,
- Agent does action $a_t\in A$
- Environment gives reward $r_{t+1}\in R$, observable state $s_{t+1}\in S$

## Rewards

A reward $R_t$ is a scalar feedback signal

It indicates how well agent is doing at step $t$

The agent's goal is to maximize cumulative reward

**Examples of Rewards**
- Winning or losing of a competitive game
- Increasing / Decreasing score in games
- Managing an investment portfolio: reward for each dollars in bank
- Controlling a power station
	- Reward for producing power
	- Reward for exceeding safety thresholds
- Navigating a self-driving car
	- Reward for reaching the destination
	- Penalty for collisions
- Make a humanoid robot walk
	- Reward for forward motion
	- Reward for falling over

## Sequential Decision Making

The Goal: select actions to maximize total future rewards

Actions may have long term consequences

Rewards may be delayed

It may be better to **sacrifice** immediate reward to gain more long-term rewards

## Agent and Environment

At each step $t$ the agent does:
- Receives observation $O_t$
- Receives a scalar reward $R_t$
- Executes action $A_t$

### Environment State

The environment state $S_{t}^{e}$ is the environment's internal representation

$S_{t}^{e}$ is not usually visible to the agent

Even if $S_{t}^{e}$ is visible, it may contain irrelevant information

### Agent State

The agent state $S_{t}^{a}$ is the agent's internal representation

Information the agent uses to pick the next action

It is the information used by **reinforcement learning** algorithms

## Markov Property

Markov state contains all useful information from the history

A state $S_t$ is **Markov** if and only if $P[S_{t+1} | S_t] = P[S_{t+1}|S_1,\dots,S_t]$

The future is **independent of the past** when given the present

Once the state is known, the past states could be thrown away

The state is a sufficient statistic of the future

## Fully Observable Environments

**Full Observability**: agent directly observes environment state

$$
O_t = S_{t}^{a} = S_{t}^{e}
$$

This ensures:
- Environment state = Agent state = Markov State

Formally, this is a Markov Decision Process (MDP)

## Partially Observable Environments

**Partial Observability**: agent indirectly observes environment:
- A robot with camera vision can't calculate its absolute location
- A trading agent only observes current prices and no other information from news

Now agent state is NOT equal to environment stae

Formally this is a Partially Observable Markov Decision Process (POMDP)

Agent must construct its **own state representation**

## State $\simeq$ History

The history is the sequenced of observations, actions, rewards:
- All observable variables up to time $t$

$$
H_t = O_1,R_1,A_1,O_2,R_2,A_2,\dots,A_{t-1},O_t,R_t
$$

State is the information used to determine which action to choose
- Formally, state can be a function of the history

$$
S_t = f(H_t)
$$

# Major Components of an RL Agent

An RL agent may include one or more of these components:
- **Policy**: agent's behavior function
- **Value Function**: how good is each state, (or state & action)
- **Model**: agent's representation of the environment

What to use is different from RL algorithms

## Policy

A policy is the agent's behavior

It is a map / function from state to action
- Deterministic Policy: $\pi(s)\to a$
- Stochastic Policy: $\pi(a|s)\to P[A_t=a|S_t=s]$

## Value Function

Value function is a prediction of future cumulated rewards

Can be used to evaluate the goodness / badness of states

And decide how to act by comparing

$$
v_\pi(s)=E_\pi[R_{t+1}+\gamma R_{t+2}+\gamma^2R_{t+3}+\dots|S_t=s]
$$

## (Environment) Model

Model predicts what the environment will do next

$P$ predicts the next state

$R$ predicts the next reward

$$
\mathcal{P}_{ss'}^{a}=P[S_{t+1}=s'|S_t=s,A_t=a]
$$

$$
\mathcal{R}_{s}^{a}=P[R_{t+1}|S_t=s,A_t=a]
$$

## Categorizing RL agents

**Value Based**
- No explicit policy
- Value Function
- Policy can be induced by value function

**Policy Based**
- Policy
- No Value Function

**Actor Critic**
- Policy
- Value Function

(Env) **Model-Free**
- Policy and Value Function
- no Model

(Env) **Model-Based**: Model the environment
- Model
- Policy and Value Function

## Planning vs. Reinforcement Learning

For Sequential Decision Making, there are two fundamental choices

**Planning**
- Computing the optimal policy when the environment's transition dynamics are known
- Uses look-ahead search or dynamic programming to determine actions
- Finds the optimal path without direct interaction with the environment

**Reinforcement Learning**
- Learning the optimal policy through trial and error without knowing the environment
- Uses exploration and exploitation strategies to maximize rewards
- Learns the optimal actions by interacting directly with the environment

## Exploration and Exploitation

**Exploration**: finds more information about the environment
- It may slow down training

**Exploitation**: exploits the known information to maximize rewards
- Can fall into sub-optimal policy

Both are important to learning

## Policy Prediction and Control

**Policy Prediction** (policy evaluation): evaluate the value of state $S_t$ with given policy $\pi$

**Policy Control** (policy improvement): improve the current policy to find the optimal policy

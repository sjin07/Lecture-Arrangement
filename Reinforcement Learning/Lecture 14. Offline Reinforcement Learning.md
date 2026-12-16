With fixed dataset and can't interact with the environment, we can do several algorithms to train an agent

# Naive Algorithm with Fixed Dataset

## Behavior Cloning

Behavior cloning is consist with largely three steps:
1. **Collect**: record expert state-action pairs
2. **Fit**: predict the expert action from each state
3. **Deploy**: observe a new state and apply the policy

Maximizing likelihood function $\pi_\theta(a_i\mid s_i)$

$$
\mathcal{L}(\theta)=\prod_{i=1}^{N}\pi_\theta(a_i\mid s_i).
$$

With loss function, minimizing negative log-likelihood

$$
L(\theta)=-\frac{1}{N}\sum_{i=1}^{N}\log\pi_\theta(a_i\mid s_i).
$$

#### Limitations

**Compounding errors** (pp. 3–4)

환경에 무작위성이 있거나 전문가의 행동이 최적이 아니면 그대로 모방해도 좋은 결과를 보장하기 어렵다. 한 단계의 작은 오차가 다음 상태를 바꾸고, 이런 차이가 누적되면 전문가가 방문한 상태에서 크게 벗어날 수 있다.

## Dataset Aggregation (DAgger)

The agent visits states under its current policy. An expert supplies the action for those states, including corrections along a trajectory. The agent adds the labeled examples to the dataset and retrains (p. 6).

#### Limitations

**Expert Availability**
- Expert must provide labels for newly visited states

**Expert Disagreement**
- 전문가마다 판단 기준이 다르다. 같은 상태에서 서로 다른 행동을 시범으로 보이면 제곱 오차로 학습한 정책은 어느 쪽도 의도하지 않은 평균 행동을 배울 수 있다 (pp. 8, 18).

**Reward-Agnostic**
- 행동 라벨만으로는 어떤 선택이 더 큰 보상을 주는지 알 수 없다. 처음 보는 상태에서는 좋은 행동을 고르기 어려울 수 있다 (p. 8).

# Conservative Q-Learning

### 고정된 데이터로 학습하기 (pp. 9, 16)

On-policy 학습에서는 정책을 갱신한 뒤 보통 새 정책으로 경험을 다시 수집한다. Off-policy 학습은 replay buffer에서 과거 경험을 꺼내 재사용할 수 있다. Offline RL도 수집된 경험을 재사용하지만, 환경과 상호작용해 새 표본을 추가할 수 없다.

#### Knowledge Stitching

서로 다른 전문가의 궤적에서 유용한 구간을 연결하면 한 번에 시범으로 보지 못한 경로도 구성할 수 있다. 예를 들어 한 궤적에서 A에서 B로, 다른 궤적에서 B에서 C로 가는 법을 배워 A에서 C까지 가는 정책을 만들 수 있다 (p. 20).

#### Overestimation of Q-Value

A greedy policy can choose a poor action because its estimated $Q$ is too high. With a fixed dataset, the agent cannot try that action to collect corrective feedback. Reusing its optimistic value in later targets can compound the error (p. 22).

![An estimate of eight for action B makes it beat action A even though its true value is two units lower.](figures/14-overestimated-actions.svg)

*Reference — [Samsung Research on overestimation bias](https://research.samsung.com/blog/Fixing-overestimation-bias-in-continuous-reinforcement-learning)*

## Q-Learning Objective

데이터에서 드물거나 관측되지 않은 행동의 $Q$값이 과도하게 커지지 않도록 제약한다. 아래 식에서 로그 합 항은 높은 추정값에 불이익을 주고, 기록된 행동의 $Q$값을 빼는 항은 관측 빈도에 따라 그 불이익을 줄인다 (p. 24).

The discrete-action version of $\mathrm{CQL}(\mathcal H)$ minimizes

$$
\begin{aligned}
\mathcal L(\theta) ={}&\frac12\,\mathbb E_{\mathcal D}
  \big[(Q_\theta(s,a)-y)^2\big]\\
&+\alpha\,\mathbb E_{\mathcal D}
  \left[\log\sum_b e^{Q_\theta(s,b)}-Q_\theta(s,a)\right].
\end{aligned}
$$

The first term is bellman target. In the second term, $b$ ranges over all actions, while $a$ is the action recorded in the transitions.

The gradient of that term with respect to $Q(s,b)$ is:

$$
\alpha\left[
\underbrace{\frac{e^{Q(s,b)}}{\sum_c e^{Q(s,c)}}}_{\text{softmax weight from the current Q-values}}
-\underbrace{\hat\beta(b\mid s)}_{\text{frequency in the data}}
\right].
$$

- **High-valued unobserved action gets pushed down hard**: its logged frequency is zero, so it gets the full downward pressure from the softmax
- **Correcting relative optimism among actions**: even the frequency in the data exists, softmax of Q-value prevents from optimism

## Comparing with Behavior Clonning

Let there is the data of mixture, with medium experiences and expert experiences.

BC with medium + expert data performed much worse than CQL

With BC, the validation action MSE loss gets smaller by time, but CQL loss gets increased by time
- **Behavior Cloning** always learns the direction of average loss is decreasing
- **CQL** selectively learns from experts' experience, because simply the Q value is smaller than medium data. So the average loss is increasing, because of mismatch with medium experience

**CQL** performed well than **Behavior Cloning**

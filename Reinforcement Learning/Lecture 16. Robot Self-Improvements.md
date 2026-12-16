#### Limitation from Expert Demonstrations

**Expert rarely visit failure states**
- There is no way to learn how to recover when something goes wrong

**Collecting every recovery does not scale**

#### Experience Based Learning

1. **Start with demonstrations**: starting from imitation learning
2. **Learn from outcomes**: recursive self-improvement
3. **Go beyond the demonstrations**: through practice, robot can discover strategies that is never shown, or even outperform at the task

# $\pi^{\ast}_{0.6}$: a VLA that Learns From Experience

It uses imitation learning (pretained VLA) first, and using fine-tuning and learning from experience, to specialize to specific task.

It uses several processes to train:
1. **Pretrain**: Pretraining a value model and VLA
2. **Specialize**: Fine-tune the pretrained VLA on target-task demo
3. **Deploy**: deploy and record autonomous attempts, outcomes and optional expert corrections
4. **Refit and repeat**: train on accumulated data, and redeploy to improve the policy

## Pretraining

VLA model is pretrained with large human demonstrations, $\pi_0$

Value model is pretrained with large human demonstrations, with these value functions:
Let $x_t=(o_t,\ell)$ be the robot’s observation and language instruction, $T$ the final time step, and $y=1$ for a successful episode and $0$ for a failure. The reward charges one unit per step and adds a large penalty $C_{\mathrm{fail}}$ at failure. The undiscounted return from time $t$ is

$$
r_t=
\begin{cases}
-1 & t<T,\\
-C_{\mathrm{fail}}(1-y) & t=T,
\end{cases}
\qquad
G_t=\sum_{k=t}^{T}r_k=-(T-t)-C_{\mathrm{fail}}(1-y).
$$

To predict that return from $x_t$, a separate value model learns a distribution over 201 bins of task-normalized returns. If $b_t$ is the bin containing the observed return and $v_b$ is the value represented by bin $b$, the training loss and predicted value are

$$
\mathcal L_V(\phi) =-\mathbb E_{\tau\sim\mathcal D}
 \left[\sum_{t=0}^{T}\log p_\phi(b_t\mid x_t)\right],
\qquad
\widehat V_\phi(x_t)=\sum_{b=1}^{201}v_b\,p_\phi(b\mid x_t).
$$

Here, it turns a value function into action labels.
The advantage $A^\pi(x,a)=Q^\pi(x,a)-V^\pi(x)$ measures how much better taking action $a$ is than following the reference behavior from $x$. During post-training, RECAP estimates it by looking $N=50$ steps ahead in the same logged trajectory and then thresholds the estimate:

$$
\widehat A_t =\sum_{j=0}^{N-1}r_{t+j}
 +\widehat V_\phi(x_{t+N})-\widehat V_\phi(x_t),
\qquad
I_t=\mathbf 1\{\widehat A_t>\epsilon_\ell\}.
$$

- Binary Labeling

The same policy learns to model the logged action chunk $a_t$ both with and without the label. The paper writes the objective as

$$
\mathcal L_\pi(\theta)=
\mathbb E_{\mathcal D}\!\left[
-\log\pi_\theta(a_t\mid x_t)
-\alpha\log\pi_\theta(a_t\mid x_t,I_t)
\right].
$$

## Task-Specific Demonstration Fine-Tuning

Every demonstration chunk gets $I_t=1$, conveyed to the policy as “Advantage: positive.” The positive-conditioned part of the supervised objective is

$$
\mathcal L_{\mathrm{SFT}}^{(+)}(\theta) =
-\mathbb E_{(o_t,a_t)\sim\mathcal D_\ell^{(0)}}
\left[\log \pi_\theta(a_t\mid o_t,\ell,I_t=1)\right].
$$

## On-Robot Experience

Collect and retain rollouts, some episodes are fully autonomous, and an expert can take over briefly in others to demonstrate a recovery. Append the collected trajectories to the demonstrations and prior rounds, so $\mathcal D_\ell^{(k)}=\mathcal D_\ell^{(k-1)}\cup\mathcal D_{\mathrm{robot}}^{(k)}$. Both successes and failures provide training data.

Fit the value function with updated dataset

$$
r_t=
\begin{cases}
-1 & t<T,\\
0 & t=T \text{ and success},\\
-C_{\mathrm{fail}} & t=T \text{ and failure},
\end{cases}
\qquad
R_t=\sum_{u=t}^{T}r_u.
$$

With updated value function, relabel actions and fine-tune the policy with 50-step lookahead along the same trajectory

$$
\begin{aligned}
\widehat A_t^{(k)}
&=\sum_{u=t}^{t+49}r_u
  +V_\ell^{(k)}(o_{t+50})-V_\ell^{(k)}(o_t),\\[2pt]
I_t^{(k)}
&=
\begin{cases}
1 & \text{for an expert correction},\\
\mathbf 1\!\left[\widehat A_t^{(k)}>\epsilon_\ell\right]
  & \text{otherwise},
\end{cases}
\end{aligned}
$$

At deployment, the default is to request the positive behavior directly by sampling $a_t\sim\pi_\ell^{(k)}(\cdot\mid o_t,\ell,I_t=1)$. The critic supplies labels during training, and the deployed policy uses the fixed positive indicator.
#### Comparison

| Type                    | Offline Pre-Training            | Downstream SFT                      | Online RL                                     |
| ----------------------- | ------------------------------- | ----------------------------------- | --------------------------------------------- |
| Training data           | huge multi-robot demonstrations | specific task expert demonstrations | demo + robot experience + expert intervention |
| Value Function training | Monte Carlo                     | Monte Carlo                         | Monte Carlo                                   |
| Advantage               | (Return to go) - V              | Positive fixed                      | (50-step TD) - V                              |
| VLA training            | Advantage-conditioned           | Supervised fine-tuning              | Advantage conditioned                         |

#### Advantage Usage in Process

**During training**, the advantage is calculated with current state

**Expert corrections**, the advantage is marked positive always

**At deployment**, the advantage is fixed as positive

#### Contribution

**Better performance at task-specific**

**High thoughput (fast, accurate task completion)**

#### Limitation

**Offline-Pretraining**
**Downstream supervised fine-tuning**
**Learning from online experience**

Here, Repeated fine-tuning of full VLA is very expensive

# Residual Reinforcement Learning

The frozen VLA proposes a rough action, and residual actor correct that

The small residual action is only trained, and base VLA is frozen

The residual actor gets base action and state as input

#### Pros and Cons

**Pros**
- Can work across various VLA
- Lower online training cost
- Controlled exploration. Bounding residual action limits the exploratory around the base action

**Cons**
- Depends on base-policy quality
- Limited exploration of new strategies, other than base action
- Can be applied only if base policy can perform at least 50~60%

# Robot Harness

Robot harness connects a pretrained VLM to robot controls, without parameter updates

Harness is the software around VLM, repeating this process
- VLM chooses one action
- Controller executes it
- Sensors observe it, given to VLM recursively
- Here, the robot can also revise from experience

## Robot Harness

Robot harness can be divided into three parts:
- **Interactive task execution**
- **Memory management**
- **Experience Reflection**

### Interactive Task Execution

The VLM is given with the observation and proprioceptive state, task instruction such as system prompt.

The LLM can move the robot via calling **tools**

### Memory Management and Reflection

There are two agents:
- **Actor**: chooses the next primitive action with observation
- **Reflector**: After attempt, reflector diagnoses the outcome

The agent manages memory with these steps:
1. **Every Robot Step**, actor chooses the action with current prompt and progress summary
2. **After an attempt**, reflector combine past outcomes and fixes, shared lessons from other tasks, alongside the new trace and outcome. Manage the memory what matters and what to lose
3. **Next attempt**, actor chooses the action with revised prompt including conditions the reflector added

The agent can learn from a failed attempt with:
- **Diagnose of failures**
- **Write the condition and the action**
- **Reconcile it with past guidance**

#### Contributions and Limitations

**Contributions**
- a robot can improve across attempts without updating model weights

**Limitations**
- Inference time of a frontier model can dominate execution time
- token cost is a lot
- tasks require precise contact remain difficult
- waiting for next command can produce stop-and-go motion

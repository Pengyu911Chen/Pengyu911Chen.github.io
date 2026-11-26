---
layout: project
permalink: /projects/flow-policy-mpc/
title: "Learning Agile Flight with Actor-Critic MPC and Flow Policy Optimization"
project_meta: "Johns Hopkins 2026"
image: "/images/ACMPC_UAV/Task.png"
summary: "Johns Hopkins University, working with Prof.Joesph Moore"
---

This project trains a flow-based generative policy for agile quadrotor flight using Flow Policy Optimization (FPO). The policy does not output motor commands. It outputs the cost map of a differentiable MPC solver. Many different cost maps can lead to the same optimal action, so the distribution the policy must represent can be highly multimodal, while a standard Gaussian actor is built around a single mode. 

### The Task Design

The training task, shown in the figure above, is a Split-S-style dive inspired by dive-bombing. The quadrotor rolls inverted during forward flight, dives almost vertically, rolls back and pulls up, then continues forward. Each of the four stages has its own reward, and trigger points control the transitions. 

Translation and rotation are strongly coupled throughout, and the roll-flip and dive-flip were not part of the Split-S task in the original AC-MPC work. This work focuses on those two demanding transitions. I explicitly design a guidance trajectory that encourages the policy to fit both maneuvers smoothly, with the aim of bringing the FPV quadrotor's motion closer to the fluidity and precision of a skilled human racing pilot.


### Roll-Flip and Dive-Flip Reference Trajectory Design

The central challenge is to teach the FPV quadrotor to execute rolls during both level flight and a dive. In our experiments, learning these maneuvers from scratch using task rewards alone proved extremely difficult. Carefully designed roll-attitude reference trajectories therefore guide the policy toward learning both maneuvers.

The attitude reference is specified in closed form and is parameterized by normalized phase time $$s \in [0, 1]$$. Each rotation follows the sigmoid blending function

$$
\beta_\kappa(s) = \frac{1}{2}\left(1 + \tanh\big(\kappa(2s - 1)\big)\right),
$$

In Stage 1, with $$s_f = \mathrm{clip}\big((t - t_1)/T_f, 0, 1\big)$$, $$T_f = 0.8$$ s, and $$\kappa_f = 3.7$$, the reference is a pure roll about the body x-axis from level flight to the inverted attitude:

$$
\phi_{\mathrm{ref}}(s_f) = -\pi\,\beta_{\kappa_f}(s_f), \qquad
\mathbf{q}_{\mathrm{ref}}(s_f) = \left[\cos\frac{\phi_{\mathrm{ref}}}{2},\ \sin\frac{\phi_{\mathrm{ref}}}{2},\ 0,\ 0\right]^\top,
$$

$$
\omega_{x,\mathrm{ref}}(s_f) = -\frac{\pi \kappa_f}{T_f}\,\mathrm{sech}^2\big(\kappa_f(2s_f - 1)\big).
$$

In Stage 3, the reference departs from the inverted attitude $$[0, -1, 0, 0]^\top$$ along a one-parameter family of attitudes defined by the angle $$\gamma_{\mathrm{ref}}$$:

$$
\gamma_{\mathrm{ref}} =
\begin{cases}
\dfrac{\pi}{2}\,\beta_{\kappa_d}(s_d) & \text{phase 3a}, \\[6pt]
\dfrac{\pi}{2} & \text{phase 3b}, \\[6pt]
\dfrac{\pi}{2} + \dfrac{\pi}{4}\,\beta_{\kappa_d}(s_p) & \text{phase 3c},
\end{cases}
\qquad
\begin{bmatrix} q_{x,\mathrm{ref}} \\ q_{z,\mathrm{ref}} \end{bmatrix} =
\begin{bmatrix} -\cos(\gamma_{\mathrm{ref}}/2) \\ \sin(\gamma_{\mathrm{ref}}/2) \end{bmatrix},
$$

where $$\kappa_d = 2$$ and the phase variables $$s_d$$ and $$s_p$$ each span 0.8 s from the start of their phase. The reference trajectory is applied only in Stages 1 and 2 and serves solely as quaternion-based attitude guidance.



### Flow Policy Optimization

The policy is a conditional velocity field $$\mathbf{v}_\theta(\mathbf{y}^\tau, \tau; \mathbf{o}_t)$$ over cost maps $$\mathbf{y} \in \mathbb{R}^{d}$$, with $$d = 28T$$ for an MPC horizon $$T$$. During rollout, Gaussian noise is integrated from $$\tau = 1$$ to $$\tau = 0$$ in $$N_f$$ uniform Euler steps:

$$
\mathbf{y}^{\tau_{i+1}} = \mathbf{y}^{\tau_i} + (\tau_{i+1} - \tau_i)\,\mathbf{v}_\theta(\mathbf{y}^{\tau_i}, \tau_i; \mathbf{o}_t), \qquad \mathbf{y}^{1} \sim \mathcal{N}(\mathbf{0}, \mathbf{I}).
$$

A sigmoid bounds the result to give the sampled cost map $$\mathbf{y}_t$$, which parameterizes the quadratic cost terms $$(Q_k, p_k)$$. The differentiable MPC solver then computes a dynamically feasible plan under box constraints, and only the first control input is executed.

<figure class="sl-figure sl-figure--small">
  <img src="/images/ACMPC_UAV/framework.png" alt="Actor-critic framework in which an FPO-based actor generates the cost map for a differentiable MPC layer">
  <figcaption>The flow policy generates the cost map that the differentiable MPC layer optimizes.</figcaption>
</figure>

Flow matching trains the velocity field by regression along a linear path between the sample and noise, without computing a likelihood. For each stored cost map, the loss is estimated from $$N_{\mathrm{mc}}$$ noise and time samples:

$$
\hat{L}_{\mathrm{CFM},\theta}(\mathbf{y}_t; \mathbf{o}_t) = \frac{1}{N_{\mathrm{mc}}} \sum_{i=1}^{N_{\mathrm{mc}}} \frac{1}{d} \big\lVert \boldsymbol{\epsilon}_i - \hat{\boldsymbol{\epsilon}}_\theta \big\rVert_2^2, \qquad
\mathbf{y}^{\tau_i} = \tau_i\,\boldsymbol{\epsilon}_i + (1 - \tau_i)\,\mathbf{y}_t,
$$

where $$\hat{\boldsymbol{\epsilon}}_\theta = \mathbf{y}^{\tau_i} + (1 - \tau_i)\,\mathbf{v}_\theta(\mathbf{y}^{\tau_i}, \tau_i; \mathbf{o}_t)$$ is the noise reconstructed from the predicted velocity. This form equals the standard regression toward the target velocity $$\boldsymbol{\epsilon}_i - \mathbf{y}_t$$ with a weight of $$(1 - \tau_i)^2$$.

Exact likelihoods are expensive for flow models, so FPO replaces the PPO likelihood ratio with a proxy built from this loss, evaluated on the same samples for the old and current parameters:

$$
\hat{r}_{\mathrm{FPO}}(\theta) = \exp\Big(\mathrm{clip}\big(\hat{L}_{\mathrm{CFM},\theta_{\mathrm{old}}} - \hat{L}_{\mathrm{CFM},\theta},\ -3,\ 3\big)\Big).
$$

The policy then maximizes the clipped surrogate objective of PPO, with this proxy in place of the likelihood ratio and with $$\hat{A}_t$$ the estimated advantage:

$$
\max_\theta\ \mathbb{E}\Big[\min\big(\hat{r}_{\mathrm{FPO}}(\theta)\hat{A}_t,\ \mathrm{clip}(\hat{r}_{\mathrm{FPO}}(\theta), 1 - \epsilon_{\mathrm{clip}}, 1 + \epsilon_{\mathrm{clip}})\hat{A}_t\big)\Big].
$$

Lowering the loss on a high-advantage cost map raises the ratio, which makes that cost map more likely. The proxy follows from the evidence lower bound $$\mathrm{ELBO}_\theta = \log\pi_\theta - D_{\mathrm{KL}}^\theta$$, whose ratio differs from the true likelihood ratio only by a KL-dependent factor:

$$
r_{\mathrm{FPO}}(\theta) = \frac{\exp\big(\mathrm{ELBO}_\theta(\mathbf{y}_t \mid \mathbf{o}_t)\big)}{\exp\big(\mathrm{ELBO}_{\theta_{\mathrm{old}}}(\mathbf{y}_t \mid \mathbf{o}_t)\big)} = \frac{\pi_\theta(\mathbf{y}_t \mid \mathbf{o}_t)}{\pi_{\theta_{\mathrm{old}}}(\mathbf{y}_t \mid \mathbf{o}_t)} \cdot \frac{\exp\big(D_{\mathrm{KL}}^{\theta_{\mathrm{old}}}\big)}{\exp\big(D_{\mathrm{KL}}^{\theta}\big)}.
$$

The key training parameters are listed below.

| Parameter | Value |
|---|---|
| Flow integration steps \\(N_f\\) | 64 |
| Monte Carlo samples \\(N_{\mathrm{mc}}\\) | 16 |
| Surrogate clip \\(\epsilon_{\mathrm{clip}}\\) | 0.2 |
| Learning rate | \\(4 \times 10^{-4}\\) |
| Batch size | 128 |
| Epochs per update | 5 |
| Rollout steps per environment | 64 |
| Parallel environments | 16 |
| Total timesteps | \\(2 \times 10^{7}\\) |
| MPC horizon \\(T\\) | 5 |
| Maximum episode steps | 240 |

### Simulation Setup

I built an FPV-style quadrotor model in MuJoCo with parameters chosen to approximate a physical vehicle.

<figure class="sl-figure">
  <img src="/images/ACMPC_UAV/dynamic_model.png" alt="The MuJoCo quadrotor model with its rigid-body dynamics and physical parameters">
  <figcaption>The simulation model, rigid-body dynamics, and physical parameters.</figcaption>
</figure>

### Results

The policy completes the entire maneuver in simulation. Starting at 8 m altitude and 3 m/s forward speed, the quadrotor rolls to about -180°, dives roughly 5 m, recovers its attitude in a rapid pull-up, and continues in forward flight.

<figure class="sl-figure">
  <img src="/images/ACMPC_UAV/result.png" alt="The 3D trajectory with a 5 m dive stage, and roll and pitch over time with roll reaching minus 180 degrees">
  <figcaption>Generated trajectory (left) and attitude over time (right).</figcaption>
</figure>

Completing the harder maneuver came at a cost in speed and inference time, compared here with the reported AC-MPC results (Romero et al., 2023). The two tasks are different, so this is a reference point and not a direct benchmark. Although our speed metrics are lower than those reported in the original AC-MPC paper, the policy learns the two mandatory rolls in our modified Split-S task. In our experiments, the original AC-MPC approach did not learn both challenging roll maneuvers, whereas the adapted FPO approach achieved a degree of success in executing the two rolls and recovering its attitude.

| Method | Horizontal speed | Vertical speed | Training time | Inference time |
|---|---|---|---|---|
| AC-MPC | 6.51 m/s | 10.05 m/s | 39 h | 69.9 ms |
| AC-FPO-MPC (this work) | 2.5 m/s | 8 m/s | 24 h | 320 ms |


### Demo

<div class="sl-figure-row">
  <figure class="sl-figure">
    <video controls autoplay loop muted playsinline src="/images/ACMPC_UAV/demo1.mp4"></video>
    <figcaption>MuJoCo simulation, wide view.</figcaption>
  </figure>
  <figure class="sl-figure">
    <video controls autoplay loop muted playsinline src="/images/ACMPC_UAV/demo2.mp4"></video>
    <figcaption>MuJoCo simulation, close follow view.</figcaption>
  </figure>
</div>

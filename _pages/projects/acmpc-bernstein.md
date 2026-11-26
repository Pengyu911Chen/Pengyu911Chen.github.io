---
layout: project
permalink: /projects/acmpc-bernstein/
title: "Bernstein-Parameterized Cost Maps for Long Horizon Actor–Critic Model Predictive Control"
project_meta: "Johns Hopkins 2026"
image: "/images/ACMPC_SPLINE/pipeline.png"
image_max_width: "60rem"
summary: "Autonomous Control & Exploration at Johns Hopkins University"
---

Actor-Critic MPC (AC-MPC) puts a differentiable MPC solver inside a PPO actor. The network outputs the cost map of the MPC, and the solver turns that cost into a dynamically feasible action. This project keeps the PPO training scheme and the MPC layer unchanged and changes only one thing: **how the actor represents the cost map over the prediction horizon.** Instead of predicting every stage independently, the actor predicts a few Bernstein-polynomial control points per cost channel, $$c^Q_i$$ for the quadratic weights and $$c^r_i$$ for a position reference, as shown in the pipeline above. The central idea is that **the MPC's tracking weights and reference point should change across the prediction horizon smoothly.** 


### The Key Idea: Stage-Varying but Smooth Costs

There are two classic ways to set the cost map of an MPC, and each gets half of the picture right.

- **Stage-invariant costs** use the same $$Q$$ and reference at every stage. They are smooth but rigid: a single weight must trade off "react to what is right in front of me" against "end up in the right place," and the reference is one fixed point.
- **Per-stage costs**, as in the original AC-MPC, let every stage differ. They are expressive but unstructured: nothing ties stage $$k$$ to stage $$k+1$$, although both describe the same vehicle 0.05 s apart.

What a good planner needs lies in between. The weights should **vary across the horizon**, for example loose now, so the vehicle is free to maneuver, and tight near the end, so it arrives where it should, which is the role of a terminal cost in MPC theory. The reference should be a **point that moves along the horizon**, so the vehicle can be pulled along a curved detour instead of straight at the goal. And both should **vary smoothly**, because adjacent stages are almost the same physical state. Smoothness is not only a prior that shrinks the search space. It also keeps the cost consistent from one MPC re-solve to the next, so the optimizer is not chasing a different objective every steps.

**Bernstein polynomial representation** fixes all three problems listed above and gives exactly this structure. The cost of each channel becomes a smooth curve over the normalized horizon $$\tau \in [0, 1]$$, set by a few control points. The action dimension no longer depends on $$T$$, smoothness holds by construction, and the curve has well-behaved bounds.

### Bernstein Cost Maps

The degree-$$n$$ Bernstein basis is evaluated on the horizon grid $$\tau_k = k/(T-1)$$:

$$
B_j^n(\tau) = \binom{n}{j}\,\tau^j (1 - \tau)^{n-j}, \qquad j = 0, \dots, n.
$$

Each of the 14 Q-diagonal channels $$c$$ is a curve with $$n + 1$$ control points $$a_{c,j}$$. The control points are bounded by a tanh, and the curve is mapped into $$[q_{\min}, q_{\max}]$$ in log space, so Q stays strictly positive and can span four orders of magnitude:

$$
\ell_c(\tau_k) = \sum_{j=0}^{n} a_{c,j}\,B_j^n(\tau_k), \qquad a_{c,j} = b\,\tanh(\tilde a_{c,j}),
$$

$$
Q_c(\tau_k) = \exp\!\Big(\log q_{\min} + \alpha_c(\tau_k)\,\big(\log q_{\max} - \log q_{\min}\big)\Big), \qquad \alpha_c = \frac{\ell_c + b}{2b}.
$$

Bernstein polynomials have additional two properties that make them a good fit here:

- **Convex hull.** The basis functions are non-negative and sum to one, so the curve always lies inside the convex hull of its control points. Bounding the control points therefore bounds the entire cost curve, and Q can never leave $$[q_{\min}, q_{\max}]$$.
- **Endpoint interpolation.** $$\ell_c(0) = a_{c,0}$$ and $$\ell_c(1) = a_{c,n}$$. The first control point sets the cost of the current stage directly, and the last one acts as a terminal cost.


### What the Policy Learned: Rising, Smooth Weights

At initialization, every weight is the same flat value ($$Q \approx 10$$ for every channel and stage), so the network starts from a stage-invariant cost. After training, a consistent structure emerges that was never imposed:

- **Weights rise along the horizon.** In the second figure below, the position weight $$Q_{p_x}$$ grows from about $$10^2$$ at the current stage to about $$10^3$$ at the end of the horizon, $$Q_{p_y}$$ from about 4 to about 400, and the velocity weight $$Q_{v_x}$$ from about 0.3 to about 200. The policy keeps the near future loose, so the MPC can turn hard to get around the obstacle, and pins down the end of the horizon, a learned terminal cost.
- **The shape is consistent over time.** Also in the second figure, the decoded curves at different moments of one flight ($$t = 0$$ to $$1.6$$ s) shift in level as the vehicle approaches the goal but keep the same smooth, monotone shape. Successive MPC solves therefore see closely related objectives.
- **The per-stage actor shows no such structure.** Its weights fluctuate from stage to stage at every moment of the flight, so the stage-varying freedom it has is spent on noise rather than on a usable profile.

The first figure below shows the convex-hull property at work: each decoded curve stays inside the shaded hull of its five control points.

<figure class="sl-figure">
  <img src="/images/ACMPC_SPLINE/convex_hull_bernstein_polynomial.png" alt="Four decoded Q-weight curves over the 1.5 s horizon, each lying inside the convex hull of its five control points">
  <figcaption>Decoded Q weights stay inside the convex hull of their control points.</figcaption>
</figure>

The second figure follows the learned horizon profiles through one rollout and contrasts them with the unstructured, independently predicted stage costs of the original AC-MPC actor.

<figure class="sl-figure">
  <img src="/images/ACMPC_SPLINE/Benchmark.png" alt="Q weights over the horizon at five moments of a flight: smooth curves for the Bernstein actor and jagged per-stage values for the original AC-MPC actor, plus the position references">
  <figcaption>Bernstein (left column) vs. per-stage AC-MPC (right column) cost maps during one flight.</figcaption>
</figure>

### A Learned Reference Instead of a Learned Linear Term

The linear term is no longer predicted directly. The actor instead predicts a position-reference curve $$\bar{\mathbf{r}}(\tau)$$ with the same Bernstein basis (3 channels for x, y, and z), bounded by tanh into a workspace slightly larger than the flight area. The curve is then blended with the current position $$\mathbf{p}_0$$ so that the reference always starts where the vehicle is:

$$
\mathbf{r}(\tau_k) = (1 - \tau_k)\,\mathbf{p}_0 + \tau_k\,\bar{\mathbf{r}}(\tau_k).
$$

The full stage reference $$\mathbf{z}^{\mathrm{ref}}_k$$ combines this position with a fixed hover attitude, zero velocity, hover thrust, and zero body rates. The linear term then follows analytically, so that the reference is the minimizer of each stage cost:

$$
\tfrac{1}{2}\,\mathbf{z}^\top Q_k\,\mathbf{z} + \mathbf{p}_k^\top \mathbf{z}
\quad\text{with}\quad
\mathbf{p}_k = -Q_k\,\mathbf{z}^{\mathrm{ref}}_k
\quad\Rightarrow\quad
\arg\min_{\mathbf{z}} = \mathbf{z}^{\mathrm{ref}}_k.
$$

The reference is not tied to the goal. It is a cost attractor, not a commanded state, and PPO must learn where to place it from the task reward alone. At initialization it is a straight line from start to goal, which runs straight through the obstacle, so the detour has to be learned. After training, the actor bends this moving reference point to the side and uses the rising weights to decide how hard to pull toward it at each point of the horizon: weakly at first, firmly at the end. The weights and the reference work as a pair, one saying *where* the vehicle should be at each stage and the other saying *how much that matters*.

The bottom row of the second figure above shows the difference. The Bernstein references form smooth arcs that curve around the obstacle into the goal. The per-stage actor has no explicit reference; the targets implied by its cost, $$-p/Q$$ for each stage, scatter from stage to stage and do not trace a usable path.



### MuJoCo Simulation Setup

The quadrotor is simulated with rigid-body dynamics and a collective-thrust and body-rate (CTBR) action interface; the parameters approximate a 0.75 kg quadrotor.

<figure class="sl-figure">
  <img src="/images/ACMPC_SPLINE/dynamic_model.png" alt="The simulated quadrotor, its translational and rotational dynamics, and the physical parameters">
  <figcaption>The simulated quadrotor, its dynamics, and its physical parameters.</figcaption>
</figure>


### Task and Results

All actors use the same environment, reward, PPO settings, and differentiable MPC, and each was trained for 5 M steps; only the cost-map parameterization and horizon differ.

| Actor | Horizon | Action dimension | 100% evaluation success from | Flight time | Successful arrival in MuJoCo |
|---|---|---|---|---|---|
| Per-stage cost map (original AC-MPC) | 1.5 s (\\(T = 30\\)) | 840 | 3.44 M steps | ≈ 2.5 s | Yes |
| Per-stage cost map (original AC-MPC) | 0.25 s (\\(T = 5\\)) | 140 | 0.37 M steps | ≈ 0.8 s | No |
| **Bernstein cost map (this work)** | 1.5 s (\\(T = 30\\)) | **85** | **0.29 M steps** | ≈ 1.9 s | Yes |

All three actors eventually solve the task, so the difference is in sample efficiency. At the same 1.5 s horizon, the per-stage actor needs about 12× more samples than the Bernstein actor. Shortening its horizon to 0.25 s lets the per-stage actor learn quickly again, which points to the horizon-dependent action dimension as the bottleneck. The Bernstein actor keeps the long horizon at a short-horizon sample cost. On this simple task, the short-horizon baseline still flies the course faster; whether the long horizon pays off on harder tasks, such as tighter gaps or moving obstacles, is the next question I plan to test.

<figure class="sl-figure">
  <img src="/images/ACMPC_SPLINE/eval_traj.png" alt="Top-down view of five deterministic evaluation rollouts that curve around the 1 m obstacle into the goal ball, with speed and altitude over time">
  <figcaption>Bernstein actor, deterministic evaluation from five start positions: 5/5 successes, minimum obstacle clearance 0.77 m, altitude held within 0.2 m of 5 m.</figcaption>
</figure>

### MuJoCo Validation: Bernstein Spline Policy

The learned Bernstein policy is transferred to a high-fidelity MuJoCo FPV model with the same 0.752 kg mass, inertia, gravity, rotor layout, and 8.5 N per-motor thrust limit used by the training dynamics. The policy runs at 50 Hz while MuJoCo integrates the rigid-body dynamics at 250 Hz. In the matched deterministic rollout below, the Spline policy reaches the goal ball in 1.70 s without collision and keeps 0.785 m of minimum horizontal clearance from the obstacle surface.

<figure class="sl-figure">
  <video controls autoplay loop muted playsinline preload="metadata" src="/images/ACMPC_SPLINE/spline_mujoco.mp4"></video>
  <figcaption>Bernstein Spline policy in MuJoCo: 85 control steps (1.70 s), successful arrival, no collision, and 0.785 m minimum obstacle clearance.</figcaption>
</figure>

### Benchmark: Original Per-Stage AC-MPC Posted by ETH

The benchmark follows the original AC-MPC pipeline: PPO predicts an independent cost map for every MPC stage, and the differentiable MPC layer converts that horizon-wide cost into the collective-thrust and body-rate command. For a matched 1.5 s horizon with \(T=30\), the original actor outputs 840 cost parameters, compared with 85 Bernstein coefficients in the Spline actor.

<div class="sl-figure-row sl-figure-row--benchmark">
  <figure class="sl-figure">
    <img src="/images/ACMPC_SPLINE/benchmark_pipeline_acmpc_eth.png" alt="Pipeline of the original per-stage Actor-Critic MPC benchmark">
    <figcaption>Benchmark pipeline: the original AC-MPC actor predicts independent per-stage cost parameters before the differentiable MPC solve.</figcaption>
  </figure>
  <figure class="sl-figure">
    <video controls loop muted playsinline preload="metadata" src="/images/ACMPC_SPLINE/acmpc_mujoco.mp4"></video>
    <figcaption>Original AC-MPC benchmark in the same MuJoCo scene: 118 control steps (2.36 s), successful arrival, no collision, and 0.552 m minimum obstacle clearance.</figcaption>
  </figure>
</div>

### Matched MuJoCo Comparison

Both policies start from the same state, use the same \(T=30\), 1.5 s prediction horizon, and control the same FPV model through the same CTBR interface. The merged video synchronizes the two rollouts; after the Spline policy reaches the goal, its successful final frame remains visible while the benchmark completes its flight.

<figure class="sl-figure">
  <img src="/images/ACMPC_SPLINE/ACMPC_VS_SPLINE_TRAJ_EVAL.png" alt="Matched deterministic trajectories for the Bernstein Spline and original AC-MPC policies, with speed, body rate, and altitude plotted over time">
  <figcaption>Matched deterministic evaluation: the Bernstein Spline policy (blue) takes a wider, faster route around the obstacle, while the original AC-MPC benchmark (orange) follows a tighter and slower path.</figcaption>
</figure>

| Metric | Original AC-MPC | Bernstein Spline | Comparison |
|---|---:|---:|---:|
| Success / collision | Success / none | Success / none | Both complete safely |
| Time to goal | 2.36 s (118 steps) | **1.70 s (85 steps)** | 0.66 s faster (28%) |
| Minimum obstacle clearance | 0.552 m | **0.785 m** | 0.232 m more clearance (42%) |
| Final goal distance | 0.490 m | **0.449 m** | 0.042 m closer |
| Maximum speed | 2.86 m/s | **4.57 m/s** | Spline executes the more aggressive maneuver |

<figure class="sl-figure">
  <video controls autoplay loop muted playsinline preload="metadata" src="/images/ACMPC_SPLINE/acmpc_t30vs_spline_t30.mp4"></video>
  <figcaption>Matched MuJoCo comparison at \(T=30\): original per-stage AC-MPC (left) and the Bernstein Spline policy (right).</figcaption>
</figure>

In this matched rollout, the Bernstein representation is not only much lower-dimensional (85 outputs instead of 840) but also produces a faster and wider obstacle detour. It reaches the goal 28% sooner while increasing minimum obstacle clearance by 42%. Both controllers touch the available normalized-action and motor-force limits, so the comparison reflects aggressive closed-loop flight rather than a conservative low-speed advantage. These values summarize one deterministic rollout; the multi-start evaluation above remains the broader robustness result.

### Key Parameters

| Parameter | Value |
|---|---|
| MPC horizon \\(T\\) × step | 30 × 0.05 s (1.5 s) |
| Bernstein degree \\(n\\) | 4 (5 control points) |
| Q range \\([q_{\min}, q_{\max}]\\) | \\([0.1, 1000]\\), log space |
| Coefficient bound \\(b\\) | 4 |
| iLQR iterations per solve | 3 |
| Parallel environments | 32 |
| Rollout steps per environment | 256 |
| Batch size / epochs per update | 1024 / 5 |
| Learning rate | \\(1 \times 10^{-4}\\) |
| \\(\gamma\\) / GAE \\(\lambda\\) | 0.995 / 0.95 |
| PPO clip / target KL | 0.2 / 0.02 |


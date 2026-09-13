---
layout: project
permalink: /projects/deep-rl-micro-uav/
title: "Deep Reinforcement Learning for Micro-UAV low-level Controller"
project_meta: "2025 Preprint"
image: "/images/ppo_drone.jpg"
github_url: "https://github.com/Pengyu911Chen/The-Control-Strategy-of-QUAV-Based-on-Deep-Reinforcement-Learning"
summary: "A two-stage stochastic actor-critic controller for lightweight quadrotor tracking, combining PPO, Gaussian policies, mirror-symmetric learning, imitation guidance, and motor mixing."
focus:
  - "End-to-end low-level thrust and torque control for micro-UAV tracking"
  - "Two-stage PPO training with self-imitation and mirror-symmetric learning"
  - "Quaternion-based state representation and actuator-feasible motor mixing"
outputs:
  - "13-dimensional state input and 4-dimensional Gaussian action policy"
  - "MuJoCo Crazyflie 2.1 simulation with parallel rollout workers"
  - "Circular and helical waypoint-tracking evaluation"
---

This project develops a low-level neural controller for a lightweight quadrotor using deep reinforcement learning. The controller is trained directly through simulator interaction instead of relying on a conventional controller or a model-based warm start. The final policy outputs total thrust and body torques, which are converted into physically feasible motor speeds through a motor-mixing module.

The method uses a two-stage stochastic actor-critic pipeline. Stage I learns stable short-range tracking and hovering behavior under conservative action scaling. Stage II relaxes the maneuver constraints and uses the Stage I policy as an expert-like prior, allowing the controller to explore more aggressive lateral tracking while maintaining stability.

### Reinforcement Learning Objective

The control problem is modeled as a Markov decision process. A stochastic policy \(\pi_\theta(a \mid s)\) is optimized to maximize the expected discounted return:

$$
J(\theta)=\mathbb{E}_{\pi_\theta}\left[\sum_{t=0}^{\infty}\gamma^t r_t\right],
$$

with gradient-ascent update

$$
\theta_{k+1}=\theta_k+\alpha\nabla_\theta J(\theta_k).
$$

Using the policy-gradient theorem,

$$
\nabla_\theta J(\theta)=
\mathbb{E}_{\pi_\theta}\left[
\nabla_\theta \log \pi_\theta(a \mid s) Q^{\pi_\theta}(s,a)
\right].
$$

To account for the geometry of the policy distribution, the Fisher information matrix is

$$
F(\theta)=
\mathbb{E}_{\pi_\theta}\left[
\nabla_\theta\log\pi_\theta(a\mid s)
\nabla_\theta\log\pi_\theta(a\mid s)^\top
\right].
$$

The trust-region policy optimization surrogate is

$$
\max_\theta\;
\mathbb{E}_{s,a\sim\pi_{\theta_{\mathrm{old}}}}
\left[
\frac{\pi_\theta(a\mid s)}
{\pi_{\theta_{\mathrm{old}}}(a\mid s)}
A_{\pi_{\mathrm{old}}}(s,a)
\right],
$$

subject to

$$
\mathbb{E}_{s\sim\pi_{\theta_{\mathrm{old}}}}
\left[
D_{\mathrm{KL}}\left(
\pi_{\theta_{\mathrm{old}}}(\cdot\mid s)\Vert
\pi_\theta(\cdot\mid s)
\right)
\right]\le\delta.
$$

The KL constraint is locally approximated by

$$
\mathbb{E}\left[D_{\mathrm{KL}}(\pi_{\theta_{\mathrm{old}}}\Vert\pi_\theta)\right]
\approx
\frac{1}{2}
(\theta-\theta_{\mathrm{old}})^\top
F(\theta_{\mathrm{old}})
(\theta-\theta_{\mathrm{old}}).
$$

### State and Policy Representation

The network input contains 13 state values: three position-error terms, a four-element quaternion attitude representation, linear velocity, and angular velocity. Quaternions are used instead of Euler angles to avoid singularities and reduce high-frequency discontinuities in the learning signal.

A unit quaternion is

$$
q=\begin{bmatrix}q_w&q_x&q_y&q_z\end{bmatrix}^\top,
$$

and the angle-axis form is

$$
q=
\begin{bmatrix}
\cos\frac{\theta}{2}&
u_x\sin\frac{\theta}{2}&
u_y\sin\frac{\theta}{2}&
u_z\sin\frac{\theta}{2}
\end{bmatrix}^{\top}.
$$

The quaternion kinematics follow

$$
\dot{q}(t)=\frac{1}{2}\Omega(\omega(t))q(t).
$$

Under small-angle assumptions,

$$
q_v(t)\approx\frac{1}{2}\theta(t),\qquad
\dot{q}_v(t)\approx\frac{1}{2}\omega(t),
$$

and in the frequency domain,

$$
Q_v(j\omega)\approx\frac{1}{2}\frac{1}{j\omega}\Omega(j\omega),
$$

which gives the power spectral density relation

$$
\mathrm{PSD}_{q_v}(\omega)\approx
\frac{1}{4\omega^2}\mathrm{PSD}_{\omega}(\omega).
$$

The actor outputs a four-dimensional Gaussian policy:

$$
a\sim\pi(a\mid s)=\mathcal{N}(\mu(s),\Sigma),
$$

where

$$
\Sigma=
\begin{bmatrix}
\sigma_1^2&0&0&0\\
0&\sigma_2^2&0&0\\
0&0&\sigma_3^2&0\\
0&0&0&\sigma_4^2
\end{bmatrix},
\qquad
\mu(s)=\tanh(W_{\mathrm{out}}h(s)).
$$

Each action channel is sampled as

$$
a_i=\mu_i(s)+\sigma_i\epsilon_i,\qquad
\epsilon_i\sim\mathcal{N}(0,1).
$$

Both actor and critic use two hidden layers with 256 tanh units.

### Motor Mixer

The policy output is interpreted as desired total thrust and body torques \(u=[T,M_x,M_y,M_z]^\top\). These commands are mapped to motor squared speeds by

$$
\begin{bmatrix}
T\\M_x\\M_y\\M_z
\end{bmatrix}
=
M
\begin{bmatrix}
\omega_1^2\\\omega_2^2\\\omega_3^2\\\omega_4^2
\end{bmatrix},
$$

where

$$
M=
\begin{bmatrix}
C_t&C_t&C_t&C_t\\
C_tL&-C_tL&-C_tL&C_tL\\
-C_tL&-C_tL&C_tL&C_tL\\
-C_d&C_d&-C_d&C_d
\end{bmatrix}.
$$

The nominal allocation is

$$
\omega^2=M^{-1}u.
$$

If any command violates actuator bounds,

$$
\omega_i^2>\omega_{\max}^2
\quad\mathrm{or}\quad
\omega_i^2<0,
$$

a scaling factor is applied:

$$
s=\min\left(
\frac{\omega_{\max}^2-\omega_{\mathrm{ref}}}
{\max(\omega_{xy}^2)-\omega_{\mathrm{ref}}},
\frac{\omega_{\mathrm{ref}}}
{\omega_{\mathrm{ref}}-\min(\omega_{xy}^2)}
\right).
$$

The final motor speed is

$$
\omega_i=\sqrt{\max(0,\omega_i^2)}.
$$

### PPO, Value Function, and Auxiliary Losses

The critic estimates the GAE return

$$
\hat{R}_t=\hat{A}_t+V_\phi(s_t),
$$

and minimizes

$$
L_{\mathrm{critic}}=
\mathbb{E}\left[
\left(V_\phi(s_t)-\hat{R}_t\right)^2
\right].
$$

The PPO probability ratio is

$$
r_t(\theta)=
\frac{\pi_\theta(a_t\mid s_t)}
{\pi_{\theta_{\mathrm{old}}}(a_t\mid s_t)}.
$$

The clipped surrogate objective is

$$
L_{\mathrm{CLIP}}(\theta)=
\mathbb{E}_t
\left[
\min\left(
r_t(\theta)\hat{A}_t,
\mathrm{clip}(r_t(\theta),1-\epsilon,1+\epsilon)\hat{A}_t
\right)
\right].
$$

The combined optimization objective is

$$
L(\theta,\phi)=
L_{\mathrm{CLIP}}(\theta)
-\beta_{\mathrm{ent}}L_{\mathrm{ENT}}(\theta)
+c_{\mathrm{vf}}L_{\mathrm{VF}}(\phi).
$$

Mirror-symmetric learning augments rollouts with signed observation and action transformations:

$$
(o_t^{\mathrm{mir}},a_t^{\mathrm{mir}})
=(M_o o_t,M_a a_t),
$$

with the equivariance condition

$$
\pi(o)\approx M_a\pi(M_o o).
$$

The mirror loss is

$$
L_{\mathrm{mirror}}=
\left\lVert
\pi(o)-M_a\pi(M_o o)
\right\rVert_2^2.
$$

The second-stage imitation loss uses the frozen Stage I policy \(\pi_{\mathrm{base}}\):

$$
L_{\mathrm{imitation}}=
\mathbb{E}_{s\sim D}
\left[
\left\lVert
\pi_\theta(s)-\pi_{\mathrm{base}}(s)
\right\rVert^2
\right].
$$

The final actor objective is

$$
L_{\mathrm{actor}}^{\mathrm{total}}
=
L_{\mathrm{PPO}}
+\lambda_{\mathrm{mirror}}L_{\mathrm{mirror}}
+\lambda_{\mathrm{im}}L_{\mathrm{imitation}}.
$$

### Reward Design and Training

The reward encourages waypoint tracking, yaw stability, smooth actuation, safe attitude, and successful hover convergence:

$$
r_{\mathrm{pos}}=\exp(-5\lVert p-p_d\rVert^2),
\qquad
r_{\mathrm{yaw}}=\exp(-2\psi^2),
$$

$$
r_{\mathrm{smooth}}=\exp(-\lVert a_t-a_{t-1}\rVert).
$$

Roll and pitch are constrained by

$$
|\phi|\le\phi_{\max},\qquad |\theta|\le\theta_{\max},
$$

with \(\phi_{\max}=\theta_{\max}=45^\circ\). If either limit is exceeded,

$$
r_{\mathrm{tilt}}=-5.0,
$$

otherwise \(r_{\mathrm{tilt}}=0\). A terminal hover bonus is granted when

$$
\lVert p-p_d\rVert<0.07,\qquad \lVert\omega\rVert<0.1,
$$

giving

$$
r_{\mathrm{bonus}}=50.
$$

The total reward is

$$
R=
5r_{\mathrm{pos}}
+r_{\mathrm{yaw}}
+0.5r_{\mathrm{smooth}}
+r_{\mathrm{tilt}}
+r_{\mathrm{bonus}}.
$$

The simulation model is based on Crazyflie 2.1 in MuJoCo, with 8 parallel workers, 10,000 input-normalization steps, 4,000 training iterations, PPO clip ratio 0.2, discount factor \(\gamma=0.99\), GAE parameter \(\lambda=0.95\), entropy coefficient 0.01, mirror loss weight 1.0, and second-stage imitation loss weight 0.4.

Evaluation includes circular trajectory tracking and helical trajectory tracking. The controller is designed to maintain smooth high-frequency control at 100 Hz while achieving centimeter-level tracking accuracy in challenging waypoint-following maneuvers.

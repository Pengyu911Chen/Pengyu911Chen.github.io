---
layout: project
permalink: /projects/deep-rl-micro-uav/
title: "The Control Strategy of QUAV Based on Deep Reinforcement Learning"
project_meta: "2026 Preprint Workshop"
image: "/images/DL_UAV/Front_page.png"
github_url: "https://github.com/Pengyu911Chen/The-Control-Strategy-of-QUAV-Based-on-Deep-Reinforcement-Learning"
summary: "Tianjin University, working with Prof.Chaofang Hu"
---



Can one neural network replace the low-level controller of a quadrotor without borrowing stability from a classical controller during training? We propose a dual-stage, self-imitation reinforcement learning framework that uses no classical controller as a teacher. It achieves centimeter-level tracking accuracy, and we offer four recommendations for keeping training stable.

Quadrotor low-level tracking control is extremely action-sensitive. One poor action can amplify into a crash, and a crash gives the learner almost no useful gradient. Many existing methods therefore rely on a conventional controller or MPC for guidance during training as a teacher, which ties the learned policy to that teacher. This project removes the external teacher and makes the policy stabilize its own training.

### Pipeline

The actor maps a 13-dimensional state (position error, quaternion, linear and angular velocity) to a Gaussian distribution over total thrust and three body torques. A motor mixer, described below, converts four output commands into feasible motor speeds. Actor and critic are trained with PPO across 8 parallel simulation workers, using a Crazyflie 2.1 model as an example in MuJoCo.

<figure class="sl-figure">
  <img src="/images/DL_UAV/Framework.png" alt="Actor and critic networks, actor-critic iteration, and the parallel on-policy training loop">
  <figcaption>Actor-Critic networks and the on-policy training loop with parallel workers.</figcaption>
</figure>

### Four key design decisions make training process stable:

- **The policy teaches itself.** Stage I learns to reach a nearby waypoint with thrust and torque outputs scaled down by an order of magnitude, which keeps early training stable and easy. Stage II relaxes that limit for a harder lateral waypoint, using the frozen Stage I policy as the imitation reference to keep the early, high-variance phase stable and the training effective.
- **Symmetry is built into training.** A quadrotor's actuation is inherently symmetric about its rotation axes, so mirrored maneuvers should produce mirrored policy outputs. A left maneuver and a right maneuver form one such pair, and a mirror loss requires the policy to act consistently on both. This improves generalization across symmetric flight conditions without extra simulator interaction.
- **Attitude is represented by quaternions.** In learning-based methods, neural networks tend to learn smooth, low-frequency signals. Attitude is critical information for a UAV, so the quality of this input largely determines how well the policy learns. Unlike Euler angles, quaternions have no singularities. They also attenuate high-frequency gyro energy by roughly \\(1/\nu^2\\) at frequency \\(\nu\\), which gives the network a smoother signal to learn from.
- **Holding the thrust is priority during training.** Dynamic mixers have received little study in UAV research and are especially overlooked in learning-based methods. Yet power allocation is critical in the high-variance early phase of exploration, when a poor policy often pushes motor speeds into saturation and loss of control is the norm. Many studies treat attitude stabilization as the key. I argue that in learning-based methods, holding thrust matters most. Put simply, keeping the vehicle in the air comes first.

<div class="sl-figure-row sl-figure-row--equal">
  <figure class="sl-figure">
    <img src="/images/DL_UAV/self-imitation.png" alt="The frozen first-stage policy supervises the second-stage policy through an imitation loss">
    <figcaption>Self-imitation: the frozen Stage I policy guides Stage II.</figcaption>
  </figure>
  <figure class="sl-figure">
    <img src="/images/DL_UAV/mirror_learning.png" alt="A training action and its mirrored action on the simulated Crazyflie">
    <figcaption>Mirror learning: each action has a symmetric counterpart.</figcaption>
  </figure>
</div>


### Why Quaternions are better than Euler Angles

The choice of attitude input comes down to how its energy is distributed across frequency. Quaternion kinematics integrate the body rate:

$$
\dot{\mathbf{q}}(t) = \frac{1}{2}\,\Omega(\boldsymbol{\omega}(t))\,\mathbf{q}(t)
$$

For small attitude changes, the vector part of the quaternion is about half the rotation angle, so \\(\dot{\mathbf{q}}_v(t) \approx \tfrac{1}{2}\boldsymbol{\omega}(t)\\). In the frequency domain, this integration becomes a factor of \\(1/(j\nu)\\). Squaring its magnitude gives the power spectral density (PSD), which describes how signal energy is spread across frequency:

$$
\mathbf{Q}_v(j\nu) \approx \frac{1}{2}\cdot\frac{1}{j\nu}\,\mathbf{W}(j\nu)
\quad\Rightarrow\quad
\mathrm{PSD}_{q_v}(\nu) \approx \frac{1}{4\nu^2}\,\mathrm{PSD}_{\omega}(\nu)
$$

Here \\(\mathbf{W}(j\nu)\\) is the Fourier transform of the angular velocity. Disturbances such as turbulence appear mainly as high-frequency energy in the gyro signal, and this relation suppresses that energy by \\(1/\nu^2\\) in the quaternion. The result is a smooth input dominated by low frequencies, which neural networks fit more easily because of their spectral bias. Euler angles, by contrast, add discontinuities and high-frequency spikes near gimbal lock, which makes the learning problem harder.

The training results support this choice. Both runs below are Stage I training toward the waypoint (0.25, 0.25, 0.60). The Euler baseline also removes mirror learning.

<div class="sl-figure-row">
  <figure class="sl-figure">
    <img src="/images/DL_UAV/stage1_aligned.png" alt="Stage I training with quaternion input: reward climbs to about 17,500 and the vehicle settles near the waypoint on all three axes">
    <figcaption>Quaternion input, Stage I. Reward reaches about 17,500, and the vehicle settles within about 2 cm of the target on each axis.</figcaption>
  </figure>
  <figure class="sl-figure">
    <img src="/images/DL_UAV/stage1_Euler_aligned.png" alt="Stage I training with Euler-angle input: reward plateaus below about 1,850 and the position oscillates without reaching the waypoint">
    <figcaption>Euler-angle input without mirror learning, Stage I (3,000 iterations shown). Reward stays below about 1,850, and the position never settles.</figcaption>
  </figure>
</div>

The Euler curve looks steadier late in training, but only because it has plateaued. Under this reward definition, a policy that truly stabilizes the vehicle should hold above roughly 10,000, and the Euler baseline stays about an order of magnitude below the quaternion policy. 

### Why Train Altitude First, Then Large Lateral Offsets

A large lateral offset is the risky part of learning to fly. Reaching an off-axis waypoint requires large roll and pitch angles, and the vehicle must recover its attitude in advance as it approaches the target. If it explores aggressively and fails to recover, it can leave the flight boundary or crash. An early crash can also destabilize the simulator and produce invalid gradients.

Training therefore separates the two problems:

- **Stage I, altitude first.** The waypoint, such as (0.25, 0.25, 0.60), asks for a 0.5 m climb from the 0.1 m start height but only a small lateral move, so large attitude angles are not needed. With scaled-down actions, the policy learns stable thrust and hovering at the target altitude.
- **Stage II, large lateral offset.** The lateral target doubles to (0.50, 0.50, 0.60) and the action scaling is removed. The frozen Stage I policy acts as the imitation reference and keeps exploration near stable behavior. Its weight stays at 0.4 so that it does not dominate once the new policy begins to stabilize, and PPO's trust region continues to bound each update.

<div class="sl-figure-row">
  <figure class="sl-figure">
    <img src="/images/DL_UAV/stage1_aligned.png" alt="Stage I reward stays volatile until about iteration 3,300, with lateral position settling about 2 cm short of the 0.25 m target">
    <figcaption>Stage I. High reward arrives late, at around iteration 3,300, and x and y settle about 2 cm short of the target.</figcaption>
  </figure>
  <figure class="sl-figure">
    <img src="/images/DL_UAV/stage2_quaternion_aligned.png" alt="Stage II reward rises to about 15,000 by around iteration 700, with x and y settling at the 0.5 m target">
    <figcaption>Stage II with self-imitation and mirror-learning. Reward passes about 15,000 by around iteration 700, and x and y settle at the target.</figcaption>
  </figure>
</div>


### Motor Mixer: Holding Thrust First

The policy outputs a total thrust \\(T\\) and three body torques, but the vehicle can only execute four motor speeds. The mixer performs this conversion. Its core job is to **keep the commanded thrust intact when the motors run out of headroom**. This matters on a vehicle with a thrust-to-weight ratio of only 1.94, where hovering already uses about half of the available thrust. If saturation were simply clipped, a large torque command would also change the total thrust and the vehicle would lose altitude.

The wrench and the squared motor speeds are related by the allocation matrix, where \\(C_t\\) is the thrust coefficient, \\(C_d\\) the drag coefficient, and \\(L\\) the arm length:

$$
\begin{bmatrix} T \\ M_x \\ M_y \\ M_z \end{bmatrix}
=
\begin{bmatrix}
C_t & C_t & C_t & C_t \\
C_t L & -C_t L & -C_t L & C_t L \\
-C_t L & -C_t L & C_t L & C_t L \\
-C_d & C_d & -C_d & C_d
\end{bmatrix}
\begin{bmatrix} \omega_1^2 \\ \omega_2^2 \\ \omega_3^2 \\ \omega_4^2 \end{bmatrix}
$$

Pure thrust sets a reference level shared by all four motors, \\(\omega_{\mathrm{ref}}^2 = T/(4C_t)\\). The mixer then allocates control in order of priority:

**1. Roll and pitch.** It first solves the inverse mapping with \\(M_z = 0\\), which gives a preliminary command \\(\omega_{\mathrm{xy},i}^2\\) for each motor. If any motor would exceed \\(\omega_{\max}^2\\) or fall below 0, the torque part of the command is scaled around the reference by the largest factor that fits within the limits:

$$
s = \min\left(
\frac{\omega_{\max}^2 - \omega_{\mathrm{ref}}^2}{\max_i \omega_{\mathrm{xy},i}^2 - \omega_{\mathrm{ref}}^2},\;
\frac{\omega_{\mathrm{ref}}^2}{\omega_{\mathrm{ref}}^2 - \min_i \omega_{\mathrm{xy},i}^2}
\right)
$$

$$
\omega_i^2 = \omega_{\mathrm{ref}}^2 + s\left(\omega_{\mathrm{xy},i}^2 - \omega_{\mathrm{ref}}^2\right)
$$

The roll and pitch deviations sum to zero across the motors, so scaling them does not change \\(\sum_i \omega_i^2\\). Total thrust therefore stays at \\(T\\) for any \\(s\\), as long as the commanded thrust is feasible. Saturation gives up some torque while thrust is held, and roll and pitch keep the ratio the policy requested.

**2. Yaw.** Yaw torque is added only if roll and pitch did not saturate the motors, and a second scaling factor keeps it within the remaining headroom. Yaw is last because it is the weakest control axis on a quadrotor and the least urgent for staying in the air.

**3. Motor speeds.** Finally, non-negativity is enforced and the speeds are recovered:

$$
\omega_i = \sqrt{\max\left(0,\ \omega_i^2\right)}
$$

The result is a clear order of priority, thrust, then roll and pitch, then yaw, and the motor commands are always physically realizable.

### Results

The controller was tested on two trajectories it had not been trained to follow directly:

- **Circle, 0.5 m radius:** the vehicle starts at the origin with no take-off segment and flies straight to the first waypoint. It settles with only slight oscillation and continues tracking.
- **Helix:** the radius grows at a fixed angular velocity, so linear speed keeps rising. The controller holds its altitude through this phase.

<figure class="sl-figure">
  <img src="/images/DL_UAV/results.png" alt="3D plots of the actual and target trajectories for the circular test on the left and the helical test on the right, with the actual path closely following the target">
  <figcaption>Trajectory validation for the circle (left) and helix (right). The solid blue line is the actual trajectory, and the dashed red line is the target.</figcaption>
</figure>

Overall, it achieves centimeter-level tracking at 50 Hz with smooth control outputs.

<figure class="sl-figure">
  <img src="/images/DL_UAV/benchmark.png" alt="Trajectory plots for the proposed controller, a closed-loop PID tracker, and a published PD plus TRPO result">
  <figcaption>Qualitative comparison with closed-loop PID and a published PD + TRPO result (Hwangbo et al., 2017). The setups and trajectories are not identical.</figcaption>
</figure>



### Hardware Deployment Running Test Demo

<figure class="sl-figure">
  <img src="/images/DL_UAV/hardware.png" alt="A hand-held FPV quadrotor with onboard computer, and several multirotors flying outdoors">
  <figcaption>Flight platforms used for testing.</figcaption>
</figure>

<figure class="sl-figure">
  <video controls playsinline preload="metadata" src="/images/DL_UAV/test_hover.mp4"></video>
  <figcaption>Outdoor formation flight test. The low-level tracking controller on the vehicles is my learning-based controller.</figcaption>
</figure>

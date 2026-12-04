---
permalink: /
title: "Pengyu Chen"
excerpt: ""
layout: home
redirect_from:
  - /about/
  - /about.html
---

<div class="sl-site">
  <nav class="sl-nav">
    <div class="sl-nav__brand">
      <img src="/images/yeah.jpg" alt="Pengyu Chen">
      <h1>Pengyu Chen</h1>
    </div>
    <div class="sl-nav__links">
      <a href="#home">Home</a>
      <a href="#research">Research</a>
      <a href="#research-infrastructure">Research Infrastructure</a>
      <a href="#invited-talk">Invited Talk</a>
    </div>
  </nav>

  <main>
    <section id="home" class="sl-section sl-hero">
      <div class="sl-hero__row">
        <img class="sl-hero__photo" src="/images/yeah.jpg" alt="Pengyu Chen">

        <div class="sl-hero__content">
          <h2>Pengyu Chen</h2>

          <div class="sl-contact">
            <a href="mailto:pchen95@jh.edu" aria-label="Email">
              <span class="sl-icon">✉</span>
              <span>pchen95@jh.edu</span>
            </a>
            <a href="https://github.com/Pengyu911Chen" aria-label="GitHub">
              <span class="sl-icon">GH</span>
              <span>GitHub</span>
            </a>
            <a href="https://www.linkedin.com/in/pengyu-chen-1bb20a365" aria-label="LinkedIn">
              <span class="sl-icon">in</span>
              <span>LinkedIn</span>
            </a>
            <a href="https://space.bilibili.com/360152765" aria-label="Bilibili">
              <span class="sl-icon">B</span>
              <span>Bilibili</span>
            </a>
          </div>

          <p>
            Hi, I'm Pengyu Chen (陈鹏宇). I am currently an M.S.E. student in Electrical and Computer Engineering at Johns Hopkins University, where I am affiliated with the Autonomous Control and Exploration Lab at the Laboratory for Computational Sensing and Robotics (LCSR) under the mentorship of Prof. Abhishek Cauligi.
          </p>

          <p>
            My research focuses on <strong>autonomous aerial robotics</strong>, with an emphasis on <strong>learning-based control</strong>, <strong>real-time decision-making</strong>, and <strong>spatial reasoning</strong>.
          </p>

          <p>
            Building an EDI like the one in <em>Stealth</em> would definitely be incredibly cool!
          </p>
        </div>
      </div>

      <div class="sl-profile-details">
        <div class="sl-detail-card">
          <h3>Education</h3>
          <ul>
            <li><span>2025 06</span> Johns Hopkins University, M.S.E. in Electrical and Computer Engineering (ECE), Baltimore, MD, USA.</li>
            <li><span>2021 09</span> Tianjin University, B.Eng. in Electrical Engineering and Automation, Tianjin, China.</li>
          </ul>
        </div>

        <div class="sl-detail-card">
          <h3>Research Experience</h3>
          <ul>
            <li><span>2025 12</span> Graduate Research Assistant, supervised by Prof. Abhishek Cauligi, ACE Lab, Johns Hopkins University, USA.</li>
            <li><span>2025 01</span> Undergraduate Research Assistant, supervised by Prof. Chaofang Hu, Tianjin University, Tianjin, China.</li>
            <li><span>2024 06</span> Research Assistant, Institute of Automation, Chinese Academy of Sciences (CAS), Complex Decision Intelligence Laboratory, Beijing, China.</li>
            <li><span>2023 09</span> Undergraduate Project Manager, supervised by Prof. Jidong Wei, Tianjin University, Tianjin, China.</li>
          </ul>
        </div>
      </div>

      <div class="sl-overview">
        <div class="sl-interests">
          <h3>Research Interests:</h3>
          <div class="sl-tags">
            <span>Autonomous UAVs</span>
            <span>Spatial Reasoning</span>
            <span>Real-time Decision-Making</span>
            <span>Learning-based Control</span>
            <span>Physical AI</span>
          </div>
        </div>
      </div>
    </section>

    <section id="research" class="sl-section">
      <h3 class="sl-section__title">Selected Research Projects</h3>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/Spato-Semantic%20Exploration/frontpage.png" alt="Unified Spatio-Semantic Scene Graph of Convex Polytopes for Autonomous UAV Exploration">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/3d-spatial-reasoning/" target="_self">Unified Spatio-Semantic Scene Graph of Convex Polytopes for Autonomous UAV Exploration</a></h4>
          <p class="sl-muted">JHU ACE LAB 2026 · M.S.E. Thesis</p>
          <p class="sl-muted">Manuscript in preparation for IROS 2027</p>
          <p>Could we encode what a robot needs to know about the world on its boundaries? Inspired by the idea of encoding information about black holes on a lower-dimensional boundary, I explore a boundary-centered representation of free space.</p>
          <p>I developed a unified robotic autonomy framework that integrates geometric perception, collaborative edge–cloud foundation-model reasoning, spatio-semantic mapping, autonomous exploration, and motion planning in unknown indoor environments.</p>
        </div>
      </div>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/ACMPC_UAV/framework.png" alt="Learning Agile Flight with Actor-Critic MPC and Flow Policy Optimization">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/flow-policy-mpc/" target="_self">Learning Agile Flight with Actor-Critic MPC and Flow Policy Optimization</a></h4>
          <p class="sl-muted">JHU AIRO LAB 2026</p>
          <p>Inspired by Gibbs distributions and their probabilistic view of complex systems, I explore whether a policy can represent several distinct preferences for a given state as a multimodal distribution. Let's make the cost-map distribution more diverse!</p>
          <p>A flow-based generative policy produces multimodal cost maps for a differentiable MPC solver, completing full roll-flip and dive-flip maneuvers with an FPV quadrotor in MuJoCo simulation.</p>
        </div>
      </div>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/ACMPC_SPLINE/pipeline.png" alt="Bernstein-Parameterized Cost Maps for Long Horizon Actor–Critic Model Predictive Control">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/acmpc-bernstein/" target="_self">Bernstein-Parameterized Cost Maps for Long Horizon Actor–Critic Model Predictive Control</a></h4>
          <p class="sl-muted">JHU ACE LAB 2026</p>
          <p>Does a longer MPC horizon have to mean a much larger action space? What if we could describe how costs evolve through space and time with a compact, smooth curve? Geometric representations offer inspiration for this approach.</p>
          <p>I developed a Bernstein-polynomial parameterization of horizon-varying MPC cost maps, jointly learning smooth tracking weights and position references.</p>
        </div>
      </div>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/ppo_drone.jpg" alt="The Control Strategy of QUAV Based on Deep Reinforcement Learning">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/deep-rl-micro-uav/" target="_self">The Control Strategy of QUAV Based on Deep Reinforcement Learning</a></h4>
          <p class="sl-muted">Tianjin University 2025 Senior Design</p>
          <p>I developed a two-stage self-imitation learning framework: a policy for tracking large lateral waypoint transitions learns by imitating a hover policy trained in the first stage.</p>
          <p>I also proposed a dynamic motor mixer that prioritizes thrust over attitude stabilization and tracking accuracy when motors saturate during training. More consistent thrust delivery improves early-stage sample efficiency and accelerates training.</p>
          <a class="sl-action-link" href="https://github.com/Pengyu911Chen/The-Control-Strategy-of-QUAV-Based-on-Deep-Reinforcement-Learning" target="_blank" rel="noopener noreferrer">
            <i class="fab fa-github" aria-hidden="true"></i>
            GitHub
          </a>
        </div>
      </div>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/microwave.png" alt="Microwave Sensing Mechanism of Water Content in Oil-Water Two-Phase Flow using Electromagnetic Metamaterials">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/microwave-sensing/" target="_self">Microwave Sensing Mechanism of Water Content in Oil-Water Two-Phase Flow using Electromagnetic Metamaterials</a></h4>
          <p class="sl-muted">Tianjin University 2025</p>
          <p>Microwave photonic-crystal resonant sensing project for water-holdup estimation in oil-water two-phase flow through bandgap shifts and transmission-loss bandwidth features.</p>
        </div>
      </div>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/STM32/overview.png" alt="STM32 Micro-controller for Driving simulation">
        </div>
        <div class="sl-project__content">
          <h4><a href="/projects/stm32-driving-simulation/" target="_self">STM32 Micro-controller for Driving simulation</a></h4>
          <p class="sl-muted">The Simulation Innovation Application Competition (SIAC)</p>
          <p>Lightweight driving simulator in which dual STM32 controllers send driver commands over a serial link to a vehicle model in a 3D Simulink environment.</p>
        </div>
      </div>

    </section>

    <section id="research-infrastructure" class="sl-section">
      <h3 class="sl-section__title">Research Infrastructure Development</h3>

      <div class="sl-project">
        <a class="sl-project__image" href="/projects/robodrome-flight-test-stack/">
          <img src="/images/RobodromeStack/Frontpage.jpg" alt="Flight test platform at Hopkins Stieff Robodrome" loading="lazy">
        </a>
        <div class="sl-project__content">
          <h4><a href="/projects/robodrome-flight-test-stack/"><em>Flight Test Stack</em> in Hopkins Stieff Robodrome</a></h4>
          <p class="sl-muted">Johns Hopkins University</p>
          <p>Robodrome reconstruction and obstacle-avoidance development, including voxel maps, ESDF-based maps, safety-margin annotation, and convex-polytope safe corridors, alongside D455 camera assembly and calibration on a DIY drone.</p>
        </div>
      </div>
    </section>

    <section id="invited-talk" class="sl-section">
      <h3 class="sl-section__title">Invited Talk</h3>

      <div class="sl-project">
        <div class="sl-project__image">
          <img src="/images/invited_talk_micro.jpg" alt="Microwave sensor for multiphase flow">
        </div>
        <div class="sl-project__content">
          <h4><a href="/talks/microwave-sensor-multiphase-flow/" target="_self">Microwave sensor for multiphase flow</a></h4>
          <p class="sl-muted">Sichuan University 2024</p>
          <p>Invited guest lecture on microwave photonic-crystal sensing for multiphase-flow measurement, covering sensing antenna design, resonant cavities with photonic-crystal inserts, measurement software development, and reinforcement-learning-based optimization of periodic photonic-crystal structures using COMSOL.</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="sl-footer">
    © 2026 Pengyu Chen. All Rights Reserved.
  </footer>
</div>

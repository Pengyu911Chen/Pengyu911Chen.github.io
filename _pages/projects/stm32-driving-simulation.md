---
layout: project
permalink: /projects/stm32-driving-simulation/
title: "STM32 Micro-controller for Driving simulation"
project_meta: "The Simulation Innovation Application Competition (SIAC)"
image: "/images/STM32/overview.png"
summary: "Tianjin University, working with Prof.Xi Chen"
---

Driving simulators support driving-behavior studies, vehicle-dynamics testing, and the validation of autonomous-driving algorithms without road testing. This team project developed a lightweight simulator for students and first-time users, in which STM32 controllers send driver commands to a vehicle model running in a 3D Simulink environment. The system was validated through Proteus and MATLAB co-simulation.

### Controller Design

The controller uses two STM32F103C8T6 microcontrollers, developed with STM32CubeMX, Keil, and the HAL library. Push buttons trigger falling-edge external interrupts: PA0-PA2 select left, center, and right steering, while PA3 and PA4 command forward motion and braking. Commands are sent to Simulink over USART1 (PA9/PA10) at 9600 baud with 8 data bits, no parity, and 1 stop bit. Each controller also drives an OLED display over I2C (PB6/PB7).

<figure class="sl-figure" style="max-width: 48rem;">
  <img src="/images/STM32/hardware%20framework.png" alt="Proteus schematic with two STM32F103C8 controllers, two I2C OLED displays, two serial COMPIM ports, and five push buttons with pull-up resistors">
  <figcaption>Proteus schematic of the dual-controller system.</figcaption>
</figure>

The two controllers run the same program but execute different sections: one handles steering, and the other handles forward motion and braking. This division allows a steering command to be sent while the longitudinal command stream remains stable.

### Vehicle Simulation

The vehicle model builds on the Simulink scene interrogation reference application, with a Virtual Mcity scene as the 3D environment. It combines a 3-DOF dual-track vehicle body, combined-slip wheel models, and kinematic steering. The Serial Receive block passes incoming data to a processing stage that produces the acceleration and steering inputs, and an added inertial delay approximates the response of a real vehicle.

<figure class="sl-figure" style="max-width: 48rem;">
  <img src="/images/STM32/dynamic%20simualtion.png" alt="Simulink model with controls, a steering, powertrain, and 3-DOF dual-track vehicle dynamics section, sensors, and 3D scene displays">
  <figcaption>Simulink model of the vehicle dynamics, sensors, and 3D scene.</figcaption>
</figure>

### Real-Time Limitations

Latency is the main limitation of the system. OLED updates remain slow even at the highest I2C speed, and the linear ramp used for gradual steering lengthens program execution. Delays were reduced by simplifying blocking sections and calculating the remaining delays precisely. Accelerating the simulation in MATLAB offers a further option, but its parameters must be rescaled accordingly.

### Demo

<figure class="sl-figure">
  <video controls autoplay loop muted playsinline src="/images/STM32/Demo.mp4"></video>
  <figcaption>Proteus co-simulation (left) controlling the vehicle in the 3D scene, shown in chase and onboard camera views (right).</figcaption>
</figure>

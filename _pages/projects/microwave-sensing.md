---
layout: project
permalink: /projects/microwave-sensing/
title: "Microwave Sensing Mechanism of Water Content in Oil-Water Two-Phase Flow using Electromagnetic Metamaterials"
project_meta: "Tianjin University 2025"
image: "/images/microwave.png"
summary: "A microwave resonant sensing project for estimating water holdup in oil-water two-phase flow through photonic-crystal bandgap shifts and transmission-loss features."
focus:
  - "Two-dimensional microwave photonic-crystal resonant cavity insert"
  - "Bandgap and transmission-loss response under changing dielectric constants"
  - "Frequency-shift and bandwidth-based inversion of water holdup"
outputs:
  - "Numerical analysis of woodpile, perforated-plate, and honeycomb inserts"
  - "Flow-field and electromagnetic-field regulation strategy"
  - "Water-cut inversion method for oil-water two-phase flow"
---

This project investigates how electromagnetic metamaterial structures can improve microwave measurement of water content in oil-water two-phase flow. As project manager, I worked on a microwave resonant-cavity sensing scheme based on a two-dimensional photonic-crystal insert, under the guidance of Prof. Bin Deng and Prof. Jidong Wei at Tianjin University.

The central idea is to use a periodic insert to regulate both the flow field and the electromagnetic field inside the pipeline. Compared with conventional sensing structures, the photonic-crystal insert helps reduce non-uniform fluid distribution, increases field concentration near the central measurement region, and makes the transmission spectrum more sensitive to the water-cut-dependent dielectric response of the medium.

### Sensing Mechanism

Oil and water have distinct dielectric constants, so changes in water holdup alter the effective electromagnetic properties of the mixed medium. In the resonant sensing structure, these property changes appear as measurable shifts in the microwave photonic-crystal band structure, especially through the frequency location and bandwidth of bandgaps. In transmission measurements, the bandgaps are observed as attenuation intervals in the transmission-loss spectrum.

The project uses this relationship to infer water cut from spectral features:

- Higher water content changes the effective dielectric constant of the oil-water medium.
- The dielectric-constant variation shifts the bandgap distribution of the photonic crystal.
- The resulting frequency shift and bandwidth change are extracted from broadband S-curve measurements or fixed-frequency high-attenuation responses.
- These features are mapped back to water holdup through an inversion algorithm.

### Structure Design

To improve sensitivity and stability, several insert structures were designed and simulated, including woodpile, perforated-plate, and honeycomb configurations. Their effects were evaluated through numerical simulation of the Brillouin-zone bandgap distribution under different dielectric constants.

The design objective was twofold: first, to obtain a more uniform oil-water dispersion inside the sensing region; second, to focus the microwave electric-field strength in the center of the pipeline, where the measured medium provides the strongest and most representative electromagnetic response.

### Inversion Strategy

The measurement algorithm is based on the correlation between the oil-water effective dielectric constant and the photonic-crystal bandgap response. By tracking both the center-frequency shift and the bandwidth variation of the attenuation interval, the method supports stable wide-range water-cut estimation with improved resolution.

This work also supports a manuscript titled "Measurement Water Holdup in Oil-in-Water Flows Using Resonant Sensor with Microwave Photonic Crystals" for IEEE Transactions on Instrumentation and Measurement, where I served as independent first author.

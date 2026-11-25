---
layout: project
permalink: /projects/microwave-sensing/
title: "Microwave Sensing Mechanism of Water Content in Oil-Water Two-Phase Flow using Electromagnetic Metamaterials"
project_meta: "Research Project Funded by Sinopec 2024-2025"
image: "/images/microwave.png"
summary: "Tianjin University, working with Prof.Jidong Wei and Prof.Ningde Jin"
---

This project investigates how electromagnetic metamaterial structures can improve microwave measurement of water hold-up in oil-water two-phase flow. As project manager, I worked on a microwave resonant-cavity sensing scheme based on a two-dimensional photonic-crystal insert, under the guidance of Prof. Jidong Wei and Prof. Ningde Jin at Tianjin University.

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

The computed band structure of a honeycomb lattice along the Γ-X-M-Γ path exhibits three complete TM bandgaps, at normalized frequencies of approximately 0.37-0.44, 0.52-0.60, and 0.71-0.86. The TE bands traverse these intervals, so the gaps are specific to TM polarization.

<figure class="sl-figure" style="max-width: 48rem;">
  <img src="/images/Microwave/Bandstructure.png" alt="TE and TM photonic band structure of a honeycomb lattice with three shaded TM bandgaps, above photographs of the fabricated inserts and of the experimental setup with a resonant sensor, vector network analyzer, and high-speed camera">
  <figcaption>Computed TE (red) and TM (blue) band structure with the TM bandgaps shaded (top), the fabricated inserts (bottom left), and the experimental setup (bottom right).</figcaption>
</figure>

### Measured Transmission Response

The transmission coefficient \\(S_{21}\\) was measured from 2.5 to 5.0 GHz with the pipe filled entirely with water or entirely with oil, both with and without each insert. The two single-phase conditions represent the limiting cases of the water-holdup range.

<figure class="sl-figure">
  <img src="/images/Microwave/result.png" alt="Measured S21 curves from 2.5 to 5.0 GHz for all-water and all-oil conditions with and without Insert B (top) and Insert A (bottom), with the attenuation bands annotated">
  <figcaption>Measured \(S_{21}\) under all-water and all-oil conditions with and without Insert B (top) and Insert A (bottom). Insets show the two inserts and the assembled sensor.</figcaption>
</figure>

The two inserts produce distinct responses. With the perforated Insert B, attenuation bands appear at frequencies that depend on the medium: the all-oil curve shows dips near 4.14 and 4.64 GHz with a depth of about 24 dB, whereas the all-water curve shows a dip near 4.25 GHz with a depth of about 18 dB. This separation provides the frequency-shift feature used for sensing. With Insert A, the response is instead selective in magnitude: between approximately 2.6 and 3.4 GHz, the insert lowers the all-water transmission by about 8 dB relative to the empty sensor, whereas the all-oil curve remains close to its reference.

### Inversion Strategy

The measurement algorithm is based on the correlation between the oil-water effective dielectric constant and the photonic-crystal bandgap response. By tracking both the center-frequency shift and the bandwidth variation of the attenuation interval, the method supports stable wide-range water-cut estimation with improved resolution.

### Demo

This video is not a test under mixed oil-water operating conditions; those recordings cannot be published online because they contain confidential project information. Instead, it demonstrates how the bandgap response of a three-dimensional diamond-lattice photonic crystal appears on a vector network analyzer. The specimen is an enlarged version of the periodic structure, so its first bandgap falls below 10 GHz. The pronounced tapered attenuation region in the video corresponds to attenuation within the first photonic bandgap.
<figure class="sl-figure" style="max-width: 48rem;">
  <video controls autoplay loop muted playsinline src="/images/Microwave/bandwith%20demo.mp4"></video>
  <figcaption>Experimental demonstration of the change in band structure.</figcaption>
</figure>

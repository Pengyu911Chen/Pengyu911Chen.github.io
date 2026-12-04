---
layout: project
permalink: /projects/robodrome-flight-test-stack/
title: "Development: Flight Test Stack in Hopkins Stieff Robodrome"
project_meta: "Research Infrastructure · Johns Hopkins University"
image: "/images/RobodromeStack/image.png"
image_max_width: "78rem"
summary: "Flight test infrastructure at Hopkins Stieff Robodrome."
back_href: "/#research-infrastructure"
back_label: "Back to Research Infrastructure"
overview_title: "My Contributions"
---

I am responsible for reconstructing the Robodrome environment and developing the obstacle-avoidance modules for the flight test stack. My work includes:

- **Environment reconstruction:** reconstructing the Robodrome and producing its Gaussian Splatting rendering.
- **Mapping and obstacle avoidance:** developing voxel maps and Euclidean Signed Distance Field (ESDF)-based maps, annotating safety margins, and developing convex polytopes for safe flight corridors.
- **Camera integration:** assembling and mounting the Intel RealSense D455 camera on a DIY drone and performing camera calibration.

### Gaussian Splatting Reconstruction

The video below shows a Gaussian Splatting rendering of our Robodrome reconstruction.

<figure class="sl-figure">
  <video controls loop muted playsinline preload="metadata" aria-label="Gaussian Splatting rendering of Hopkins Stieff Robodrome">
    <source src="/images/RobodromeStack/gaussian-splatting-web.mp4" type="video/mp4">
    <a href="/images/RobodromeStack/gaussian-splatting-web.mp4">Watch the Robodrome reconstruction video</a>.
  </video>
  <figcaption>Gaussian Splatting rendering of Hopkins Stieff Robodrome.</figcaption>
</figure>

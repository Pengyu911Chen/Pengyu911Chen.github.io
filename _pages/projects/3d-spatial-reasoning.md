---
layout: project
permalink: /projects/3d-spatial-reasoning/
title: "Unified Spatio-Semantic Scene Graph of Convex Polytopes for Autonomous UAV Exploration"
project_meta: "Johns Hopkins 2026 · M.S.E. Thesis"
image: "/images/Spato-Semantic%20Exploration/frontpage.png"
image_max_width: "60rem"
summary: "Autonomous Control & Exploration Lab at Johns Hopkins University "
---

Autonomous exploration and navigation have to do three things at once: decide where to go next, fly there safely, and remember what it has seen in a form it can reason over later. A typical system solves each task on its own map: an occupancy or distance map for collision checking, frontier voxels for exploration, labeled objects or voxels for semantic labels, and a sparse node graph for topology. Keeping three or four maps consistent is costly, and a labeled voxel grid has no explicit rooms, openings, or connectivity for later reasoning and navigation.

Then we propose my research question:
**How can a robot autonomously explore an unknown indoor environment while building, in real time, a unified free-space memory that links semantic observations to reachable regions and directly supports safe motion planning for future navigation tasks?**

### Key Insight: Every Task Happens in Free Space

The starting point of this thesis is that all four tasks are statements about free space:

- **Semantics lies on the boundary of free space.**
- **Frontiers lie on that boundary.**
- **Motion planning happens inside free space.**
- **Spatial memory is the connectivity of free space.**

So the four tasks need one explicit representation of free space, not four maps. I represent free space as a **spatio-semantic polytope graph**. Each node is a region-aware convex polytope certified from a single RGB-D frame, and each polytope face is the single unit that carries frontier status, semantic labels, and connectivity. Two linked polytopes that share a face are connected through it, so every route through the graph is a chain of convex regions, which is exactly what a trajectory optimizer needs. We often call it safe-corridor in motion planning.

Formally, each node stores a polytope in half-space form:

$$
\mathcal{P} = \{\mathbf{x} \in \mathbb{R}^3 \mid A\mathbf{x} \le \mathbf{b}\}
$$

 The map itself is the graph $$\mathcal{G} = (\mathcal{V}, \mathcal{E}, \mathcal{F})$$ of such polytopes, their edges, and their faces, and the explored free space is the union $$\mathcal{U} = \bigcup_i \mathcal{P}_i$$. Every edge stores a crossing waypoint $$\mathbf{w}_k \in \mathcal{P}_{i_{k-1}} \cap \mathcal{P}_{i_k}$$, so for any graph path the polyline $$\mathbf{p}_0 \to \mathbf{w}_1 \to \dots \to \mathbf{w}_n \to \mathbf{p}_g$$ has each segment inside a single convex polytope: **every graph route is a convex corridor by construction.**

### System Overview

The robot explores by repeatedly growing polytopes through the faces of its map. A polytope generator turns each depth frame into a region-aware convex polytope and commits it to the graph. An alpha-shape based frontiers maintance algorithm keeps the set of frontier faces current, a directional depth first search policy decides which face to grow through next, and a convex trajectory optimizer flies the robot there inside the graph. In parallel, an AI-to-AI semantic layer labels the faces the robot looks at, which directly assigns semantic information on the faces.

<figure class="sl-figure sl-figure--wide">
  <img src="/images/Spato-Semantic%20Exploration/pipeline.png" alt="System pipeline: polytope generation, doorway detection, exploration, spatial memory, and the semantic-spatial reasoning pipeline that produces the spatio-semantic map">
  <figcaption>The full pipeline, from RGB-D frames to the spatio-semantic map.</figcaption>
</figure>

### Beyond Voxel Maps: Region-Aware Polytope Generation

The goal is to construct a convex polytope that captures as much free space as possible while giving each face a meaningful spatial interpretation. The core idea is to sample and analyze the point cloud, fit tangent planes, and combine them into a compact convex polytope representation.

Each polytope is built from one RGB-D frame in two steps. A sphere-flip transform first finds the free space the frame actually reveals around a seed point, without ray casting. A convex subset of it is then chosen to fit the kind of space. Room-scale polytopes are bounded by planes tangent to an ellipsoid fitted to the visible free space, so one chair cannot cut a whole sector out of a room. Passage polytopes, in corridors and doorways, get one face per coherent surface (a wall, the floor, a cabinet side), so every face is meaningful as a frontier and as a label carrier. Every polytope is certified: no measured point lies inside it, it stays within what the frame observed, and it fits the vehicle.

**Visibility by sphere flipping.** With seed-relative points $$\mathbf{x}_i = \mathbf{p}_i - \mathbf{s}$$ and a radius $$R > \max_i \lVert \mathbf{x}_i \rVert$$, each point is mapped through

$$
f(\mathbf{x}_i) = \mathbf{x}_i\, \frac{2R - \lVert \mathbf{x}_i \rVert}{\lVert \mathbf{x}_i \rVert}.
$$

The map keeps directions and reverses the order of distances. Intuitively, points closer to the seed are projected farther away for sampling. A point is visible from the seed exactly when its image is a vertex of the convex hull of the flipped cloud, which yields the star-shaped free space the frame reveals.

**Room-scale polytopes from ellipsoid-tangent planes.** The free radius $$\rho_i$$ is measured along $$N = 500$$ directions $$\mathbf{u}_i$$, and its second-moment matrix defines a free-space metric $$M$$ that is elongated where the room is long:

$$
\Sigma = \frac{1}{N}\sum_{i=1}^{N} \rho_i^2\, \mathbf{u}_i \mathbf{u}_i^\top = V \operatorname{diag}(\lambda_1, \lambda_2, \lambda_3) V^\top, \qquad
M = V \operatorname{diag}\big(\max(\lambda_k,\ \lambda_{\max}/r_a^2)\big)^{-1} V^\top.
$$

Planes are then added greedily: the obstacle point nearest to the seed in this metric gets a plane tangent to the ellipsoid through it, and every point behind that plane is discarded,

$$
\mathbf{p}^\star = \arg\min_{\mathbf{p} \in \mathcal{S}} \mathbf{p}^\top M \mathbf{p}, \qquad
\mathbf{a} = \frac{M\mathbf{p}^\star}{\lVert M\mathbf{p}^\star \rVert}, \qquad
\mathcal{S} \leftarrow \{\mathbf{p} \in \mathcal{S} \mid \mathbf{a}^\top \mathbf{p} < b\},
$$

with $$b$$ slightly below $$\mathbf{a}^\top\mathbf{p}^\star$$. Each plane faces the obstacle it separates, so a cabinet beside an aisle produces a face toward the cabinet instead of a wall across the aisle, and the loop provably ends with no measured point inside the polytope. 

<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/Polytope_generator.png" alt="Polytope generation steps: input point cloud, sphere-flip transform, convex hull in flipped space, MVEE fitting, whitening, sampling and projection, region-aware half-space fitting, final convex polytope">
  <figcaption>From one point cloud to a certified region-aware convex polytope with surface-aligned faces.</figcaption>
</figure>

### Maintain Frontiers from a Global Alpha Shape

Let me first clarify the role of the alpha shape in my system. The alpha shape is not the map itself, and it does not decide where the robot should move. The map is still a graph of convex free-space polytopes. The alpha shape acts as a global boundary estimator: it determines which faces of these polytopes are still exposed on the outer boundary of the explored free space.

Polytopes are generated independently and overlap as the map grows, so a face that was on the boundary when it was created may later be buried inside the map. Therefore whether a face is a frontier is a property of the whole map, so I sample the union of all polytopes and compute its alpha shape: a face stays a frontier only if it lies on the outer boundary and faces outward. The test tolerates the small gaps and near-coplanar faces that overlapping polytopes produce, and it runs only when a new polytope is committed.



<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/alpha-shape_function2.png" alt="Samples drawn from the polytope union and a close-up showing empty 0.30 m circles that define the alpha-shape boundary and reject interior shared faces">
  <figcaption>The polytope union is sampled densely; empty circles of radius α define its outer boundary and expose interior faces.</figcaption>
</figure>

<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/alpha-shape_function1.png" alt="A 14-node map before and after the alpha-shape test: 93 faces retained, then 52 boundary faces kept and 41 interior or redundant faces rejected">
  <figcaption>On a 14-node map, 41 of 93 faces are rejected as buried or redundant; 52 remain frontiers. Red indicates rejected interior faces, while blue indicates retained frontier faces.</figcaption>
</figure>

### Directional Depth-First Exploration

At each node, the robot scans at every frontier face and, from the current depth frame, actually grows a lookahead polytope behind it, plus a second layer behind that. Each action is valued by this measured free space instead of a predicted information gain. The robot then commits to one direction and keeps expanding along it until no aligned expansion remains, before switching to the nearest unexplored frontier. This depth-first behavior matches how indoor space is organized, rooms joined by passages, so the robot finishes one region before moving on instead of oscillating between rooms. Narrow doorways, which ordinary expansion rarely fits through, are crossed by a separate gate maneuver that certifies the opening from a close, head-on view.

**Action values.** An action $$a$$ is rewarded mainly by the measured free volume $$V_a$$ of its lookahead polytope, with a small age term against starvation and a penalty for overlap $$\rho_a$$ with the existing map. Expansions are also valued by the $$K = 3$$ best depth-two children $$\mathcal{T}_K(a)$$ behind them:

$$
R(a) = w_V \operatorname{clip}\!\Big(\frac{V_a}{V_{\mathrm{ref}}}, 0, 1\Big) + w_{\mathrm{age}} \operatorname{clip}\!\Big(\frac{\mathrm{age}_a}{\tau_a}, 0, 1\Big) - w_{\mathrm{dup}}\, \rho_a\, \mathbb{1}[\rho_a > \tau_{\mathrm{dup}}], \qquad
Q(a) = R(a) + \frac{\gamma}{|\mathcal{T}_K(a)|} \sum_{j \in \mathcal{T}_K(a)} R(j).
$$


**Directional policy.** The planner keeps one exploration direction $$\mathbf{d}$$. While it is active, only actions within $$\theta(\mathbf{d}, \mathbf{n}_a) \le 45^\circ$$ of it may run, and after each commit the direction follows the expansion, so a branch can bend with a curving corridor. When no aligned action is left, a new branch starts at the best nearby action, where $$L(a)$$ is the route length through the graph:

$$
\mathbf{d} \leftarrow \operatorname{nrm}_{xy}\big((1 - \beta)\,\mathbf{d} + \beta\, \mathbf{n}_a\big), \qquad
a^\star = \arg\max_a\ Q(a) - \lambda L(a).
$$


<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/Exploration_two_level_estimate.png" alt="Two-level lookahead: from viewpoints inside the current polytope, depth-one children are grown through frontier faces, with depth-two children behind them">
  <figcaption>Two-level lookahead: actions are valued by polytopes actually generated behind each frontier face.</figcaption>
</figure>

<figure class="sl-figure sl-figure--small">
  <img src="/images/Spato-Semantic%20Exploration/Directional_DFS.png" alt="Pseudocode of the directional depth-first exploration algorithm">
  <figcaption>The directional depth-first exploration loop. Directly copied from my paper.</figcaption>
</figure>

### AI-to-AI Semantic Mapping

Faces are labeled where and when exploration already looks at them: the frame used to grow a lookahead polytope is also the frame used to label its face. No single foundation model fits the job. Large cloud models reason well about scenes but take seconds per call, while small onboard models are fast but lack context reminder. I split the work between them. 
A large cloud model (GPT) reasons once per exploration direction about what kind of room lies ahead and what objects it likely contains. That reasoning is rendered into the prompt of a small onboard model (Gemma 4 E2B on a Jetson), which labels each highlighted face. The two models communicate only through the map, and neither can change geometry or command motion: model outputs are proposals and labels, never safety decisions.

<figure class="sl-figure sl-figure--medium">
  <img src="/images/Spato-Semantic%20Exploration/AI-2-AI.png" alt="AI-to-AI framework: the exploration pipeline sends global RGB to the cloud model and local face RGB to the onboard model; the cloud model rewrites the onboard model's prompt and may propose an early stop">
  <figcaption>The global model rewrites the local model's prompt for each new direction.</figcaption>
</figure>

<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/prompt_change_process.png" alt="Prompt adaptation example: direction 1 is described as a living room and kitchen, direction 2 as a bedroom, and the local prompt is rewritten each time">
  <figcaption>Prompt adaptation as the robot turns from the living room and kitchen toward the bedroom.</figcaption>
</figure>

### Motion Planning Inside the Map

Because every graph route is already a chain of overlapping convex polytopes, the map itself is the safe-flight corridor. A route is turned into a piecewise cubic Bernstein trajectory by one convex quadratic program.

Piece $$k$$, of duration $$T_k$$ and assigned polytope $$\mathcal{P}_{(k)} = \{A_{(k)}\mathbf{x} \le \mathbf{b}_{(k)}\}$$, is a cubic with control points $$\mathbf{c}_{k,j}$$, and the trajectory minimizes total squared jerk:

$$
\mathbf{p}_k(t) = \sum_{j=0}^{3} \mathbf{c}_{k,j} \binom{3}{j} \Big(\frac{t}{T_k}\Big)^{j} \Big(1 - \frac{t}{T_k}\Big)^{3-j}, \qquad
\min_{\{\mathbf{c}_{k,j}\}}\ \sum_k \int_0^{T_k} \lVert \dddot{\mathbf{p}}_k(t) \rVert_2^2\, dt
$$

$$
\text{s.t.}\quad A_{(k)}\, \mathbf{c}_{k,j} \le \mathbf{b}_{(k)}, \qquad
\lVert \mathbf{v}_{k,j} \rVert_\infty \le v_{\max},\ \ \lVert \mathbf{a}_{k,j} \rVert_\infty \le a_{\max},\ \ \lVert \mathbf{j}_k \rVert_\infty \le j_{\max},
$$


<figure class="sl-figure sl-figure--narrow">
  <img src="/images/Spato-Semantic%20Exploration/motion_planning_inside_polytope.png" alt="A smooth trajectory from A to G passing through a chain of four convex polytopes while avoiding obstacles">
  <figcaption>A route through polytopes x₀ to x₃ becomes a smooth trajectory that stays inside the map.</figcaption>
</figure>

### Simulated Results and Running Demo

I evaluate the system in photorealistic furnished apartments in NVIDIA Isaac Sim, with a PX4 quadrotor and a forward-facing D455 camera. In a five-room, 93.5 m² apartment, the robot explored autonomously and built a connected graph of 22 polytopes and 212 faces that reaches all five rooms, with doorway crossings recorded as transition edges.

<figure class="sl-figure">
  <img src="/images/Spato-Semantic%20Exploration/3D%20structure.png" alt="Three-dimensional structure of the explored free space, showing connected convex polytopes, paths, and point-cloud observations">
  <figcaption>Three-dimensional structure of the explored environment, represented by connected convex free-space polytopes.</figcaption>
</figure>

<figure class="sl-figure">
  <div class="sl-figure__crop" style="--crop-ratio: 6000 / 3300; --crop-top: -9.090909%;">
    <img src="/images/Spato-Semantic%20Exploration/0042_semantic_frontier_map_3d.png" alt="Three-dimensional semantic frontier map with labeled polytope faces and semantic, expansion, and unobserved face categories">
  </div>
  <figcaption>Three-dimensional semantic frontier map: labeled boundary faces connect semantic observations to the geometry of free space.</figcaption>
</figure>

<figure class="sl-figure sl-figure--medium">
  <div class="sl-figure__crop" style="--crop-ratio: 3000 / 1980; --crop-top: -51.515152%;">
    <img src="/images/Spato-Semantic%20Exploration/0042_semantic_map_reference_style_no_title.png" alt="Top-down semantic map showing polytope boundaries, face identifiers, and labels such as wall, window, cabinet, and door; north is the positive Y direction">
  </div>
  <figcaption>Top-down view of the map, with face identifiers and semantic labels attached to polytope boundaries. North is the positive Y direction.</figcaption>
</figure>

<figure class="sl-figure">
  <video controls loop muted playsinline preload="metadata" aria-label="Autonomous spatio-semantic exploration running demo">
    <source src="/images/Spato-Semantic%20Exploration/running-demo.mp4" type="video/mp4">
    <a href="/images/Spato-Semantic%20Exploration/running-demo.mp4">Watch the running demo</a>.
  </video>
  <figcaption>Running demo of autonomous exploration and spatio-semantic mapping in Isaac Sim.</figcaption>
</figure>

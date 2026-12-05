---
layout: page
title: "DUPE-Sim: Navigation on Dynamic, Uncertain Terrain"
description: "Sorbonne Université (2024-2026)"
img: assets/img/dupe/outdoor-terrain.png
importance: 7
category: autonomy
github: https://github.com/debasmita-chatterjee-1212/DUPE-Sim
---

Research Assistant at the ISIR Lab, Sorbonne Université. DUPE-Sim (Dynamic Uncertainty and Perception Evaluation Simulator) is an open-source simulator and benchmark for ground robots driving on outdoor terrain that changes while they drive, with people and vehicles moving around them. It asks how wrong a robot's localisation, map and predictions become in these conditions, and how that affects planning. Version 0.1.0 was released on 5 December 2026. [Code on GitHub](https://github.com/debasmita-chatterjee-1212/DUPE-Sim).

## The simulator

The environment is built in Gazebo Harmonic with ROS 2 Jazzy. It has hilly terrain with gravel, grass and mud surfaces, each with measured wheel slip, and rain that soaks in over time and changes both slip and LiDAR quality. Pedestrians and vehicles move through the scene, and reactive agents step aside for the robot. A custom C++ plugin runs inside the physics loop, so a given seed reproduces the same run exactly.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    <img src="{{ '/assets/img/dupe/outdoor-terrain.png' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Outdoor terrain" loading="lazy">
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <img src="{{ '/assets/img/dupe/terrain-navigation.gif' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Terrain navigation" loading="lazy">
  </div>
</div>
<div class="caption">Left: the simulated outdoor environment. Right: navigation over three terrain types in heavy rain (playback at three times real speed).</div>

## The robot's software

The robot uses only its own sensors. Wheel-inertial odometry is corrected by LiDAR scan-to-map registration, and the LiDAR builds a probabilistic 2.5D elevation map. A Kalman-filter tracker follows moving agents and predicts where they will be, with adaptive conformal prediction setting calibrated safety zones. A Model Predictive Path Integral (MPPI) planner samples hundreds of short futures and scores them on terrain, proximity to agents and progress to the goal. The adaptive version relaxes its safety margins only while the robot is stuck.

{% include figure.liquid path="assets/img/dupe/rviz-mapping-planning.png" title="Elevation mapping and planning in RViz" class="img-fluid rounded z-depth-1" %}
<div class="caption">RViz view of the elevation map, LiDAR returns, tracked agents, the mission route and the robot's current plan.</div>

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    <img src="{{ '/assets/img/dupe/dense-agent-navigation.gif' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Navigation among many agents" loading="lazy">
  </div>
  <div class="col-sm mt-3 mt-md-0">
    <img src="{{ '/assets/img/dupe/dynamic-agent-encounter.gif' | relative_url }}" class="img-fluid rounded z-depth-1" alt="Encounter with a dynamic agent" loading="lazy">
  </div>
</div>
<div class="caption">Left: navigating among many moving agents. Right: an encounter with a dynamic agent.</div>

## Findings

The evaluation covers 280 simulation runs: 40 runs studying localisation and weather, and a final benchmark of 240 runs comparing three planners in two encounter scenarios.

- **Rain and localisation.** In dry conditions onboard localisation matched perfect knowledge, but in rain the map's 95% uncertainty bounds covered only 38% of the true terrain heights.
- **Calibrated prediction.** Adaptive conformal prediction covered 97% of real agent positions, against 83% for standard Kalman covariance, with a mean safety radius about 36% smaller than covariance with added process noise.
- **Safety and progress.** Calibrated margins gave fewer observed contacts with agents but slower mission progress. The adaptive planner recovered part of the lost progress, with a paired improvement of 0.45 goals in the non-reactive scenario.

**Tools:** ROS 2 Jazzy, Gazebo Harmonic, RViz, Python, C++, NumPy, Docker.
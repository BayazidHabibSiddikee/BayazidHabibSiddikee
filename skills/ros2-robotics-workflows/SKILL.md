---
name: ros2-robotics-workflows
description: Set up and reason about ROS 2 nodes, topics, services, actions, parameters, QoS, TF2, bags, and simulation in a reproducible learning or prototype environment.
metadata:
  author: Bayazid Habib Siddikee
  category: Robotics / Middleware
  source_projects: "Tools: ROS 2 Humble, Python, Docker, colcon, RViz2, Gazebo concepts. Source project: ROS_Learning; related robotics work: Semi-Autonomous-Weeding-Robot."
  status: "portfolio skill; adapt and validate per project"
---

# ROS 2 Robotics Workflows

## Purpose
Provide a repeatable path from a small ROS 2 publisher/subscriber exercise to a multi-node robotics prototype.

## Use when
Learning ROS 2 or integrating sensors, controllers, and navigation components in a distributed robot application.

## Inputs
ROS distribution, Ubuntu/container environment, node responsibilities, message types, network topology, and timing requirements.

## Workflow
1. Pin the ROS distribution and document the environment setup.
2. Build a minimal package with one publisher and one subscriber.
3. Add services for request/response operations and actions for long-running goals.
4. Use parameters for runtime configuration and QoS policies appropriate to each data stream.
5. Define coordinate frames and publish/inspect TF2 transforms.
6. Record and replay representative topics with rosbag.
7. Visualize robot state in RViz2; add simulation only after message contracts are stable.
8. Build with colcon and add launch files, diagnostics, and small automated tests.

## Deliverables
Package structure, node/message map, launch instructions, bag-based test scenario, and troubleshooting notes.

## Validation
Check topic rates, message timestamps, QoS compatibility, frame alignment, node lifecycle, and repeatable clean builds.

## Guardrails
The repository is a learning path, not evidence of a complete production Nav2 stack. State which packages and exercises are actually implemented.

## Source project
ROS_Learning.

# Orchestrating AI-Driven Code Refactoring Based on Energy Measurements in CI/CD Pipelines

## Abstract

As modern software systems grow in complexity and scale, their energy consumption becomes a critical concern, highlighting the need for automated mechanisms capable of monitoring, managing, and optimizing energy usage while balancing potential trade-offs with other software quality attributes. To address this challenge, this work proposes an automated agent-oriented orchestration workflow that integrates a multi-agent, LLM-driven refactoring process into the software development lifecycle. In the proposed approach, one agent recommends code optimizations aimed at improving energy efficiency, while a second agent verifies the correctness of the proposed changes. The workflow is integrated into existing CI pipelines, enabling the automated execution of measurable tasks. In particular, test executions are used to target the measurement of application-level energy consumption, allowing developers to identify inefficient algorithms, redundant operations, or resource-intensive functions. The execution results of the automatically refactored code are then compared with those of the original version to assess improvements in energy efficiency and other relevant software quality attributes. The approach is evaluated through controlled executions to analyze both its effectiveness and the impact of AI-driven code optimizations. The results indicate that the proposed workflow effectively supports energy-aware software development by automating the coordination of energy measurements and agent-based code improvements, while requiring minimal developer intervention.

## Workflow Overview

![Logo del proyecto](assets/workflow.svg)

##  Repository Structure

- **assets/** — Visual resources
- **evaluation/** — Evaluation results
- **workflow/** — n8n JSON workflow definitions  
- **scripts/** — Automation scripts for the workflow

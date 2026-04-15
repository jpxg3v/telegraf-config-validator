[![Telegraf Lint & Validate](https://github.com/jpxg3v/telegraf-config-validator/actions/workflows/lint-telegraf.yml/badge.svg)](https://github.com/jpxg3v/telegraf-config-validator/actions/workflows/lint-telegraf.yml)

## Telegraf Configuration Validator 🛰️
This project implements an automated CI pipeline to validate Telegraf monitoring configurations. It ensures that any changes to the monitoring agent's configuration are correct and using valid plugins before deployment.

## 🛠️ DevOps Problem & Solution
The Problem: Manually deploying a telegraf.conf with a typo or an invalid plugin can crash the monitoring agent, leading to "blind spots" in infrastructure observability.

## The Solution
A GitHub Actions pipeline that utilizes Docker to spin up a transient Telegraf instance and run a --test validation against the configuration on every push.

## 🏗️ Technical Stack
- CI/CD: GitHub Actions
- Containerization: Docker (official Telegraf image)
- Monitoring: Telegraf (Input/Output plugin configuration)
- Observability: Automated linting and syntax verification

## 🚀 How It Works
The workflow (.github/workflows/validate.yml) performs the following:

- Environment Setup: Provisions a fresh ubuntu-latest runner.
- Code Injection: Mounts the local telegraf.conf into a Docker container as a read-only volume.
- Validation: Executes the telegraf --test --config ... command.

Feedback: If the config is invalid, the pipeline fails, preventing broken code from being merged.

## 📈 Portfolio Impact
This demonstrates my ability to treat Monitoring as Code and implement automated "gatekeepers" to ensure high availability of observability tools.
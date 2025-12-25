# Infrastructure & DevOps

## Overview

I specialize in infrastructure design built on three pillars: **low maintenance**, **high availability**, and **cost optimization**. Rather than treating infrastructure costs as mere expenses, I view them as **sustainable operational costs directly impacting product profitability**, architecting optimal solutions tailored to each business growth stage.

<img src="../images/analyze_app_infra.png">
High-level architecture for a real-time DeFi data analytics platform using GCP.

## Database

- **PostgreSQL**: Primary relational database. Leverages transactional processing and advanced query performance.
- **SQLite**: Used for lightweight data management and embedded applications. Enhances development efficiency with simple configuration.
- **Redis**: Cache layer and session management. Contributes to high-speed data access and improved resilience during server downtime.

## Security Design

- **Least Privilege Principle**: Creating individual service accounts for each component with strictly segregated permissions. Minimizes the blast radius in case of compromise.

## Real-Time Messaging Architecture

- **Pub/Sub × Cloud Run**: Adopting a loosely-coupled fan-out pattern for scalable distribution without explicit destination targeting.
- **Redis for Resilience**: Utilized as a state management layer to compensate for data loss during server failures.

## Observability & Operational Policy

Building a rigorous operational regime to **eliminate errors at the point of occurrence**.

- **High-Granularity Logging Strategy**:
  - Outputting detailed logs not only for error paths but also for normal flows to verify "Did we follow the designed path?" and "Are calculation results correct?"
  - Strict categorization by log levels, with options to disable normal-flow logs after system stabilization, optimizing both cost and debugging efficiency.
- **Alert Design**: Immediate notification to Slack or engineering mailing lists upon anomaly detection.
- **Error/Warning Policy**: Errors must be resolved immediately upon occurrence. Warnings that increase bug latency are also addressed with prioritization for reliable resolution.

## Documentation

- **Visualization**: Creating infrastructure maps using tools like FigJam. Establishing an environment where the entire team can intuitively understand system structure.
- **Design Rationale**: All service selections backed by clear technical and economic justification, enabling rapid consensus-building even in asynchronous communication.

## Performance Optimization Strategy

To maximize cost efficiency, I avoid relying on naive hardware scaling (vertical scaling).

- **Software-First Optimization**: Prioritizing software-side optimization before upgrading databases or machine specs. Extracting maximum application performance while controlling cost increases.
- **Global Distribution (CDN)**: Since frontend load speed directly impacts bounce rates, I standardize low-latency global distribution via CDN. Providing essential architecture for Web3 projects designed for worldwide access.

## Development Standardization

- **Source-Aligned Naming Conventions**: Reflecting external data source names (APIs, etc.) in database keys and Pub/Sub topic names. Eliminating proprietary jargon to build self-documenting systems.
- **IaC & CI/CD**: Infrastructure management with Pulumi/Terraform and rapid preview environment provisioning via GitHub Actions.

# Software Engineering

## Overview

With **over 20 years of experience**, I have designed and developed numerous production web applications. I am proficient in both frontend and backend development, and I specialize in architecting systems that prioritize **maintainability**, **scalability**, and **developer experience (DX)** for long-term operational excellence—not just implementing features.

## Frontend Development: Server-Side First

Maximizing the latest Next.js capabilities to achieve both performance and exceptional user experience.

- **Framework**: Next.js (App Router)
- **UI/UX**: Consistent UI construction with shadcn/ui + Tailwind CSS
- **Strategy**:
  - **Server-Side First**: Full adoption of Server Components and Server Actions to minimize client-side JavaScript load, reducing browser overhead while delivering fast responses.
  - **Best Practices Adherence**: Strict separation of component responsibilities, ensuring highly reusable and testable UI design.

## Backend Development: Type-Safe API Design

Driven by the philosophy that **"types are the ultimate specification,"** I maximize both development velocity and safety.

- **Framework**: NestJS (TypeScript)
- **API Architecture**:
  - **Typia + Nestia**: Auto-generation of validation and OpenAPI schemas from type definitions. Eliminates manual documentation and ensures code and specification always stay in sync.
  - **End-to-End Type Safety**: Auto-generation of API type definitions and client SDKs for frontend using Nestia. By establishing a **Single Source of Truth** where frontend and backend share one unified type definition, I eliminate human errors in the communication layer and achieve both speed and safety.
- **ORM**: Strict schema management and type-safe database access with Prisma.

## Quality Assurance: Multi-Layered Testing Strategy

To enable **Fearless Refactoring**, I have built a robust testing regime combined with AI-driven development (TDD).

- **Unit / Integration Test**: Using Vitest / Jest to ensure the correctness of domain logic.
- **E2E Test (Playwright)**:
  - **User-Centric Test Design**: Rather than relying on implementation details like `id` or `class`, I design selectors based on **what users see and interact with (Accessible Roles, Labels, Text)**, following an **implementation-agnostic** approach.
  - **Improved Maintainability**: Resilient to implementation changes (CSS or HTML structure modifications). Tests remain stable as long as user experience is unchanged, creating a fundamentally robust test suite.
  - **Reliability Maintenance**: Fast parallel execution with headless browsers and elimination of flaky (unstable) tests to maintain a consistently reliable CI environment.
- **CI/CD Integration**: All tests run automatically, and only passing builds are deployed—this pipeline is standardized across projects.

## Standardization and DX

- **Common Workflow**: Adoption of `just` as a task runner. Providing a unified development environment with common commands like `just build` and `just test`, regardless of language or package.
- **Clean Architecture**: Appropriate application of concepts like layered architecture based on project scale, ensuring well-organized, loosely coupled design with clear dependency management.

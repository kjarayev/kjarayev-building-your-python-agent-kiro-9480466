---
name: "architecture-guidelines"
description: "Architecture rules for reviewing Python services, repositories, configuration, and dependency injection. Load when reviewing architecture (layered architecture, repository pattern, configuration, dependency injection)."
---

# Architecture guidelines

<!--
TODO: architecture guidelines knowledge skill, preloaded by the
architecture-reviewer sub-agent. Summarize the team's
layered-architecture, repository-pattern, configuration, and
dependency-injection rules so the reviewer can cite each guideline by
name.
-->

## Layered architecture

Reference: ADR-001

Application components must follow the documented layered architecture.

Business logic, presentation logic, and data-access responsibilities must
remain appropriately separated.

## Configuration management

Reference: ADR-002

Application configuration must follow the documented configuration
strategy.

Environment-specific values should not be hardcoded inside business logic.

## Repository pattern

Reference: ADR-003

Services must use the repository abstraction for data access where
required by the architecture.

Services must not bypass the repository layer by directly accessing the
API client.

## Dependency injection

Reference: ADR-004

Components must follow the documented dependency injection approach.

Dependencies should be injected rather than directly instantiated where
required.

## Review requirements

Before reporting a violation:

1. Search `docs/adr/`.
2. Read the matching ADR.
3. Verify the violation against the actual ADR.
4. Cite the ADR number and name.

Do not invent architectural requirements.

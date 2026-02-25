<!--
  Sync Impact Report
  ==================
  Version change: None → 1.0.0 (initial ratification)
  Modified principles: N/A (new document)
  Added sections: All sections (new constitution)
  Removed sections: N/A
  Templates requiring updates:
    - ✅ spec-template.md - verified alignment
    - ✅ plan-template.md - verified alignment
    - ✅ tasks-template.md - verified alignment
  Follow-up TODOs: None
-->

# VetLink Constitution

## Core Principles

### I. Design-First Development

Every feature MUST start with design system considerations. Visual consistency is non-negotiable.

- Design tokens (colors, spacing, typography) MUST be defined in OKLCH format
- All styling MUST use the VetLink Design System tokens before creating custom values
- Component design MUST follow established patterns from the design system
- Responsive behavior MUST be considered from the start, not added later
- Dark mode structure MUST be preserved even if not immediately implemented

**Rationale**: A cohesive visual identity builds user trust and reduces implementation overhead. Starting with design tokens ensures consistency across all features and makes global changes (like dark mode) straightforward.

### II. Feature-Based Architecture

Code MUST be organized by feature, not by technical layer.

- Each feature lives in `src/app/features/[feature-name]/` with its own components, services, and models
- Shared code lives in `src/app/core/` (guards, interceptors, base services) or `src/app/data/` (models, requests)
- Features MUST be independently testable and deployable
- Feature boundaries MUST be respected—no direct imports between feature modules
- Core services MAY be shared across features but must remain framework-agnostic

**Rationale**: Feature-based organization enables parallel development, independent testing, and clearer ownership. When features are self-contained, onboarding and maintenance become significantly easier.

### III. Progressive Tiered Access

Access control MUST be implemented through the tier system (VITA - VetLink Identity Verification & Tiered Access).

- Route protection MUST use functional guards (tierGuard)
- User tiers MUST be verified before granting access to protected features
- Document verification MUST trigger tier upgrades optimistically when possible
- Fallback behavior MUST redirect users to appropriate verification flows
- Tier comparisons MUST use numeric comparisons for reliability

**Rationale**: Progressive disclosure based on verified status reduces friction while maintaining security. Optimistic tier updates create a smoother user experience without sacrificing verification integrity.

### IV. API-First Communication

All server communication MUST flow through centralized, typed services.

- HTTP calls MUST use typed service methods, not direct HTTP calls in components
- Authentication MUST be handled by the api interceptor (Bearer token injection)
- API base URL MUST be configured through environment variables
- Service results MUST use typed models (ServiceResult, PaginatedResult)
- Error handling MUST be consistent across all API calls

**Rationale**: Centralized API communication enables consistent authentication, error handling, and response formatting. Typed services catch issues at compile time and make refactoring safer.

### V. Modern Angular Standards

Code MUST use current Angular patterns and avoid deprecated approaches.

- Components MUST use standalone syntax (no NgModule declarations)
- Reactive state MUST use Angular Signals (no BehaviorSubject unless required)
- Guards and interceptors MUST use functional syntax, not class-based
- Dependency injection MUST use inject() function where appropriate
- Async operations MUST prefer RxJS operators with explicit cleanup

**Rationale**: Modern Angular patterns reduce boilerplate, improve tree-shaking, and align with the framework's direction. Signals provide better performance and developer experience compared to legacy reactive patterns.

## Development Workflow

### Feature Development Lifecycle

1. **Specification**: All features MUST be specified using `/speckit.specify` before implementation
2. **Planning**: Implementation plans MUST be generated using `/speckit.plan` before coding
3. **Task Breakdown**: Tasks MUST be organized by user story for independent delivery


### Quality Standards

- Prettier formatting MUST be applied (100 char line width, single quotes)
- TypeScript strict mode MUST be enabled
- Unused imports and variables MUST be removed
- Console logs MUST be removed before merging (use proper logging)
- File names MUST use kebab-case (e.g., `product.service.ts`)

## Governance

### Amendment Process

1. Proposal: Document the proposed change with rationale
2. Review: Team reviews impact on existing code and templates
3. Approval: Simple majority of active developers
4. Migration: Create migration plan for existing code if breaking
5. Version bump: Increment constitution version per semantic versioning

### Compliance

- All pull requests MUST verify compliance with applicable principles
- Violations MUST be justified in the Implementation Plan's Complexity Tracking table
- Complexity SHOULD be questioned and justified before acceptance
- This constitution supersedes all other development practices

### Versioning

- **MAJOR**: Backward-incompatible principle removals or redefinitions
- **MINOR**: New principles added or materially expanded guidance
- **PATCH**: Clarifications, wording improvements, non-semantic refinements

**Version**: 1.0.0 | **Ratified**: 2026-02-23 | **Last Amended**: 2026-02-23

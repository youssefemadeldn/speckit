# Implementation Plan: Hybrid Localization System (Arabic)

**Branch**: `001-arabic-localization` | **Date**: 2026-02-23 | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-arabic-localization/spec.md`

## Summary

Implement English/Arabic language switching with automatic data refresh and full RTL support. The feature uses a hybrid approach: static UI text loads from JSON translation files, while dynamic content (products, categories) is fetched from the backend in the selected language. Language preference uses dual persistence (localStorage for guests, server-side sync for authenticated users). The system detects initial language from browser preference and provides WCAG 2.1 Level AA accessible language switching with full RTL visual adaptation.

## Technical Context

**Language/Version**: TypeScript 5.9, Angular 21.1
**Primary Dependencies**: @ngx-translate/core, @ngx-translate/http-loader, Angular Signals
**Storage**: localStorage (guest), server-side user profile (authenticated)
**Testing**: Vitest 4.0
**Target Platform**: Modern web browsers (Chrome, Firefox, Safari, Edge) with RTL CSS support
**Project Type**: web-service (frontend SPA)
**Performance Goals**: Language switch < 2 seconds, content refresh < 3 seconds
**Constraints**: WCAG 2.1 Level AA compliance, signals-based reactivity, standalone components
**Scale/Scope**: 2 languages (en, ar), ~50+ translation keys, full RTL design system adaptation

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Design-First Development
| Requirement | Status | Notes |
|-------------|--------|-------|
| OKLCH design tokens | ✅ PASS | Existing design system uses OKLCH |
| RTL design variants | ✅ PASS | T006 defines RTL tokens, T007 adds them to _variables.scss |
| Component patterns | ✅ PASS | Language switcher component will follow established patterns |

### II. Feature-Based Architecture
| Requirement | Status | Notes |
|-------------|--------|-------|
| Feature organization | ✅ PASS | Localization will be organized as `src/app/features/localization/` |
| Shared core services | ✅ PASS | Translation service in `src/app/core/services/` |
| Independent testability | ✅ PASS | Each user story can be tested independently |

### III. Progressive Tiered Access
| Requirement | Status | Notes |
|-------------|--------|-------|
| Not applicable | ✅ PASS | Language selection is available to all users regardless of tier |

### IV. API-First Communication
| Requirement | Status | Notes |
|-------------|--------|-------|
| Typed service methods | ✅ PASS | Translation service will use typed signals |
| API interceptor | ✅ PASS | T012 will add Accept-Language header to existing apiInterceptor |
| ServiceResult models | ✅ PASS | Will use existing ServiceResult pattern |

### V. Modern Angular Standards
| Requirement | Status | Notes |
|-------------|--------|-------|
| Standalone components | ✅ PASS | Language switcher will be standalone |
| Angular Signals | ✅ PASS | Language state will use signals for reactivity |
| Functional syntax | ✅ PASS | Will use functional guards/interceptors |

**Overall Status**: ✅ **PASS**
- All constitution requirements are addressed in the implementation plan and tasks

## Project Structure

### Documentation (this feature)

```text
specs/001-arabic-localization/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   └── translation-contract.md
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
vetlink-web/
├── public/
│   └── assets/
│       └── i18n/              # Translation files
│           ├── en.json
│           └── ar.json
├── src/
│   ├── app/
│   │   ├── core/
│   │   │   ├── services/
│   │   │   │   └── translation/        # NEW - Core translation service
│   │   │   │       ├── translation.service.ts
│   │   │   │       └── translation.service.spec.ts
│   │   │   └── interceptors/
│   │   │       └── api.interceptor.ts  # MODIFY - Add Accept-Language header
│   │   ├── data/
│   │   │   └── models/                  # Existing - May need language-aware DTOs
│   │   ├── features/
│   │   │   ├── localization/           # NEW - Localization feature module
│   │   │   │   ├── components/
│   │   │   │   │   └── language-switcher/
│   │   │   │   │       ├── language-switcher.component.ts
│   │   │   │   │       ├── language-switcher.component.html
│   │   │   │   │       ├── language-switcher.component.scss
│   │   │   │   │       └── language-switcher.component.spec.ts
│   │   │   │   └── services/
│   │   │   │       └── (if needed, otherwise use core service)
│   │   ├── shared/
│   │   │   └── directives/              # NEW - RTL directives
│   │   │       └── rtl/
│   │   │           ├── rtl.directive.ts
│   │   │           └── rtl.directive.spec.ts
│   │   ├── styles/
│   │   │   ├── _variables.scss          # MODIFY - Add RTL tokens
│   │   │   ├── _mixins.scss             # MODIFY - Add RTL mixins
│   │   │   └── _rtl.scss                # NEW - RTL-specific styles
│   │   └── app.config.ts                # MODIFY - Add TranslateModule
│   └── main.ts
└── package.json                          # MODIFY - Add @ngx-translate dependencies
```

**Structure Decision**: This is an Angular SPA frontend (VetLink web application). The backend API is a separate .NET project that will also require modifications (database schema, culture service, AutoMapper updates), but this plan focuses on the frontend implementation. The frontend follows Angular 21 best practices with standalone components, Signals, and feature-based organization.

## Complexity Tracking

> No constitution violations. All design work follows VetLink constitution principles.

## Phase 0: Research Tasks

*Note: @ngx-translate for Angular standalone applications is a well-established pattern. Research phase is optional and has been omitted from task breakdown. If unfamiliar with these patterns, refer to official documentation before implementation.*

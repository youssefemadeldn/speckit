# Implementation Plan: VetLink Landing Page

**Branch**: `002-landing-page` | **Date**: 2026-02-25 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/002-landing-page/spec.md`

## Summary
Implement a high-performance, responsive, and bilingual (English/Arabic RTL) landing page for the VetLink B2B platform. The page will be built using Angular 21 Standalone Components, leveraging Signals for auth-aware navigation, SCSS with existing OKLCH design tokens, and Lucide icons.

## Technical Context

**Language/Version**: TypeScript 5.9, Angular 21.1
**Primary Dependencies**: `lucide-angular`, `@ngx-translate/core`, Angular Router, Angular Signals
**Storage**: N/A (Reads from `AuthService` state)
**Testing**: Vitest
**Target Platform**: Web Browsers (Mobile-first responsive)
**Project Type**: web-app (frontend)
**Performance Goals**: Lighthouse 90+, LCP < 2.5s
**Constraints**: Must strictly use existing SCSS utilities (`.btn`, `.card`, `.flex-responsive`, `.grid-responsive`), OKLCH variables, and `dir="rtl"` logic.
**Scale/Scope**: 1 main route (`/landingPage`), 9 UI sections, ~30 new translation keys.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **I. Design-First Development**: ✅ PASS (Uses OKLCH, existing component utility classes, and standard breakpoints).
- **II. Feature-Based Architecture**: ✅ PASS (Landing page encapsulated in `features/landing`).
- **III. Progressive Tiered Access**: ✅ PASS (Auth-aware header utilizes global Auth/Identity signals).
- **IV. API-First Communication**: ✅ PASS (No new backend APIs required; pure UI/UX layer).
- **V. Modern Angular Standards**: ✅ PASS (Standalone components, `inject()`, Signals for state, no NgModules).

## Project Structure

### Documentation (this feature)

```text
specs/002-landing-page/
├── plan.md              # This file
├── data-model.md        # UI static data structures
└── tasks.md             # Phase 2 output (/speckit.tasks command)
```

### Source Code (repository root)

```text
vetlink-web/
├── public/
│   └── assets/
│       └── i18n/
│           ├── en.json                 # Add LANDING.* keys
│           └── ar.json                 # Add LANDING.* keys
├── src/
│   └── app/
│       ├── shared/
│       │   └── components/
│       │       └── layout/
│       │           ├── header/         # Sticky Auth-aware Header
│       │           └── footer/         # 4-Column Footer
│       ├── features/
│       │   └── landing/
│       │       ├── landing.component.ts
│       │       ├── landing.component.html
│       │       ├── landing.component.scss
│       │       ├── components/         # Sub-components for maintainability
│       │       │   ├── hero/
│       │       │   ├── features/
│       │       │   ├── how-it-works/
│       │       │   ├── stats/
│       │       │   ├── testimonials/
│       │       │   ├── cta/
│       │       │   └── faq/
│       │       └── landing.routes.ts   # Route definitions for /landingPage
│       └── app.routes.ts               # Register /landingPage route
```

**Structure Decision**: The Landing Page is a massive view. To prevent `landing.component.html` from becoming 500+ lines long, we will break it down into smaller, strictly presentational sub-components inside the `features/landing/components/` directory. The Header and Footer are placed in `shared/components/layout` as they are typically reused across the application (e.g., auth pages, legal pages).

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| None      | N/A        | N/A                                 |
```

---

### 📄 `specs/002-landing-page/data-model.md`

Because this is a static landing page, we don't have backend entities. However, to keep the Angular templates clean, we will define local TypeScript interfaces for the repeating data structures (Features, Steps, Stats, Testimonials, FAQs) so they can be rendered using `@for` loops in the templates.

```markdown
# UI Data Models: VetLink Landing Page

These models will be defined locally within their respective landing page sub-components or in a `landing.data.ts` constant file to drive the UI loops.

## 1. Feature Item
Used in the "Why Choose VetLink?" section.
```typescript
interface FeatureItem {
  icon: string;         // lucide icon name (e.g., 'shield', 'truck')
  titleKey: string;     // i18n key: 'LANDING.FEATURES.ITEMS.SAFE.TITLE'
  descKey: string;      // i18n key: 'LANDING.FEATURES.ITEMS.SAFE.DESC'
}
```

## 2. Step Item
Used in the "How VetLink Works?" section.
```typescript
interface WorkStep {
  number: number;       // 1, 2, 3
  titleKey: string;     
  descKey: string;      
}
```

## 3. Stat Item
Used in the "Stats" section.
```typescript
interface StatItem {
  value: string;        // "5000+", "4.8/5" (Left untranslated or localized per locale)
  labelKey: string;     
}
```

## 4. Testimonial Item
Used in the "What Our Customers Say" section.
```typescript
interface Testimonial {
  nameKey: string;      
  roleKey: string;      
  quoteKey: string;     
  rating: number;       // 5
}
```

## 5. FAQ Item
Used in the "Frequently Asked Questions" section.
```typescript
interface FaqItem {
  questionKey: string;  
  answerKey: string;    
}
```
# Tasks: VetLink Landing Page

**Input**: Design documents from `/specs/002-landing-page/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), data-model.md

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)

---

## Phase 1: Setup (Shared Infrastructure)
**Purpose**: Project initialization, translation keys, and routing structures for the landing page feature.

- [X] T001 Create `landing` feature directories in `src/app/features/landing/components/`
- [X] T002 Define static UI data models and content arrays in `src/app/features/landing/landing.data.ts`
- [X] T003 [P] Add English landing page translations (Hero, Features, Stats, Testimonials, FAQ) to `public/assets/i18n/en.json`
- [X] T004 [P] Add Arabic landing page translations to `public/assets/i18n/ar.json`
- [X] T005 Create `landing.routes.ts` defining the default route for the landing feature in `src/app/features/landing/landing.routes.ts`
- [X] T006 Register the `/landingPage` lazy-loaded route mapping to `landing.routes.ts` in `src/app/app.routes.ts`

---

## Phase 2: Foundational (Blocking Prerequisites)
**Purpose**: Core layout elements (Header and Footer) required to wrap the landing page content.

- [X] T007 Create `FooterComponent` with 4-column layout and placeholder links in `src/app/shared/components/layout/footer/footer.component.ts`
- [X] T008 Style `FooterComponent` using existing OKLCH color tokens and responsive grid utilities in `src/app/shared/components/layout/footer/footer.component.scss`
- [X] T009 Create `HeaderComponent` (sticky, backdrop blur, logo) in `src/app/shared/components/layout/header/header.component.ts`
- [X] T010 Style `HeaderComponent` layout and spacing in `src/app/shared/components/layout/header/header.component.scss`

---

## Phase 3: User Story 1 - Value Proposition & Conversion (Priority: P1) 🎯 MVP
**Goal**: Display all core marketing sections of the landing page to unauthenticated visitors.
**Independent Test**: Load `/landingPage` and visually verify all 7 sections render correctly on desktop and mobile.

- [ ] T011 [P][US1] Implement `HeroComponent` (2-col grid, image, CTAs) in `src/app/features/landing/components/hero/`
- [ ] T012 [P] [US1] Implement `FeaturesComponent` (3-col grid, Lucide icons, cards) in `src/app/features/landing/components/features/`
- [ ] T013 [P] [US1] Implement `HowItWorksComponent` (3 numbered steps, conditional arrows) in `src/app/features/landing/components/how-it-works/`
- [ ] T014 [P] [US1] Implement `StatsComponent` (Primary bg, 4-col grid) in `src/app/features/landing/components/stats/`
- [ ] T015 [P] [US1] Implement `TestimonialsComponent` (3 cards, 5-star ratings) in `src/app/features/landing/components/testimonials/`
- [ ] T016 [P] [US1] Implement `CtaComponent` (Primary bg, dual buttons) in `src/app/features/landing/components/cta/`
- [ ] T017 [P] [US1] Implement `FaqComponent` (Accordions/list with Lucide check circles) in `src/app/features/landing/components/faq/`
- [ ] T018 [US1] Implement the main `LandingComponent` stacking the Header, the 7 section sub-components, and the Footer in `src/app/features/landing/landing.component.ts`

---

## Phase 4: User Story 2 - Auth-Aware Navigation (Priority: P1)
**Goal**: Header navigation reflects current user authentication status dynamically.
**Independent Test**: Mock the `AuthService.isAuthenticated` signal to true/false and observe the header buttons toggle between "Login/Register" and "Enter Store".

- [ ] T019 [US2] Inject `AuthService` into `HeaderComponent` and expose `isAuthenticated` signal in `src/app/shared/components/layout/header/header.component.ts`
- [ ] T020 [US2] Implement conditional `@if` blocks in `HeaderComponent` template for Login/Register vs Enter Store buttons in `src/app/shared/components/layout/header/header.component.html`

---

## Phase 5: User Story 3 - Bilingual & RTL Support (Priority: P2)
**Goal**: Landing page supports full Arabic translation and Right-to-Left styling.
**Independent Test**: Select Arabic from the language switcher in the header and verify all texts translate and layouts reverse seamlessly without a page reload.

- [ ] T021 [P] [US3] Import `LanguageSwitcherComponent` and place it in the `HeaderComponent` template in `src/app/shared/components/layout/header/header.component.ts`
- [ ] T022 [P] [US3] Apply `TranslatePipe` to all static text nodes in all landing sub-component templates `src/app/features/landing/components/*/*.html`
- [ ] T023[US3] Verify and add specific RTL overrides (margins, directional icons) to `src/styles/_rtl.scss` for the new landing page elements if needed.

---

## Phase 6: Polish & Cross-Cutting Concerns
**Purpose**: Performance optimizations, responsiveness checks, and design system alignment.

- [ ] T024 [P] Review all buttons to ensure they use proper `.btn`, `.btn-primary`, and `.btn-outline` classes
- [ ] T025 Run local tests resizing viewport to ensure `.container`, `.grid-responsive`, and `.flex-responsive` adapt cleanly
- [ ] T026 Verify all newly created components are declared as `standalone: true` and use `ChangeDetectionStrategy.OnPush` where applicable
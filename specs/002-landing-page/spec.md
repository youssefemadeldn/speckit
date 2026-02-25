# Feature Specification: VetLink Landing Page

**Feature Branch**: `002-landing-page`  
**Created**: 2026-02-25  
**Status**: Draft  
**Input**: User description: "Professional landing page for the /landingPage route of a veterinary e-commerce B2B platform..."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Value Proposition & Conversion (Priority: P1)
As a visiting veterinary clinic owner or supplier, I want to clearly understand VetLink's value proposition so that I can decide to register or start shopping.

**Why this priority**: The landing page is the primary conversion funnel for new B2B clients.
**Independent Test**: Load the landing page as an unauthenticated user. Verify that all 9 sections render correctly, the Hero CTA buttons are visible, and clicking "Start Shopping Now" redirects to the registration/login flow.

**Acceptance Scenarios**:
1. **Given** I am a new visitor, **When** I scroll down the page, **Then** I see the Hero, Features, How It Works, Stats, Testimonials, and FAQ sections in order.
2. **Given** I am on mobile, **When** I view the "How It Works" section, **Then** the connecting arrows are hidden and steps stack vertically.

---

### User Story 2 - Auth-Aware Navigation (Priority: P1)
As a user of the platform, I want the navigation header to reflect my current status (Guest vs. Logged In) so I can easily access my dashboard or log in.

**Why this priority**: Prevents friction for returning users and guides new users to auth flows.
**Independent Test**: Log in with a test account, navigate to the landing page, and verify the header shows "Enter Store" instead of "Login/Register".

**Acceptance Scenarios**:
1. **Given** I am not authenticated, **When** I view the header, **Then** I see "Login" and "Register" buttons.
2. **Given** I am authenticated, **When** I view the header, **Then** I see an "Enter Store" button that navigates to the products catalog or dashboard.

---

### User Story 3 - Bilingual & RTL Support (Priority: P2)
As an Arabic-speaking user, I want to view the landing page in Arabic with proper Right-to-Left alignment so that I can read comfortably.

**Why this priority**: Supports the Phase 16 Hybrid Localization requirement.
**Independent Test**: Use the Language Switcher in the header to change from English to Arabic. Verify text translates and layout flips (e.g., hero text on the right, image on the left).

**Acceptance Scenarios**:
1. **Given** the language is English, **When** I click "العربية", **Then** all landing page copy translates to Arabic and the layout direction becomes RTL.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST display a sticky navigation header with a backdrop blur containing the logo, anchor links, and Auth-aware CTA buttons.
- **FR-002**: System MUST render a Hero Section with a 2-column grid (text/image), badge, dual CTAs, and trust indicators.
- **FR-003**: System MUST display a Features Section with a 3-column grid containing 6 feature cards using Lucide icons.
- **FR-004**: System MUST display a "How It Works" Section with 3 numbered steps and conditional arrows (desktop only).
- **FR-005**: System MUST display a Stats Section utilizing the primary color background.
- **FR-006**: System MUST display a Testimonials Section with 3 distinct reviews, including 5-star ratings.
- **FR-007**: System MUST display a pre-footer CTA section with "Start Now" and "Contact Us" buttons.
- **FR-008**: System MUST display an FAQ Section with 4 predefined questions and answers.
- **FR-009**: System MUST display a 4-column Footer with company links, help links, social links, and copyright text.
- **FR-010**: System MUST use placeholder empty links (`href="#"`) for all footer navigation links during this sprint.
- **FR-011**: System MUST use the existing `AssetsService.productPlaceholder` as a temporary Hero Image for this sprint until a final asset is provided.

### Design & Technical Constraints (Non-Functional)
- **NFR-001**: Must use OKLCH design tokens defined in `_variables.scss` (Primary: `oklch(0.58 0.23 260)`).
- **NFR-002**: Must utilize `lucide-angular` for all iconography.
- **NFR-003**: Must be built as an Angular 21 Standalone Component leveraging Signals (`AuthService.isAuthenticated()`) for auth state.

## Success Criteria *(mandatory)*

### Measurable Outcomes
- **SC-001**: Page achieves a Google Lighthouse Performance score of 90+ (LCP < 2.5s).
- **SC-002**: Page layout passes automated responsive checks for mobile (320px), tablet (768px), and desktop (1024px+).
- **SC-003**: Passes WCAG 2.1 Level AA accessibility checks (color contrast, semantic HTML, ARIA labels).
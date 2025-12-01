# WORK BREAKDOWN STRUCTURE (WBS)
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Date:** November 18, 2025  
**Version:** 1.0  
**Project Manager:** Đặng Ngọc Trường Giang  
**Course:** SE358 - Software Project Management

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
This WBS demonstrates scope decomposition competency by breaking down the HomePet Pro project into manageable work packages. It follows PMBOK's "Create WBS" process (Section 5.4) and implements a **3-level hierarchical structure** per SE358 requirements.

**WBS Purpose:**
- **Scope Definition:** Defines ALL work required to deliver project objectives (nothing more, nothing less)
- **Assignment Clarity:** Breaks work to level where team can estimate time and assign responsibility
- **Change Control Foundation:** Provides baseline for evaluating scope change requests
- **Integration Tool:** Links to Schedule (Gantt), Budget (cost estimation), RACI (responsibility assignment)

**Academic vs Professional Context:**  
This WBS documents Phase 1 (14-week MVP) execution work while acknowledging Phase 2-3 strategic context from Charter. Phase 2-3 work packages are NOT decomposed here (out of SE358 scope).

---

## TABLE OF CONTENTS

1. [WBS Overview](#1-wbs-overview)
2. [WBS Hierarchical Structure](#2-wbs-hierarchical-structure)
3. [WBS Dictionary (Detailed Work Package Descriptions)](#3-wbs-dictionary)
4. [Scope Baseline & Exclusions](#4-scope-baseline--exclusions)
5. [Scope-Related Risks](#5-scope-related-risks)
6. [Change Control Process](#6-change-control-process)
7. [Cross-References](#7-cross-references)
8. [Approval & Sign-off](#8-approval--sign-off)

---

## 1. WBS OVERVIEW

### 1.1 Decomposition Approach

**Method:** 100% Rule - The WBS includes 100% of work defined by project scope (Charter Section 6) and ONLY that work. Each decomposition level represents 100% of its parent's scope.

**Levels:**
- **Level 1 (Project Root):** HomePet Pro Phase 1 MVP
- **Level 2 (Major Deliverables):** 7 major deliverable categories aligned with PMBOK knowledge areas + product components
- **Level 3 (Work Packages):** Specific tasks assignable to team members with time/cost estimation capability

**Stopping Rule:** Decomposition stops at Level 3 when:
- Work package can be realistically estimated (within ±20% accuracy)
- Work package can be assigned to single team member as primary owner
- Work package duration is 3-20 hours (not too granular, not too large)
- Work package produces verifiable deliverable (document, code module, test result)

### 1.2 WBS Scope Coverage

This WBS covers **Phase 1 (Weeks 1-14)** scope as defined in Charter Section 6.1:

✅ **INCLUDED:**
- Project Management artifacts (Charter, WBS, Gantt, Budget, Quality/Risk/Resource/Communications plans)
- Customer Mobile App (PWA) - 8 core features
- Provider Mobile App (PWA) - 6 core features  
- Admin Web Dashboard - 5 core modules
- Stakeholder engagement activities (clinic recruitment, user interviews, UAT)
- Agile simulation (mini-sprint, Agile vs Waterfall analysis)
- Project closure (final report, presentation, lessons learned)

❌ **EXCLUDED (Phase 2+ Scope):**
- Payment gateway integration (VNPay/Momo)
- Native mobile apps (iOS/Android store submission)
- Geographic expansion beyond HCMC
- Professional services expansion (physiotherapy, behavioral, dental, nutrition)
- Telehealth integration
- B2B corporate wellness programs

### 1.3 WBS Coding System

**Format:** `X.Y` where:
- `X` = Level 2 Major Deliverable (1-7)
- `Y` = Level 3 Work Package within deliverable (1-n)

**Example:** `3.5` = Deliverable 3 (Customer Mobile App), Work Package 5 (Service Search & Filter)

**Usage:** WBS codes will be used as task prefixes in Gantt Chart and RACI Matrix for traceability.

---

## 2. WBS HIERARCHICAL STRUCTURE

### LEVEL 1: PROJECT ROOT
**0.0 HomePet Pro Phase 1 MVP** (14 Weeks)

---

### LEVEL 2: MAJOR DELIVERABLES (7 Categories)

```
0.0 HomePet Pro Phase 1 MVP
│
├─ 1.0 PROJECT MANAGEMENT
│
├─ 2.0 BUSINESS ANALYSIS & REQUIREMENTS
│
├─ 3.0 SYSTEM DESIGN & ARCHITECTURE
│
├─ 4.0 DEVELOPMENT & IMPLEMENTATION
│
├─ 5.0 QUALITY ASSURANCE & TESTING
│
├─ 6.0 DEPLOYMENT & LAUNCH
│
└─ 7.0 PROJECT CLOSURE
```

---

### LEVEL 3: WORK PACKAGES (Detailed Breakdown)

#### **1.0 PROJECT MANAGEMENT**

```
1.0 PROJECT MANAGEMENT
│
├─ 1.1 Project Initiation
│   ├─ Develop Project Charter (business case, objectives, scope, roadmap)
│   ├─ Create Stakeholder Register (Power/Interest Matrix, engagement strategies)
│   └─ Conduct Charter defense presentation
│
├─ 1.2 Project Planning
│   ├─ Create WBS (3-level decomposition, scope baseline)
│   ├─ Develop Schedule (Gantt Chart, critical path, milestones)
│   ├─ Prepare Budget (bottom-up estimation, ₫477M reconciliation)
│   ├─ Define Quality Plan (UAT scenarios, testing strategy, quality gates)
│   ├─ Build Risk Register (scope/technical/schedule/budget risks, response strategies)
│   ├─ Create Resource Plan (RACI Matrix, team assignments, workload distribution)
│   └─ Design Communications Plan (stakeholder engagement tactics, meeting schedules)
│
├─ 1.3 Project Execution & Monitoring
│   ├─ Conduct daily standups (Weeks 6-13)
│   ├─ Track progress in Gantt Chart (update completion %)
│   ├─ Monitor budget (actual vs planned spending)
│   ├─ Manage scope changes (SCR process, instructor approval)
│   └─ Facilitate team coordination (1-on-1s, retrospectives)
│
└─ 1.4 Stakeholder Management
    ├─ Recruit 20 clinics (Week 3-6, pitch deck, onboarding)
    ├─ Conduct instructor reviews (weekly submissions, defense presentations)
    ├─ Coordinate team collaboration (meeting minutes, Trello updates)
    └─ Provide monthly stakeholder updates (clinic count, UAT results)
```

---

#### **2.0 BUSINESS ANALYSIS & REQUIREMENTS**

```
2.0 BUSINESS ANALYSIS & REQUIREMENTS
│
├─ 2.1 User Research
│   ├─ Design interview script (hypothesis validation)
│   ├─ Recruit 10-15 pet owners (₫200k incentive)
│   ├─ Conduct user interviews (1-hour sessions)
│   ├─ Analyze findings (H1: Cash payment ≥60%, H3: Premium pricing ≥70%)
│   └─ Document user personas (Premium Pet Owner, Professional Clinic)
│
├─ 2.2 Requirements Definition
│   ├─ Define functional requirements (booking flow, license verification, real-time tracking)
│   ├─ Define non-functional requirements (PWA offline capability, response time <2s, security)
│   ├─ Create use cases (customer booking, provider job acceptance, admin verification)
│   └─ Prioritize requirements (MoSCoW: Must-have, Should-have, Could-have, Won't-have)
│
└─ 2.3 Requirements Validation
    ├─ Review requirements with instructor (Week 3-5)
    ├─ Validate with Figma prototypes (usability testing, 5 participants)
    └─ Document scope exclusions (payment integration, native apps, multi-city)
```

---

#### **3.0 SYSTEM DESIGN & ARCHITECTURE**

```
3.0 SYSTEM DESIGN & ARCHITECTURE
│
├─ 3.1 Technical Architecture
│   ├─ Design 3-tier architecture (PWA frontend, API backend, PostgreSQL database)
│   ├─ Select technology stack (React/Flutter PWA, Node.js/Django, AWS/GCP)
│   ├─ Define API specifications (RESTful endpoints, authentication, authorization)
│   └─ Plan infrastructure (staging/production environments, CI/CD pipeline)
│
├─ 3.2 Database Design
│   ├─ Create Entity-Relationship Diagram (users, providers, bookings, services, licenses)
│   ├─ Design database schema (tables, relationships, constraints)
│   ├─ Define indexes (query performance optimization)
│   └─ Plan data validation rules (email format, VN phone format, license number)
│
└─ 3.3 UI/UX Design
    ├─ Create user flow diagrams (customer: search → book → track → review)
    ├─ Design wireframes (customer app: 8 screens, provider app: 6 screens, admin: 5 modules)
    ├─ Build Figma high-fidelity prototypes (interactive, clickable)
    ├─ Conduct usability testing (5 participants, SUS ≥4.0 target)
    └─ Iterate based on feedback (refine booking flow, simplify navigation)
```

---

#### **4.0 DEVELOPMENT & IMPLEMENTATION**

```
4.0 DEVELOPMENT & IMPLEMENTATION
│
├─ 4.1 Customer Mobile App (PWA)
│   ├─ User authentication (phone OTP, profile management, pet profiles)
│   ├─ Service discovery (home dashboard, category browsing, search & filter)
│   ├─ Provider selection (provider profile view, ratings/reviews, verified badge)
│   ├─ Booking workflow (service selection, date/time picker, address entry, confirmation)
│   ├─ Booking management (status tracking, cancellation, contact provider)
│   ├─ Real-time tracking (Google Maps, ETA countdown, provider location)
│   ├─ Rating & review (1-5 stars, text feedback)
│   ├─ Booking history (completed bookings, receipts, "Book Again")
│   └─ PWA optimization (service worker, offline mode, Add to Home Screen)
│
├─ 4.2 Provider Mobile App (PWA)
│   ├─ Provider onboarding (registration, license upload, pending verification)
│   ├─ Provider authentication (phone OTP, profile editing)
│   ├─ Job dashboard (incoming requests, accept/decline, auto-decline 10min timer)
│   ├─ Schedule management (calendar view, availability toggle, earnings calculation)
│   ├─ Job execution (Google Maps navigation, "I've Arrived", "Service Completed")
│   ├─ Job history (completed jobs, customer ratings, earnings report)
│   └─ PWA optimization (offline capability, geolocation tracking)
│
├─ 4.3 Admin Web Dashboard
│   ├─ Admin authentication (email + password + 2FA, role-based access control)
│   ├─ Provider verification (manual license review, approve/reject, audit trail)
│   ├─ Booking management (all bookings view, manual cancellation, reports)
│   ├─ Dispute resolution (flagged bookings, admin decisions, 3 strikes policy)
│   ├─ Analytics dashboard (KPIs, booking trends, provider performance, CSV export)
│   └─ System configuration (service categories, pricing guidelines, notification templates)
│
└─ 4.4 Backend & Infrastructure
    ├─ API development (RESTful endpoints, authentication, authorization)
    ├─ Database implementation (PostgreSQL setup, migrations, seed data)
    ├─ Third-party integrations (Google Maps API, SMS gateway, Firebase Storage)
    └─ Cloud deployment (AWS/GCP setup, environment configuration, monitoring)
```

---

#### **5.0 QUALITY ASSURANCE & TESTING**

```
5.0 QUALITY ASSURANCE & TESTING
│
├─ 5.1 Test Planning
│   ├─ Define test strategy (unit, integration, system, UAT)
│   ├─ Create test cases (booking flow, license verification, real-time tracking)
│   ├─ Prepare test data (sample users, providers, bookings)
│   └─ Define acceptance criteria (UAT success rate ≥90%, SUS ≥4.0, Lighthouse ≥90)
│
├─ 5.2 Automated Testing
│   ├─ Unit testing (backend API endpoints, business logic validation)
│   ├─ Integration testing (API-database interactions, third-party API calls)
│   ├─ E2E testing (critical user flows: booking, provider acceptance, admin verification)
│   └─ Performance testing (response time <2s, load testing for 100 concurrent users)
│
├─ 5.3 Manual Testing
│   ├─ Functional testing (feature verification against requirements)
│   ├─ Usability testing (navigation, error handling, user feedback)
│   ├─ Compatibility testing (iOS Safari, Android Chrome, desktop browsers)
│   └─ Security testing (authentication, authorization, data validation)
│
├─ 5.4 User Acceptance Testing (UAT)
│   ├─ Recruit 20-30 pet owners (Week 12)
│   ├─ Prepare UAT scenarios (Task 1: Book vet visit, Task 2: Search providers, Task 3: Track booking, Task 4: Rate provider)
│   ├─ Conduct UAT sessions (in-person/remote, 30-45 min per participant)
│   ├─ Collect quantitative data (success rate, time on task, SUS questionnaire)
│   ├─ Collect qualitative feedback (usability issues, confusion points, feature requests)
│   └─ Document UAT results (success rate ≥90%, SUS ≥4.0, bug priority list)
│
└─ 5.5 Bug Fixing & Regression Testing
    ├─ Prioritize bugs (critical: blocks booking → fix immediately, minor: cosmetic → Phase 2)
    ├─ Fix critical bugs (Week 12-13)
    ├─ Conduct regression testing (verify fixes didn't break other features)
    └─ Final QA sign-off (all critical bugs resolved, acceptance criteria met)
```

---

#### **6.0 DEPLOYMENT & LAUNCH**

```
6.0 DEPLOYMENT & LAUNCH
│
├─ 6.1 Pre-Launch Preparation
│   ├─ Conduct final code review (security, performance, code quality)
│   ├─ Prepare deployment checklist (environment variables, database migrations, DNS)
│   ├─ Create rollback plan (backup database, previous version deployment)
│   └─ Coordinate clinic onboarding (20 clinics ready, provider accounts activated)
│
├─ 6.2 Production Deployment
│   ├─ Deploy backend API (production environment, health checks)
│   ├─ Deploy PWAs (customer app, provider app hosting)
│   ├─ Deploy admin dashboard (web hosting, SSL certificate)
│   ├─ Configure monitoring (error tracking, uptime monitoring, performance alerts)
│   └─ Verify production functionality (smoke testing, critical path validation)
│
├─ 6.3 Alpha Launch (Week 14)
│   ├─ Activate 20 clinic accounts (provider onboarding complete)
│   ├─ Launch to limited user group (clinic referrals, UAT participants)
│   ├─ Monitor system performance (uptime, response time, error rates)
│   ├─ Provide user support (hotline, FAQ, troubleshooting guide)
│   └─ Collect launch metrics (bookings, ratings, user engagement)
│
└─ 6.4 Post-Launch Support
    ├─ Monitor production issues (bug reports, user complaints)
    ├─ Apply hotfixes (critical bugs only, avoid feature changes)
    ├─ Document technical debt (issues to address in Phase 2)
    └─ Prepare Phase 2 handoff package (codebase documentation, deployment guide, roadmap)
```

---

#### **7.0 PROJECT CLOSURE**

```
7.0 PROJECT CLOSURE
│
├─ 7.1 Agile Simulation & Comparison Analysis
│   ├─ Assign Scrum roles (Product Owner, Scrum Master, Dev Team)
│   ├─ Create Sprint Backlog (select 3-5 features from WBS)
│   ├─ Conduct 2 Daily Scrums (3 questions per member: What did yesterday? What today? Blockers?)
│   ├─ Hold Sprint Review (demo completed work to Product Owner)
│   ├─ Conduct Sprint Retrospective (what worked, what didn't, improvements)
│   ├─ Choose management area for comparison (Risk, Schedule, Quality, or Resources)
│   ├─ Build case study (Waterfall vs Agile in chosen area, pros/cons, recommendations)
│   └─ Write comparison analysis (2-3 pages)
│
├─ 7.2 Final Documentation
│   ├─ Compile PM artifacts (Charter, WBS, Gantt, Budget, Quality/Risk/Resource/Comms plans)
│   ├─ Write Final Report (12-15 pages: business case, objectives, scope, management approach, Sprint results, lessons learned)
│   ├─ Prepare Final Presentation (15 minutes, visual slides, Q&A preparation)
│   ├─ Document technical artifacts (codebase structure, deployment guide, API documentation)
│   └─ Archive project files (Google Drive/GitHub, version history preserved)
│
├─ 7.3 Project Evaluation
│   ├─ Evaluate Charter objectives (SMART goals achievement vs actual results)
│   ├─ Document final metrics (20 clinics onboarded, UAT success rate, SUS score, booking count)
│   ├─ Assess stakeholder satisfaction (clinic feedback, instructor evaluation)
│   └─ Write Project Closure Report (3-5 pages: accomplishments, challenges, recommendations)
│
├─ 7.4 Lessons Learned
│   ├─ Conduct final team retrospective (full 14-week reflection)
│   ├─ Document successes (what worked well, best practices to replicate)
│   ├─ Document challenges (obstacles encountered, how overcome)
│   ├─ Document improvements (what to do differently next time)
│   ├─ Each member writes Personal Reflection (1-2 pages: knowledge gained, skills developed, AI usage experience)
│   └─ Create Lessons Learned template (for future teams)
│
└─ 7.5 Knowledge Transfer & Handoff
    ├─ Deliver Final Presentation (Week 13, instructor and class)
    ├─ Submit all deliverables (Final Report, Closure Report, code repository)
    ├─ Prepare Phase 2 roadmap (prioritized feature backlog, technical debt, recommendations)
    └─ Conduct formal project sign-off (instructor approval, final grade received)
```

---

## 3. WBS DICTIONARY

This section provides descriptions for ALL Level 3 work packages. Format: **WBS Code | Deliverable | Effort | Owner | Key Activities | Success Criteria**

---

### **1.0 PROJECT MANAGEMENT**

**1.1 Project Initiation** | Charter v4.0, Stakeholder Register v2.0 | 30h | PM | Research market, define SMART objectives, identify 10 stakeholders, conduct Power/Interest analysis, document engagement strategies | Instructor approval Week 2, ≥85/100 score

**1.2 Project Planning** | WBS, Gantt Chart, Budget, Quality/Risk/Resource/Comms Plans | 90h | PM (lead), Cost Analyst (budget), QA Lead (quality/risk) | Decompose scope (3 levels), create schedule with critical path, bottom-up budget estimation (₫477M reconciliation), define quality gates (UAT ≥90%), build Risk Register (SR-01 to SR-05), create RACI Matrix, design stakeholder communication matrix | All plans instructor-approved by Week 9, artifacts integrated (WBS→Gantt→Budget→RACI)

**1.3 Project Execution & Monitoring** | Daily standups, Progress tracking, Budget monitoring, SCR processing | 60h | PM | Conduct daily standups (Weeks 6-13, 15min), update Gantt Chart (completion %), track actual vs planned costs, process scope change requests (SCR workflow), facilitate retrospectives (Phase A/B/C) | On-time milestone delivery (M1-M5), budget variance ≤10%, zero uncontrolled scope creep

**1.4 Stakeholder Management** | 20 clinics onboarded, Instructor reviews, Team coordination, Monthly updates | 50h | PM (lead), QA Lead (clinic recruitment) | Recruit 20 HCMC clinics (pitch deck, Week 3-6), conduct weekly instructor reviews (artifact submissions), coordinate team (1-on-1s, meeting minutes), provide monthly stakeholder updates (clinic count, UAT results) | 20 clinics onboarded by Week 6, instructor satisfaction ≥4/5, zero team conflicts escalated

---

### **2.0 BUSINESS ANALYSIS & REQUIREMENTS**

**2.1 User Research** | User Research Report, Hypothesis validation, User personas | 25h | QA Lead | Design interview script (20 questions), recruit 10-15 pet owners (₫200k incentive), conduct 1-hour interviews, analyze hypothesis acceptance rates (H1: Cash ≥60%, H3: Premium pricing ≥70%), document user personas | 10+ interviews completed, H1 and H3 validated, data-driven scope decisions

**2.2 Requirements Definition** | Functional requirements, Non-functional requirements, Use cases, MoSCoW prioritization | 20h | PM (lead), QA Lead (validation) | Define functional requirements (booking flow, license verification, real-time tracking), define non-functional requirements (PWA offline, response time <2s, security), create use cases (customer booking, provider job acceptance, admin verification), prioritize features (MoSCoW) | Requirements traceable to Charter objectives, zero ambiguous requirements, instructor-validated

**2.3 Requirements Validation** | Instructor review sign-off, Figma prototype testing results, Scope exclusions documented | 12h | PM | Review requirements with instructor (Week 3-5), validate with Figma prototypes (usability testing, 5 participants, SUS ≥4.0), document scope exclusions (payment integration, native apps, multi-city) | Requirements approved Week 5, Figma prototype SUS ≥4.0, scope baseline frozen

---

### **3.0 SYSTEM DESIGN & ARCHITECTURE**

**3.1 Technical Architecture** | Architecture diagram, Technology stack selection, API specifications, Infrastructure plan | 18h | PM (simulated Dev Lead role) | Design 3-tier architecture (PWA frontend, API backend, PostgreSQL), select tech stack (React/Flutter PWA, Node.js/Django, AWS/GCP), define RESTful API specs (authentication, authorization), plan infrastructure (staging/production, CI/CD) | Architecture supports Phase 1 requirements, scalable to Phase 2 (payment, multi-city), instructor-approved

**3.2 Database Design** | Entity-Relationship Diagram, Database schema, Indexes, Validation rules | 15h | PM (simulated Data Architect) | Create ERD (users, providers, bookings, services, licenses), design schema (tables, relationships, constraints), define indexes (query performance), plan validation rules (email format, VN phone format) | Schema normalized (3NF), supports all use cases, future-ready fields (payment_method, city_id)

**3.3 UI/UX Design** | User flow diagrams, Wireframes, Figma prototypes, Usability testing results | 30h | QA Lead (UX research), PM (review) | Create user flows (customer: search→book→track→review), design wireframes (customer: 8 screens, provider: 6 screens, admin: 5 modules), build Figma prototypes (interactive, clickable), conduct usability testing (5 participants, SUS ≥4.0), iterate based on feedback | Figma prototypes approved Week 7, usability testing SUS ≥4.0, zero critical usability issues

---

### **4.0 DEVELOPMENT & IMPLEMENTATION**

**4.1 Customer Mobile App (PWA)** | Customer PWA (9 features: authentication, service discovery, booking, tracking, rating, history, PWA optimization) | 60h | PM (simulated Frontend Dev) | Implement phone OTP authentication, build home dashboard with service categories, create search & filter (geolocation, price, rating), develop booking workflow (service selection→date/time→address→confirmation), implement real-time tracking (Google Maps, ETA countdown), build rating & review system (1-5 stars, text feedback), create booking history with receipts, optimize PWA (service worker, offline mode, Lighthouse ≥90) | All 9 features functional, unit tests passing, integration tests passing, PWA Lighthouse score ≥90

**4.2 Provider Mobile App (PWA)** | Provider PWA (7 features: onboarding, authentication, job dashboard, schedule, job execution, history, PWA optimization) | 50h | PM (simulated Full-Stack Dev) | Build provider onboarding (license upload, pending verification), implement phone OTP authentication, create job dashboard (accept/decline, auto-decline 10min timer), develop schedule management (calendar, availability toggle, earnings calculation from completed bookings), integrate Google Maps navigation ("I've Arrived", "Service Completed"), build job history with earnings report, optimize PWA (offline, geolocation tracking) | All 7 features functional, 10-minute auto-decline timer working, earnings calculated from real booking data, Lighthouse ≥90

**4.3 Admin Web Dashboard** | Admin Dashboard (6 modules: authentication, provider verification, booking management, dispute resolution, analytics, system configuration) | 50h | PM (simulated Frontend Dev + Full-Stack Dev) | Implement admin authentication (email + password + 2FA, RBAC), build provider verification module (manual license review, approve/reject, audit trail), create booking management (all bookings view, manual cancellation, reports), develop dispute resolution (flagged bookings, admin decisions, 3 strikes policy), design analytics dashboard (KPIs, booking trends, provider performance, CSV export), build system configuration (service categories, pricing guidelines, notification templates) | All 6 modules functional, 20 clinics verified by Week 6, audit trail complete, analytics dashboard provides actionable insights

**4.4 Backend & Infrastructure** | API endpoints, Database implementation, Third-party integrations, Cloud deployment | 55h | PM (simulated Backend Dev) | Develop RESTful API (authentication, authorization, CRUD operations), implement PostgreSQL database (migrations, seed data), integrate third-party APIs (Google Maps, SMS gateway, Firebase Storage), deploy to AWS/GCP (staging/production environments, monitoring, health checks) | API response time <2s, database supports 100 concurrent users, third-party integrations functional, 99% uptime in staging

---

### **5.0 QUALITY ASSURANCE & TESTING**

**5.1 Test Planning** | Test strategy, Test cases, Test data, Acceptance criteria | 12h | QA Lead | Define test strategy (unit, integration, system, UAT), create test cases (booking flow, license verification, real-time tracking), prepare test data (sample users, providers, bookings), define acceptance criteria (UAT ≥90%, SUS ≥4.0, Lighthouse ≥90) | Test strategy covers all critical paths, test cases traceable to requirements, acceptance criteria aligned with Charter

**5.2 Automated Testing** | Unit tests, Integration tests, E2E tests, Performance tests | 35h | PM (simulated Backend Dev + QA Automation) | Write unit tests (backend API endpoints, business logic), develop integration tests (API-database interactions, third-party API calls), create E2E tests (booking flow, provider acceptance, admin verification), conduct performance testing (response time <2s, 100 concurrent users) | Unit test coverage ≥80%, integration tests passing, E2E tests covering critical paths, performance targets met

**5.3 Manual Testing** | Functional testing results, Usability testing feedback, Compatibility testing report, Security testing findings | 25h | QA Tester (lead), QA Lead (coordination) | Conduct functional testing (feature verification against requirements), perform usability testing (navigation, error handling, user feedback), test compatibility (iOS Safari, Android Chrome, desktop browsers), perform security testing (authentication, authorization, data validation) | All functional requirements verified, zero critical usability issues, compatible with target browsers, no critical security vulnerabilities

**5.4 User Acceptance Testing (UAT)** | UAT Results Report, Bug priority list, Success rate metrics, SUS score | 35h | QA Tester (lead), QA Lead (coordination), PM (support) | Recruit 20-30 pet owners (Week 12), prepare UAT scenarios (4 tasks: book vet visit, search providers, track booking, rate provider), conduct UAT sessions (in-person/remote, 30-45min), collect quantitative data (success rate, time on task, SUS questionnaire), collect qualitative feedback (usability issues, feature requests), document UAT results | UAT success rate ≥90%, SUS ≥4.0, 20+ participants completed, critical bugs identified for fixing

**5.5 Bug Fixing & Regression Testing** | Bug fixes (critical), Regression test results, QA sign-off | 20h | PM (simulated Dev Team), QA Tester (verification), QA Lead (sign-off) | Prioritize bugs (critical: blocks booking→fix immediately, minor: cosmetic→Phase 2), fix critical bugs (Week 12-13), conduct regression testing (verify fixes didn't break other features), obtain final QA sign-off | All critical bugs resolved by Week 13, regression tests passing, QA sign-off obtained, ready for launch

---

### **6.0 DEPLOYMENT & LAUNCH**

**6.1 Pre-Launch Preparation** | Code review report, Deployment checklist, Rollback plan, Clinic onboarding complete | 15h | PM (coordination), QA Lead (QA sign-off) | Conduct final code review (security, performance, code quality), prepare deployment checklist (environment variables, database migrations, DNS), create rollback plan (backup database, previous version), coordinate clinic onboarding (20 clinics ready, accounts activated) | Code review passed, deployment checklist complete, rollback plan tested, 20 clinics ready for launch

**6.2 Production Deployment** | Backend API deployed, PWAs deployed, Admin dashboard deployed, Monitoring configured | 12h | PM (simulated DevOps) | Deploy backend API (production environment, health checks), deploy PWAs (customer app, provider app hosting), deploy admin dashboard (web hosting, SSL certificate), configure monitoring (error tracking, uptime monitoring, performance alerts), verify production functionality (smoke testing) | All systems deployed to production, monitoring active, smoke tests passing, production ready for launch

**6.3 Alpha Launch (Week 14)** | 20 clinic accounts activated, Limited user launch, System monitoring, User support, Launch metrics | 20h | PM (lead), QA Lead (support) | Activate 20 clinic accounts (provider onboarding complete), launch to limited user group (clinic referrals, UAT participants), monitor system performance (uptime, response time, error rates), provide user support (hotline, FAQ, troubleshooting), collect launch metrics (bookings, ratings, user engagement) | Alpha launch successful Week 14, 20 clinics active, zero critical production issues, user support responsive (<1 hour response time)

**6.4 Post-Launch Support** | Issue monitoring, Hotfixes applied, Technical debt documented, Phase 2 handoff package | 15h | PM (coordination), QA Lead (issue triage) | Monitor production issues (bug reports, user complaints), apply hotfixes (critical bugs only, avoid feature changes), document technical debt (issues to address in Phase 2), prepare Phase 2 handoff package (codebase documentation, deployment guide, roadmap) | Production stable (99% uptime), critical hotfixes applied <24 hours, technical debt documented, Phase 2 handoff ready

---

### **7.0 PROJECT CLOSURE**

**7.1 Agile Simulation & Comparison Analysis** | Sprint Backlog, Daily Scrum minutes (2 sessions), Sprint Retrospective, Agile vs Waterfall comparison (2-3 pages) | 18h | Full Team (collaborative) | Assign Scrum roles (PM=Scrum Master, QA Lead=Product Owner, Cost Analyst=Dev Team), create Sprint Backlog (3-5 features from WBS), conduct 2 Daily Scrums (3 questions per member), hold Sprint Review (demo completed work), conduct Sprint Retrospective (what worked, what didn't, improvements), choose management area for comparison (Risk, Schedule, Quality, or Resources), build case study (Waterfall vs Agile in chosen area), write comparison analysis (2-3 pages) | Scrum roles assigned, 2 Daily Scrums documented, Sprint Retrospective completed, comparison analysis data-backed, instructor-validated

**7.2 Final Documentation** | Final Report (12-15 pages), Final Presentation (15 min), Technical documentation, Project archive | 40h | PM (lead), Full Team (contributions) | Compile PM artifacts (Charter, WBS, Gantt, Budget, Quality/Risk/Resource/Comms plans), write Final Report (business case, objectives, scope, management approach, Sprint results, lessons learned), prepare Final Presentation (visual slides, Q&A preparation), document technical artifacts (codebase structure, deployment guide, API docs), archive project files (Google Drive/GitHub) | Final Report 12-15 pages (comprehensive), Final Presentation ready (15 min + Q&A), all artifacts archived with version history

**7.3 Project Evaluation** | Charter objectives evaluation, Final metrics report, Stakeholder satisfaction assessment, Project Closure Report (3-5 pages) | 15h | PM | Evaluate Charter objectives (SMART goals achievement vs actual results), document final metrics (20 clinics onboarded, UAT success rate, SUS score, booking count), assess stakeholder satisfaction (clinic feedback, instructor evaluation), write Project Closure Report (accomplishments, challenges, recommendations) | Charter objectives evaluated objectively, final metrics documented, stakeholder satisfaction ≥4/5, Closure Report 3-5 pages

**7.4 Lessons Learned** | Final retrospective, Lessons Learned documentation, Personal Reflections (1-2 pages each member) | 12h | Full Team | Conduct final team retrospective (full 14-week reflection), document successes (what worked well, best practices), document challenges (obstacles encountered, how overcome), document improvements (what to do differently next time), each member writes Personal Reflection (knowledge gained, skills developed, AI usage experience), create Lessons Learned template | Final retrospective completed, Lessons Learned comprehensive (successes/challenges/improvements), Personal Reflections honest (1-2 pages each)

**7.5 Knowledge Transfer & Handoff** | Final Presentation delivered, All deliverables submitted, Phase 2 roadmap, Formal sign-off | 10h | PM | Deliver Final Presentation (Week 13, instructor and class), submit all deliverables (Final Report, Closure Report, code repository), prepare Phase 2 roadmap (prioritized backlog, technical debt, recommendations), conduct formal project sign-off (instructor approval) | Final Presentation delivered Week 13, all deliverables submitted on time, Phase 2 roadmap prepared, instructor sign-off obtained, final grade received

---

## 4. SCOPE BASELINE & EXCLUSIONS

### 4.1 Scope Baseline (What IS Included in Phase 1)

The scope baseline represents 100% of work required to achieve Phase 1 objectives per Charter Section 6.1:

✅ **PRODUCT DELIVERABLES:**
1. **Customer Mobile App (PWA)** - 12 features (authentication, onboarding, home dashboard, search, provider profile, booking, booking management, tracking, rating, history, receipts, PWA optimization)
2. **Provider Mobile App (PWA)** - 7 features (onboarding, authentication, job dashboard, schedule, navigation, job history, PWA optimization)
3. **Admin Web Dashboard** - 6 modules (authentication, provider verification, booking management, dispute resolution, analytics, system configuration)

✅ **PROJECT MANAGEMENT DELIVERABLES:**
1. Project Charter (v4.0)
2. Stakeholder Register (v2.0 Streamlined)
3. Work Breakdown Structure (3-level) + WBS Dictionary
4. Schedule (Gantt Chart) with critical path + milestones
5. Budget (Bottom-up) + Cost baseline
6. Quality Management Plan + UAT scenarios
7. Risk Management Plan + Risk Register
8. Resource Management Plan + RACI Matrix
9. Communications Management Plan + Kick-off Meeting minutes
10. Agile vs Waterfall Comparison Analysis
11. Final Report (12-15 pages)
12. Final Presentation (15 minutes)
13. Project Closure Report (3-5 pages)
14. Lessons Learned + Personal Reflections

✅ **VALIDATION DELIVERABLES:**
1. Clinic recruitment (20 clinics onboarded)
2. User research (10-15 interviews, hypothesis validation)
3. UAT (20-30 participants, ≥90% success rate, ≥4.0 SUS)
4. Phase A, B, C Retrospectives (200-300 words each)

---

### 4.2 Out of Scope (Phase 2+ Features - NOT in Phase 1)

The following features are EXPLICITLY EXCLUDED from Phase 1 scope per Charter Section 4 strategic decisions:

❌ **PAYMENT INTEGRATION:**
- VNPay/Momo API integration (₫120M cost deferred to Phase 2)
- PCI-DSS compliance audit
- Online payment workflow (credit card, e-wallet)
- Automatic payment collection
- **Rationale:** Phase 1 proves booking demand; payment monetization only justified if ≥1,000 monthly bookings achieved

❌ **NATIVE MOBILE APPS:**
- iOS App Store submission
- Android Google Play submission
- Native app features (push notifications, background location)
- **Rationale:** PWA bypasses 2-7 day app review delays; native apps Phase 2 if PWA proves user engagement

❌ **GEOGRAPHIC EXPANSION:**
- Multi-city deployment (Hanoi, Da Nang, Can Tho)
- City selection dropdown in app
- Multi-region database sharding
- **Rationale:** 3-person team cannot QA multiple markets; HCMC focus enables intensive iteration

❌ **PROFESSIONAL SERVICES EXPANSION:**
- Pet physiotherapy provider onboarding
- Certified behavioral training services
- Mobile pet dental cleaning
- Pet nutrition consulting
- **Rationale:** Phase 1 validates basic vet + grooming demand; adjacent services added Phase 2 after proof-of-concept

❌ **ADVANCED FEATURES:**
- Telehealth (video consultation)
- Pet insurance partnerships
- B2B corporate wellness programs
- Prescription delivery
- Multi-language support (English, Chinese)
- In-app messaging/chat
- Loyalty program/rewards
- **Rationale:** Advanced features require Phase 1 user base and retention data to design effectively

❌ **AUTOMATION:**
- Automated veterinary license verification (government API doesn't exist yet)
- AI-powered service recommendations
- Dynamic pricing algorithms
- Automated dispute resolution
- **Rationale:** Manual processes acceptable for 20-clinic pilot; automation ROI justified only at 100+ provider scale

---

### 4.3 Change Control Process

**Purpose:** Prevent scope creep (Risk SR-01 in Stakeholder Register) by establishing formal process for evaluating scope change requests.

**Trigger:** Any request that would:
- Add/remove Level 2 deliverable (major scope change)
- Add/remove Level 3 work package (moderate scope change)
- Change success criteria (e.g., lower UAT target from 90% to 80%)
- Impact budget by >₫10M or schedule by >1 week

**Process:**
1. **Requestor submits Scope Change Request (SCR)** including:
   - Requested change description
   - Business justification (why needed?)
   - Impact assessment (time, cost, quality, resources)
   - Alternative options considered

2. **PM evaluates impact** (within 48 hours):
   - Consult with affected team members (QA Lead, Cost Analyst)
   - Assess impact on critical path, budget, quality
   - Determine if change is "must-have" (blocks success criteria) or "nice-to-have" (Phase 2 candidate)

3. **PM presents SCR to Instructor (Project Sponsor):**
   - Recommendation: Approve, Reject, or Defer to Phase 2
   - If Approve: updated WBS, Gantt, Budget
   - If Reject: rationale and alternative solution
   - If Defer: add to Phase 2 backlog with priority

4. **Instructor decision (final authority):**
   - Approved changes: update scope baseline, communicate to team, document in Change Log
   - Rejected changes: communicate rationale, close SCR
   - Deferred changes: add to Phase 2 backlog

5. **Update affected artifacts:**
   - WBS (add/remove work packages)
   - Gantt (re-sequence tasks, update critical path)
   - Budget (adjust cost baseline)
   - Risk Register (assess new risks from change)

**Change Log Format:**

| SCR ID | Date | Change Description | Requestor | Impact (Time/Cost) | Decision | Rationale |
|--------|------|-------------------|-----------|-------------------|----------|-----------|
| SCR-001 | Week 5 | Add in-app chat | Pet Owner | +2 weeks, +₫50M | Deferred to Phase 2 | Not critical for booking demand validation |
| SCR-002 | Week 8 | Reduce UAT from 30 to 20 participants | PM | -1 week, -₫4M | Approved | 20 sufficient for statistical significance |

**Authority Levels:**
- **PM can approve:** Minor changes <₫5M, <3 days, no WBS Level 2 impact
- **Instructor must approve:** All major changes (Level 2 deliverable changes, >₫10M, >1 week)

---

## 5. SCOPE-RELATED RISKS

Per SE358 Week 3 requirement: "List at least 3 scope-related risks" - the following table documents identified scope risks:

| Risk ID | Scope Risk Event | Root Cause | Probability | Impact | Project Consequence | Response Strategy |
|---------|-----------------|-----------|-------------|--------|-------------------|------------------|
| **SR-01** | **Scope Creep** | Instructor requests mid-project feature additions (e.g., "Add payment integration to Phase 1") OR team self-inflicts "gold-plating" (e.g., building advanced analytics not in WBS) | 40% (Medium) | High (4/5) | Delays M4 Feature Complete (Week 12), consumes contingency budget, forces cut of planned features to fit timeline | **MITIGATE:** Implement formal Change Control Process (Section 4.3). All WBS Level 2/3 changes require Instructor approval. Weekly scope reviews in standups to catch self-inflicted scope creep early. Maintain Phase 2 backlog to redirect "nice-to-have" requests. |
| **SR-02** | **Requirement Misunderstanding** | Team builds wrong features due to unclear requirements (e.g., interprets "real-time tracking" as actual GPS tracking instead of simulated ETA display) | 30% (Low-Medium) | High (4/5) | Rework delays (rebuild features from scratch), lowers UAT success rate (<90%), damages instructor confidence in PM competency | **MITIGATE:** Weekly requirements review with Instructor (Weeks 3-5). Use Figma prototypes for visual confirmation before coding. Conduct user research (Week 4-5) to validate assumptions. Document requirements in WBS Dictionary with acceptance criteria. |
| **SR-03** | **Scope Underestimation** | WBS missing critical work packages (e.g., forgot to include "error handling" or "data migration scripts"), discovered mid-execution | 25% (Low-Medium) | Medium (3/5) | Budget overrun (unplanned work consumes contingency), schedule delays (critical path extended), quality compromises (rush to meet deadline) | **MITIGATE:** Peer review WBS with full team (Week 4). Cross-check WBS against Charter deliverables list (ensure 1:1 mapping). Reference similar project WBS templates. Add 15% schedule buffer per work package. Use retrospectives to surface missing work early. |
| **SR-04** | **Scope Reduction Pressure** | Instructor or team proposes cutting planned features due to timeline pressure (e.g., "Let's skip provider app and only build customer app") | 35% (Low-Medium) | High (4/5) | Fails to meet Charter success criteria (cannot onboard 20 clinics without provider app), incomplete MVP prevents demand validation, poor SE358 grade | **AVOID:** Defend scope baseline using Charter SMART objectives (provider app required for clinic onboarding = M (Measurable) criterion). Protect critical path by cutting "nice-to-have" features first (e.g., promotional banner on home dashboard). Escalate to Instructor if pressure comes from team burnout (request timeline extension instead of scope cut). |
| **SR-05** | **Uncontrolled Phase 2 Planning** | Team spends excessive time planning Phase 2 features (payment integration, multi-city, new services) that are OUT of SE358 scope | 20% (Low) | Medium (3/5) | Steals time from Phase 1 execution, distracts from 14-week deliverables, instructor perceives team lost focus on academic requirements | **ACCEPT (with monitoring):** Some Phase 2 planning is expected (Charter Section 3 strategic roadmap). Set time budget: max 10% of total project hours for Phase 2 research. PM monitors in weekly 1-on-1s. If >10% exceeded, redirect team to Phase 1 critical path. |

**Risk Monitoring:**
- **Weekly Scope Review:** PM checks WBS completion % in Gantt Chart, flags any work packages >20% over estimated duration (possible scope creep or underestimation)
- **Bi-weekly Retrospectives:** Team surfaces scope concerns ("Are we building too much?" or "Did we forget something?")
- **Change Log Tracking:** Monitor SCR submission rate (if >2 SCRs per week = sign of poor initial scope definition)

---

## 6. CHANGE CONTROL PROCESS

**[Detailed in Section 4.3 above]**

**Key Principle:** Changes are inevitable, but UNCONTROLLED changes kill projects. This WBS establishes scope baseline; all deviations require formal evaluation and Instructor approval.

**Integration with Other Artifacts:**
- **Gantt Chart:** SCR impacts schedule → PM updates critical path and communicates new M4/M5 dates
- **Budget:** SCR impacts cost → Cost Analyst updates budget baseline and recalculates contingency reserve
- **Risk Register:** SCR introduces new risks → PM adds risk entries (e.g., SCR-001 adding chat increases security risk)
- **Quality Plan:** SCR impacts quality targets → QA Lead updates UAT scenarios (e.g., new feature requires new test case)

---

## 7. CROSS-REFERENCES

This WBS integrates with other Phase A & B artifacts:

### Phase A Artifacts (Weeks 1-4):
- **Charter (Section 6):** WBS decomposition mirrors Charter scope definition; validates 100% Rule
- **Stakeholder Register (Section 6):** WBS 6.0 (Stakeholder Engagement) implements engagement strategies from register
- **Gantt Chart:** Converts WBS work packages into time-sequenced schedule with dependencies
- **Scope Risks (Section 5):** Expands into comprehensive Risk Register in Phase B

### Phase B Artifacts (Weeks 5-9):
- **Budget:** Bottom-up cost estimation applies effort hours to each WBS Level 3 work package
- **RACI Matrix:** Maps stakeholders to WBS work packages (who's Responsible/Accountable/Consulted/Informed per task)
- **Quality Plan:** Defines quality standards for WBS deliverables (e.g., 3.7 Booking Workflow requires ≥90% UAT success)
- **Resource Plan:** Assigns team members to WBS work packages based on skills and workload capacity
- **Communications Plan:** Implements engagement tactics from WBS 6.4 (Instructor Reviews) and 6.5 (Team Collaboration)
- **Risk Register:** Expands WBS Section 5 scope risks with technical, schedule, budget, resource risks

### Phase C Artifacts (Weeks 10-12):
- **Sprint Backlog:** Selects features from WBS 3.0/4.0/5.0 for Agile simulation mini-sprint
- **Agile vs Waterfall Analysis:** Compares WBS decomposition (Waterfall) vs Sprint Backlog (Agile) approaches

---

## 8. APPROVAL & SIGN-OFF

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Project Manager** | Đặng Ngọc Trường Giang | _________________ | _______ |
| **QA/Communications Lead** | Lê Hùng Chính | _________________ | _______ |
| **Cost/Resource Analyst** | Nguyễn Quốc Hải | _________________ | _______ |
| **Course Instructor (Sponsor)** | [Instructor Name] | _________________ | _______ |


**Baseline Status:**  
☐ DRAFT (In Progress)  
☐ UNDER REVIEW (Submitted for Instructor Approval)  
☐ APPROVED (Scope Baseline Established)  
☐ CHANGED (Scope Change Request SCR-XXX Applied)

**Change Control:**  
All changes to this WBS after baseline approval require Scope Change Request (SCR) per Section 4.3.

---

**END OF WORK BREAKDOWN STRUCTURE**

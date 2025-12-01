# QUALITY MANAGEMENT PLAN - PHASE B
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Prepared By:** Lê Hùng Chính (BA/QA Lead)  
**Reviewed By:** Đặng Ngọc Trường Giang (PM), Nguyễn Quốc Hải (Cost Analyst)  
**Course:** SE358 - Software Project Management

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
This Quality Management Plan demonstrates quality planning competency per PMBOK standards. It defines measurement criteria (response speed, error rate, user satisfaction), establishes testing strategy across 4 layers (Unit/Integration/System/UAT), and creates quality gates aligned with Gantt Chart milestones.

**Quality Philosophy:**  
Quality is not "tested in" at the end - it's **built in** from requirements through deployment. Each Gantt milestone (M2/M3/M4/M5) has quality gate with pass/fail criteria. UAT ≥90% success rate validates we built the RIGHT product, not just built the product RIGHT.

**Academic vs Professional Context:**  
This plan simulates a **real 7-person startup quality process** with ₫29.2M quality budget (6.5% of total). Actual SE358 execution by 3 students adapts these standards (e.g., 15 UAT participants simulated via focused testing scenarios).

**Why This Matters:**  
Demonstrates understanding of: (1) Proactive quality gates prevent defects (cheaper than fixing bugs post-launch), (2) Multi-layer testing pyramid (80% unit tests, 20% E2E tests for efficiency), (3) User-centric metrics (SUS ≥68, NPS ≥30) beyond technical metrics (error rate <1%).

---

## TABLE OF CONTENTS

1. [Quality Standards & Metrics](#1-quality-standards--metrics)
2. [Testing Strategy & Checklist](#2-testing-strategy--checklist)
3. [Quality Gates & Review Activities](#3-quality-gates--review-activities)
4. [Quality Assurance Roles & Responsibilities](#4-quality-assurance-roles--responsibilities)
5. [Quality Budget & Resource Allocation](#5-quality-budget--resource-allocation)
6. [Continuous Improvement Process](#6-continuous-improvement-process)
7. [Approval & Sign-off](#7-approval--sign-off)

---

## 1. QUALITY STANDARDS & METRICS

### 1.1 Quality Standards Overview

Per SE358 Course Objective Week 6: "Define measurement criteria (response speed, error rate, user satisfaction level)."

**3-Category Quality Framework:**

| Category | Focus | Measurement Tools | Target Audience |
|----------|-------|------------------|----------------|
| **Technical Quality** | System performance, reliability | Lighthouse, CloudWatch, Jest coverage | Development team |
| **User Experience Quality** | Usability, satisfaction | SUS survey, UAT observation, NPS | End users (pet owners, clinics) |
| **Business Quality** | Adoption, engagement | Analytics, clinic signup rate, rebooking rate | Stakeholders, investors |

---

### 1.2 Technical Quality Standards

#### Response Time Thresholds (by Page Priority)

| Page/Action | Target | Critical? | Measurement Tool | Rationale |
|------------|--------|-----------|------------------|-----------|
| **Booking Confirmation** | <2s | ✅ YES | Lighthouse, AWS CloudWatch | Google research: >3s = 32% bounce rate |
| **Search Available Slots** | <3s | ✅ YES | API response time logs | User decision moment - must feel instant |
| **Clinic List Browse** | <4s | ❌ NO | PageSpeed Insights | Discovery phase - tolerance higher |
| **Profile Update** | <5s | ❌ NO | Frontend performance API | One-time setup - not critical path |
| **Image Uploads** | <8s | ❌ NO | S3 upload metrics | Pet photo = large file, acceptable wait |

**Critical Path Focus:** Booking confirmation <2s is NON-NEGOTIABLE - this is the moment of highest user anxiety.

---

#### Error Rate Standards (by Error Severity)

| Error Type | Target | Severity | Recovery Strategy |
|------------|--------|----------|-------------------|
| **Booking Confirmation Failure** | <0.1% | CRITICAL | Auto-retry 3x + SMS backup confirmation |
| **Payment Gateway Timeout** | N/A | N/A | Out of Phase 1 scope (cash-on-service) |
| **Search Returns 0 Results** | <5% | MEDIUM | Suggest nearby dates/times |
| **Image Upload Failure** | <2% | LOW | Allow booking without photo, prompt later |

**Overall Target:** <1% error rate across all API endpoints (measured via AWS CloudWatch alarms).

---

#### Lighthouse Performance Standards

| Metric | Target | Measurement Frequency | Tool |
|--------|--------|---------------------|------|
| **Performance** | ≥90 | Weekly (Dev), Daily (Staging) | Lighthouse CI |
| **Accessibility** | ≥95 | Per pull request | axe DevTools |
| **Best Practices** | ≥90 | Per deployment | Lighthouse CLI |
| **SEO** | ≥85 | Once (M4 Feature Complete) | Google Search Console |

**Accessibility Priority:** WCAG 2.1 AA compliance (color contrast ≥4.5:1, screen reader support, keyboard navigation) for inclusive design.

---

### 1.3 User Experience Quality Standards

#### System Usability Scale (SUS) - Standard 0-100

**Target:** ≥68/100 (Industry average per Sauro & Lewis 2016)  
**Stretch Goal:** ≥80/100 (Top 10% of products)  
**Measurement:** 10-question standardized survey (5-point Likert scale)

**SUS 10-Question Survey:**

1. I think I would like to use HomePet Pro frequently
2. I found HomePet Pro unnecessarily complex *(reversed)*
3. I thought HomePet Pro was easy to use
4. I think I would need technical support to use this *(reversed)*
5. I found the various functions well integrated
6. I thought there was too much inconsistency *(reversed)*
7. I would imagine most people would learn this quickly
8. I found HomePet Pro very cumbersome to use *(reversed)*
9. I felt very confident using HomePet Pro
10. I needed to learn a lot before I could get going *(reversed)*

**Scoring Formula:** [(Sum of odd items - 5) + (25 - sum of even items)] × 2.5 = SUS Score 0-100

**Measurement Schedule:**
- **M3 Design Approval (Week 8):** Figma prototype with 5 users → Target ≥65/100
- **M4 Feature Complete (Week 12):** Functional MVP with 15 UAT users → Target ≥68/100
- **Post-Launch (Week 16):** First 50 real bookings feedback → Target ≥75/100

---

#### Net Promoter Score (NPS)

**Target:** ≥30 (Acceptable), ≥50 (Excellent)  
**Measurement:** Single question - "How likely are you to recommend HomePet Pro to other pet owners?" (0-10 scale)

**NPS Calculation:**
- **Promoters (9-10):** Enthusiastic advocates
- **Passives (7-8):** Satisfied but unenthusiastic
- **Detractors (0-6):** Unhappy customers

**Formula:** NPS = % Promoters - % Detractors

**Example:** 15 UAT participants → 6 score 9-10 (40% promoters), 1 scores 0-6 (7% detractors) → NPS = 40 - 7 = **33** ✅

---

#### Task Completion & Time-on-Task Standards

| Metric | Target | Measurement Method | Sample Size |
|--------|--------|-------------------|-------------|
| **UAT Task Success Rate** | ≥90% | 5 critical tasks × 15 users = 75 attempts | 75 task attempts |
| **Time-on-Task (Booking)** | ≤3min | Screen recording + observation | 15 users |
| **Error Recovery Rate** | ≥80% | Can user recover from mistake without help? | Track per task |
| **First-Time Success Rate** | ≥70% | Complete task without errors | Per task analysis |

**5 Critical UAT Tasks:**
1. Register as new pet owner + add pet profile (Target: <5min)
2. Search for "dog grooming near District 1" and view 3 clinics (Target: <2min)
3. **Select clinic, choose available slot, complete booking (Target: <3min)** ← **CRITICAL PATH**
4. Receive confirmation SMS, check "My Bookings" tab (Target: <1min)
5. Cancel booking and rebook different time (Target: <2min)

**UAT Success Definition:** All 5 tasks completed by ≥90% of participants (≥14 of 15 users)

---

### 1.4 Business Quality Standards

#### Preventive Quality Gates (Week 6-14)

| Gate | Week | Measurement | Pass/Fail Threshold | Purpose |
|------|------|-------------|-------------------|---------|
| **Clinic Value Prop Validation** | Week 6 | Show pitch to 5 clinic managers | ≥3 of 5 say "Would sign up" | Prevent building wrong value proposition |
| **Dashboard Complexity Test** | Week 8 | 5 clinic managers test prototype | Average ≤3 clicks to confirm booking | Prevent unusable admin interface |
| **Booking Flow Friction Test** | Week 10 | 5 pet owners test dev environment | <20% abandon before payment screen | Prevent high drop-off rates |
| **First Booking Success** | Week 14 | Alpha launch with 3 pilot clinics | ≥16 of 20 bookings completed (80%) | Validate production readiness |

---

#### Lagging Business Indicators (Week 15-16 Post-Launch)

| Metric | Target | Measurement Tool | Business Impact |
|--------|--------|------------------|----------------|
| **Clinic Signup Rate** | ≥60% of contacted (24 of 40 clinics) | CRM tracking | Supply side viability |
| **Rebooking Rate** | ≥40% of first-time users book again within 30 days | Google Analytics cohort analysis | User retention |
| **Active Clinic Usage** | ≥75% of onboarded clinics log in weekly (15 of 20) | Database query (last_login timestamp) | Platform engagement |
| **Average Bookings per Clinic** | ≥10 bookings/month per clinic | Analytics dashboard | Revenue potential |

---

## 2. TESTING STRATEGY & CHECKLIST

### 2.1 Testing Pyramid Approach

**Philosophy:** Automate 80% of tests at Unit/Integration layers (fast, cheap), reserve 20% for E2E/UAT (slow, expensive, high-fidelity).

```
        /\
       /  \     UAT (15 users, 2h each) - 10% effort
      /    \    
     /  E2E  \  System Tests (5 scenarios) - 10% effort
    /        \
   /Integration\ API Contracts - 15% effort
  /            \
 /  Unit Tests  \ 70 test cases - 65% effort
/________________\
```

**Budget Allocation:**
- Unit Tests: 150h Backend Dev (₫15M) - 51.4% of quality budget
- Integration Tests: (Included in unit test hours)
- System/E2E Tests: 120h QA Tester (₫10.2M) - 34.9% of quality budget
- UAT: 15 participants × 2h (₫3M) - 10.3% of quality budget
- **TOTAL:** 305h, ₫29.2M (6.5% of ₫449.7M project budget)

---

### 2.2 LAYER 1: Unit Tests (150h Backend Dev, Week 9-11)

**Target:** 80% code coverage | **Framework:** Jest + Supertest | **Automation:** 100% in CI/CD

#### Backend API Unit Tests

| Component | Test Cases | Critical Edge Cases |
|-----------|-----------|-------------------|
| **Booking Creation API** | 15 tests | • Duplicate booking same slot<br>• Booking 6 months in future (out of range)<br>• Clinic at max capacity<br>• Invalid pet ID reference |
| **Availability Search** | 12 tests | • Search with 0 results<br>• Clinic closed on holidays<br>• Search across timezone boundaries<br>• Past date search request |
| **Clinic Profile CRUD** | 10 tests | • Update with missing required fields<br>• Delete clinic with active bookings<br>• Duplicate clinic registration |
| **SMS Notification Service** | 8 tests | • Twilio API timeout<br>• Invalid phone number format<br>• SMS quota exceeded |
| **Authentication Middleware** | 10 tests | • Expired JWT token<br>• Malformed auth header<br>• User role permissions |

#### Database Layer Unit Tests

| Component | Test Cases | Edge Cases |
|-----------|-----------|------------|
| **Booking Model Validations** | 8 tests | • Start time after end time<br>• Overlapping bookings same clinic<br>• Booking without payment (Phase 1 OK) |
| **PostgreSQL Transactions** | 6 tests | • Rollback on booking conflict<br>• Concurrent booking same slot<br>• Database connection pool exhaustion |

**Total Unit Tests:** ~70 test cases | **CI/CD Integration:** All tests must pass before merge to main branch

---

### 2.3 LAYER 2: Integration Tests (Week 10-12)

**Target:** All API contracts validated | **Tools:** Supertest (API), pg-promise (DB), Sinon (mocks)

#### API Contract Tests (OpenAPI/Swagger Validation)

| API Endpoint | HTTP Method | Contract Tests | Expected Responses |
|--------------|-------------|----------------|-------------------|
| `/api/v1/bookings` | POST | • Schema validation (required fields)<br>• Response format (201 Created)<br>• Error handling (400 Bad Request) | 201, 400, 401, 409 |
| `/api/v1/bookings/:id` | GET | • Valid ID returns booking<br>• Invalid ID returns 404<br>• Unauthorized returns 401 | 200, 404, 401 |
| `/api/v1/clinics/search` | GET | • Query params validation<br>• Pagination headers<br>• Empty result handling | 200, 400 |
| `/api/v1/auth/login` | POST | • JWT token generation<br>• Invalid credentials<br>• Rate limiting (5 attempts) | 200, 401, 429 |

#### Database Integration Tests

| Test Scenario | Validation | Pass Criteria |
|---------------|-----------|---------------|
| **Connection Pool Management** | Max 20 connections, graceful degradation | No connection leaks, queue handles overflow |
| **Transaction Isolation** | Two users book same slot → one succeeds, one fails | PostgreSQL SERIALIZABLE isolation level enforced |
| **Index Performance** | Query execution <100ms for 10k bookings | EXPLAIN ANALYZE shows index usage |

#### Third-Party Integration Tests (Mocked in Dev, Real in Staging)

| Service | Test Scenarios | Fallback Strategy |
|---------|---------------|-------------------|
| **Twilio SMS** | • Send confirmation SMS<br>• Handle Twilio timeout (5s)<br>• Invalid phone number error | Log to database, retry queue (3 attempts) |
| **AWS S3** | • Upload pet photo (max 5MB)<br>• Handle upload failure<br>• CDN cache validation | Allow booking without photo, prompt later |

---

### 2.4 LAYER 3: System/E2E Tests (120h QA Tester, Week 11-12)

**Target:** 5 critical user flows work end-to-end | **Tools:** Manual testing + screen recording

#### E2E Test 1: Happy Path Booking ✅ CRITICAL

**User Story:** Pet owner books grooming service for first time

| Step | Action | Expected Result | Pass/Fail Criteria |
|------|--------|----------------|-------------------|
| 1 | Register account (email + password) | Receive verification email (dev: console log) | Account created in <10s |
| 2 | Add pet profile (name, breed, age, photo) | Pet appears in "My Pets" list | Photo uploads to S3 |
| 3 | Search "dog grooming District 1" | List of 5+ clinics with ratings | Results load <3s |
| 4 | Select clinic → view available slots | Calendar shows next 7 days | ≥10 slots available |
| 5 | Choose slot → fill booking form | Form pre-fills pet details | Validation errors clear |
| 6 | Confirm booking | SMS confirmation received | Booking ID generated |
| 7 | Check "My Bookings" tab | Booking shows with "Confirmed" status | Status updates real-time |

**Test Data:** 3 test clinics in database, 20 pre-seeded time slots per clinic  
**Execution Frequency:** Run daily in staging environment Week 11-12  
**Time per Test Run:** ~15 minutes

---

#### E2E Test 2: Booking Cancellation & Rebooking ⚠️ HIGH

**Scenario:** User cancels appointment, then books different time

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Navigate to "My Bookings" | List of active bookings displayed |
| 2 | Click "Cancel" on confirmed booking | Cancellation confirmation modal appears |
| 3 | Confirm cancellation | SMS notification sent, status changes to "Cancelled" |
| 4 | Return to clinic page | Previously booked slot now available again |
| 5 | Select different time slot | New booking created successfully |

**Pass Criteria:** Original slot released back to availability pool immediately (no delay)

---

#### E2E Test 3: Clinic Dashboard - Booking Management ✅ CRITICAL

**Scenario:** Clinic manager views and confirms incoming bookings

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Clinic login (separate auth flow) | Dashboard loads with pending bookings |
| 2 | View booking details | Pet owner info, pet details, service type visible |
| 3 | Click "Confirm Booking" | Status changes to "Confirmed", SMS sent to owner |
| 4 | Filter bookings by date | Only today's bookings shown |
| 5 | Mark booking "Completed" | Booking moves to history, slot freed for future |

**Pass Criteria:** ≤3 clicks to confirm booking (Dashboard Complexity Standard met)

---

#### E2E Test 4: Error Recovery - Network Failure During Booking ℹ️ MEDIUM

**Scenario:** Simulate network interruption mid-booking

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Fill booking form completely | All fields valid |
| 2 | Click "Confirm" → simulate 5s timeout | Loading spinner appears, timeout error after 5s |
| 3 | Click "Retry" button | Booking submitted successfully on retry |
| 4 | Check database | No duplicate booking entries created |

**Pass Criteria:** User can recover from error without losing form data (error resilience)

---

#### E2E Test 5: Multi-Pet Owner Workflow ℹ️ LOW

**Scenario:** User with 3 pets books services for 2 different pets same day

| Step | Action | Expected Result |
|------|--------|----------------|
| 1 | Add 3 pets to profile | All 3 pets listed in "My Pets" |
| 2 | Book grooming for Pet A at 9am | Booking confirmed |
| 3 | Book vet checkup for Pet B at 2pm different clinic | Second booking confirmed |
| 4 | View "My Bookings" | Both bookings shown with correct pet photos |

**Pass Criteria:** System handles multiple bookings per user, no confusion between pets

---

### 2.5 LAYER 4: User Acceptance Testing (UAT) - Week 12

**Target:** 90% task success rate | **Participants:** 15 pet owners | **Budget:** ₫3M incentives (₫200k/person)

#### UAT Session Structure (2 hours per participant)

**Phase 1: Pre-Test Interview (15 min)**
- Current pet care booking method (phone call? walk-in?)
- Tech comfort level (smartphone usage frequency)
- Pain points with existing booking process

**Phase 2: Task Execution with Think-Aloud Protocol (60 min)**

| Task ID | Task Description | Success Criteria | Time Limit |
|---------|-----------------|------------------|------------|
| UAT-1 | Register + add pet profile | Account created, pet saved | 5 min |
| UAT-2 | Search clinics in your district | Found ≥3 clinics | 2 min |
| UAT-3 | **Book appointment for your pet** | **Confirmation SMS received** | **3 min** |
| UAT-4 | Check booking status in app | Booking visible in "My Bookings" | 1 min |
| UAT-5 | Cancel and rebook different time | New booking confirmed | 2 min |

**Observation Checklist (QA Tester records):**
- [ ] User hesitated or looked confused (note timestamp)
- [ ] User clicked wrong button then self-corrected
- [ ] User asked for help (note which step)
- [ ] User expressed frustration (verbal or body language)
- [ ] User expressed delight (positive feedback)

**Phase 3: Post-Test Survey (30 min)**
- SUS 10-question survey (calculate 0-100 score)
- NPS single question (0-10 likelihood to recommend)
- Open feedback: "What was most frustrating? What did you like?"

**Phase 4: Debrief (15 min)**
- Payment of ₫200k incentive
- Thank participant, explain how feedback will improve product

**UAT Schedule (Week 12 - 5 working days):**

| Day | Activity | Participants | Observer |
|-----|----------|--------------|----------|
| Mon | UAT Session 1 | 3 pet owners | QA Tester |
| Tue | UAT Session 2 | 3 pet owners | BA/QA Lead |
| Wed | UAT Session 3 | 3 pet owners | QA Tester |
| Wed PM | Bug triage meeting | Dev team + PM | Prioritize Critical/High bugs |
| Thu AM | Bug fixing sprint | 3 Developers | Fix Critical bugs only |
| Thu PM | UAT Session 4 | 3 pet owners | Retest critical fixes |
| Fri AM | UAT Session 5 | 3 pet owners | Final validation |
| Fri PM | M4 Gate Review | PM + BA/QA + Architect | Go/No-Go decision |

---

## 3. QUALITY GATES & REVIEW ACTIVITIES

### 3.1 Quality Gate Framework

**Philosophy:** Quality gates are **decision points** where we STOP and validate before proceeding. Each gate has:
1. **Entry Criteria** - What must be ready
2. **Review Activity** - Who checks what
3. **Exit Criteria** - Pass/fail threshold
4. **Contingency** - What if we fail?

**Alignment with Gantt Chart:** All 4 gates align with project milestones M2/M3/M4/M5.

---

### 3.2 GATE 1: M2 Scope Freeze (Week 4) ✅ PASSED

**Status:** ✅ PASSED (Phase A complete)  
**Gantt Reference:** Milestone M2 - October 3, 2025

**Entry Criteria:**
- ✅ Project Charter approved (Section 10 budget ₫477M baseline)
- ✅ WBS complete (23 work packages, 3,020 hours)
- ✅ Gantt Chart validated (5 milestones, critical path identified)
- ✅ Stakeholder Register updated (15 stakeholders mapped)

**Review Activity (Completed):**
- Charter SMART objectives validated by PM (Giang)
- WBS decomposition reviewed by BA/QA (Chính) + Cost Analyst (Hải)
- Gantt critical path verified (M2→M3→M4 is critical sequence)

**Exit Criteria:**
- ✅ All Phase A deliverables submitted to instructor
- ✅ Instructor approved project scope
- ✅ Retrospective A documented (270 words)

**Gate Result:** PASSED ✅  
**Enforcement:** No scope changes allowed after M2 without formal Change Request (CR)

---

### 3.3 GATE 2: M3 Design Approval (Week 8) 🔄 UPCOMING

**Status:** 🔄 UPCOMING  
**Gantt Reference:** Milestone M3 - October 24, 2025  
**Purpose:** Validate designs BEFORE development starts (prevent rework)

**Entry Criteria (Must Be Ready Week 8):**

1. **UX Prototype Complete (Figma high-fidelity)**
   - Customer PWA: 12 screens (Home, Search, Booking, Profile)
   - Provider PWA: 8 screens (Dashboard, Bookings, Schedule)
   - Admin Dashboard: 6 screens (Analytics, Clinic Management)

2. **Technical Architecture Document**
   - System architecture diagram (Frontend/Backend/Database layers)
   - API contract specifications (OpenAPI/Swagger)
   - Database schema (ERD with 8 core tables)

3. **Budget Approved**
   - ✅ ₫449.7M baseline from Week 5 Budget Phase B

**Review Activity (Week 8):**

| Reviewer | Reviews | Time | Deliverable |
|----------|---------|------|-------------|
| **UX Designer (simulated)** | Figma prototype usability | 8h | SUS pre-test with 5 users |
| **BA/QA Lead (Chính)** | Requirements traceability | 12h | Requirements coverage matrix |
| **System Architect (simulated)** | Technical architecture | 10h | Architecture review checklist |
| **PM (Giang)** | Timeline feasibility | 6h | Go/No-Go decision |

**SUS Pre-Test Protocol (5 Users, ₫1M budget):**
- Recruit 5 pet owners (₫200k incentive each)
- 1-hour Figma prototype walkthrough (no code, just designs)
- Complete SUS 10-question survey
- **Target:** SUS ≥65/100 (prototype, slightly below final 68)

**Exit Criteria (Pass/Fail Thresholds):**

| Criterion | Target | Measurement | Fail Action |
|-----------|--------|-------------|-------------|
| **SUS Score (Prototype)** | ≥65/100 | 5-user average | FAIL if <60 → Redesign 1 week |
| **Dashboard Complexity** | ≤3 clicks to confirm booking | 5 clinic managers test | FAIL if >5 clicks → Simplify UI |
| **Requirements Coverage** | 100% WBS packages have designs | Traceability matrix | FAIL if <95% → Gap analysis |
| **Architecture Feasibility** | All components proven tech | Architect checklist | FAIL if unproven → Redesign |
| **PM Go/No-Go** | Budget + Timeline on track | Gantt updated | FAIL if >10% variance → Replan |

**Contingency Plan (If Gate Fails):**
- **SUS <60:** 1 week UX redesign (5 days) → Delay M4 by 1 week → Use ₫12M contingency for rework
- **Dashboard >5 clicks:** 3-day UI simplification sprint
- **Requirements gaps:** 2-day emergency BA workshop
- **Budget overrun:** Activate ₫59M contingency reserve

**Gate Approval:** PM (Giang) makes final Go/No-Go decision after all reviews complete

---

### 3.4 GATE 3: M4 Feature Complete (Week 12) 🔄 UPCOMING - CRITICAL GATE

**Status:** 🔄 UPCOMING  
**Gantt Reference:** Milestone M4 - November 28, 2025  
**Purpose:** Validate MVP ready for Alpha Launch (THIS IS THE BIG ONE!)

**Entry Criteria (Must Be Ready Week 12):**

1. **All Development Complete**
   - Customer PWA deployed to staging environment
   - Provider PWA deployed to staging environment
   - Admin Dashboard live on staging
   - Backend API fully functional (all 15 endpoints)

2. **Automated Tests Passing**
   - Unit tests: ≥80% code coverage (Jest reports green)
   - Integration tests: All API contracts validated
   - CI/CD pipeline green (no failing builds)

3. **UAT Preparation Complete**
   - 15 pet owner participants recruited (₫3M incentive budget approved)
   - UAT session schedule confirmed (Mon-Fri Week 12)
   - Test environment populated with realistic data

**Review Activity (5-Day UAT Marathon - Week 12):**

**Monday-Wednesday:** 3 UAT sessions (9 participants)  
**Wednesday PM:** Bug triage meeting (Dev team prioritizes Critical/High bugs)  
**Thursday AM:** Emergency bug fix sprint (Critical bugs only)  
**Thursday PM:** UAT Session 4 (3 participants - retest fixes)  
**Friday AM:** UAT Session 5 (3 participants - final validation)  
**Friday PM:** M4 Gate Review (PM + BA/QA + Architect decide Go/No-Go)

**UAT Metrics Tracked:**

| Metric | Calculation | Target | Data Source |
|--------|-------------|--------|-------------|
| **Task Success Rate** | (Completed / Total attempts) × 100 | ≥90% (68/75 tasks) | Observation sheets |
| **SUS Score** | Standard SUS formula | ≥68/100 | Post-test surveys (15 users) |
| **NPS** | % Promoters - % Detractors | ≥30 | Single question (15 users) |
| **Critical Bugs Found** | Count severity=CRITICAL | ≤5 bugs | Jira bug tracking |
| **Time-on-Task (Booking)** | Mean time for UAT-3 | ≤3 min | Screen recordings |

**Exit Criteria (STRICT Pass/Fail):**

| Criterion | Target | Fail Threshold | Consequence |
|-----------|--------|---------------|-------------|
| **UAT Success Rate** | ≥90% (68/75) | <85% (64/75) | 🚫 BLOCK M5 launch, 1 week fix |
| **SUS Score** | ≥68/100 | <60/100 | 🚫 BLOCK M5, major UX rework |
| **NPS** | ≥30 | <10 | ⚠️ WARNING (ship with caution) |
| **Critical Bugs** | 0 CRITICAL | ≥1 CRITICAL | 🚫 BLOCK M5 until fixed |
| **Booking Time** | ≤3 min avg | >5 min avg | 🚫 BLOCK M5, simplify flow |

**Bug Severity Classification:**

| Severity | Definition | Example | Must Fix Before M5? |
|----------|------------|---------|-------------------|
| **CRITICAL** | Blocks core booking flow | Cannot confirm booking | ✅ YES - Gate blocker |
| **HIGH** | Major feature broken | Search returns 0 results always | ✅ YES - Gate blocker |
| **MEDIUM** | Feature works but has issues | Profile photo doesn't upload | ❌ NO - Post-launch fix |
| **LOW** | Cosmetic, minor UX | Button text truncated | ❌ NO - Backlog |

**Root Cause Analysis Protocol (If Gate Fails):**
1. Categorize all CRITICAL/HIGH bugs by root cause (design flaw? API bug? integration issue?)
2. Identify pattern: Are 80% of bugs in one component? → Focus fix there
3. Estimate fix time: 1-2 days (deploy same week) vs 5-7 days (delay launch)
4. PM decision: Ship with known bugs (document release notes) OR delay M5?

**Contingency Plan:**
- **UAT <85%:** Emergency UX fixes (3-5 days) → Delay M5 Alpha 1 week → Use ₫20M contingency
- **CRITICAL bugs:** Hotfix sprint (2-3 days) → Delay M5 by 3 days → Use ₫10M contingency
- **SUS <60:** Major redesign → Escalate to instructor (scope change discussion)

**Gate Approval Requirements:**
- ✅ QA Tester sign-off: "No CRITICAL bugs remain"
- ✅ BA/QA Lead sign-off: "≥90% UAT success, SUS ≥68"
- ✅ PM sign-off: "Business metrics acceptable, launch approved"

---

### 3.5 GATE 4: M5 Alpha Launch (Week 14) 🔄 UPCOMING

**Status:** 🔄 UPCOMING  
**Gantt Reference:** Milestone M5 - December 15, 2025  
**Purpose:** Production deployment readiness (operational gate, not quality gate)

**Entry Criteria:**
- ✅ M4 Feature Complete gate PASSED (all UAT criteria met)
- ✅ Production environment ready (AWS EC2/RDS/S3 live)
- ✅ 3 pilot clinics signed up (early adopters from 20-clinic target)
- ✅ Deployment checklist complete (DB migrations, DNS, SSL, monitoring)

**Launch Activity (Week 14 Deployment Day):**

| Task | Owner | Duration | Risk Mitigation |
|------|-------|----------|----------------|
| Database migration to production | Backend Dev | 2h | Backup database before migration |
| Deploy backend API | Backend Dev | 1h | Blue-green deployment (rollback ready) |
| Deploy frontend PWAs | Frontend Dev | 1h | Version rollback script prepared |
| DNS cutover to production | PM + Backend | 30min | Keep staging environment live |
| Smoke test (5 critical paths) | QA Tester | 2h | Automated smoke test suite |
| Pilot clinic onboarding | BA/QA Lead | 4h | 3 clinics trained on dashboard |

**Post-Launch Monitoring (Week 14-15):**

| Metric | Monitoring Tool | Alert Threshold | Response Plan |
|--------|----------------|----------------|---------------|
| **Error Rate** | AWS CloudWatch | >1% of requests | Rollback to previous version |
| **API Response Time** | CloudWatch | >5s (95th percentile) | Scale up EC2 instance |
| **Database CPU** | RDS Monitoring | >80% CPU | Add read replica |
| **Booking Completion** | Google Analytics | <70% completion | Emergency UX hotfix |

**Exit Criteria (Launch Success):**
- ✅ 20 successful bookings within first 3 days (pilot clinics)
- ✅ <1% error rate (production monitoring)
- ✅ No rollbacks needed (deployment stable)
- ✅ Pilot clinic feedback positive (informal survey)

**Note:** This is a DEPLOYMENT gate (operational readiness), not a quality gate. Quality was validated at M4 UAT. M5 verifies we can RUN the system in production without breaking.

---

### 3.6 Quality Gate Cost Analysis

**Cost of Quality Gates (Preventing Defects):**

| Gate | Prevention Activity Cost | Potential Rework Cost Avoided |
|------|------------------------|------------------------------|
| M2 Scope Freeze | ₫0 (already in WBS planning) | ₫50M+ (avoid re-doing Charter/WBS mid-project) |
| M3 Design Approval | ₫1M (5-user SUS pre-test) | ₫12M (avoid building wrong UI, 60h rework) |
| M4 Feature Complete | ₫3M (15-user UAT) | ₫25M+ (avoid post-launch critical bugs, reputation damage) |
| M5 Alpha Launch | ₫2M (smoke testing, monitoring setup) | ₫5M (avoid production outage, rollback costs) |
| **TOTAL PREVENTION** | **₫6M (1.3% of budget)** | **₫92M+ potential rework avoided** |

**ROI of Quality Gates:** Every ₫1 spent on prevention saves ₫15 in rework (15:1 return per PMBOK studies)

---

## 4. QUALITY ASSURANCE ROLES & RESPONSIBILITIES

### 4.1 Quality Team Structure

| Role | Name (Simulated) | Quality Responsibilities | Time Allocation |
|------|-----------------|-------------------------|-----------------|
| **Project Manager** | Đặng Ngọc Trường Giang | Quality gate Go/No-Go decisions, escalation authority | 80h (20% of 400h) |
| **BA/QA Lead** | Lê Hùng Chính | Requirements validation, UAT facilitation, SUS testing | 180h (43% of 420h) |
| **QA Tester** | (Simulated role) | Manual E2E testing, UAT observation, bug reporting | 240h (100% of 240h) |
| **Backend Developer** | (Simulated role) | Unit test development, integration test automation | 150h (42% of 360h) |
| **Cost Analyst** | Nguyễn Quốc Hải | Quality budget tracking, ROI analysis | 40h (13% of 320h) |

**Total Quality Effort:** 690 hours (23% of 3,020 total project hours)

---

### 4.2 RACI Matrix for Quality Activities

| Activity | PM (Giang) | BA/QA (Chính) | QA Tester | Backend Dev | Cost Analyst (Hải) |
|----------|-----------|--------------|-----------|-------------|-------------------|
| **Define Quality Standards** | A | R | C | C | I |
| **Unit Test Development** | I | C | I | R | I |
| **Integration Testing** | I | C | C | R/A | I |
| **E2E Test Execution** | I | C | R | I | I |
| **UAT Planning** | A | R | C | I | C |
| **UAT Facilitation** | C | R | R | I | I |
| **Bug Triage** | A | R | C | R | I |
| **Quality Gate Reviews** | A | R | C | C | C |
| **Quality Budget Tracking** | A | C | I | I | R |

**Legend:** R = Responsible (does the work), A = Accountable (final approval), C = Consulted (input needed), I = Informed (kept updated)

---

### 4.3 Quality Communication Plan

| Communication Type | Frequency | Audience | Owner | Format |
|-------------------|-----------|----------|-------|--------|
| **Unit Test Coverage Report** | Weekly (Week 9-11) | Dev team | Backend Dev | Automated email (Jest coverage report) |
| **Integration Test Results** | Per deployment | PM, BA/QA | Backend Dev | CI/CD dashboard (GitHub Actions) |
| **E2E Test Status** | Daily (Week 11-12) | PM, QA Team | QA Tester | Trello checklist update |
| **UAT Session Debrief** | After each session | PM, BA/QA, Dev leads | BA/QA Lead | 30-min standup meeting |
| **Quality Gate Review** | At each milestone | All stakeholders | PM | 1-hour formal review meeting |
| **Bug Reports** | As discovered | Dev team | QA Tester | Jira ticket (Critical = Slack alert) |

---

## 5. QUALITY BUDGET & RESOURCE ALLOCATION

### 5.1 Quality Budget Breakdown

| Quality Activity | Hours | Hourly Rate (₫) | Cost (₫) | % of Quality Budget |
|-----------------|-------|----------------|----------|-------------------|
| **Unit Tests (Backend Dev)** | 150h | ₫100,000 | ₫15,000,000 | 51.4% |
| **Manual E2E Tests (QA Tester)** | 120h | ₫85,000 | ₫10,200,000 | 34.9% |
| **UAT Participant Incentives** | 15 users × 2h | ₫200k/user | ₫3,000,000 | 10.3% |
| **SUS Pre-Test (Week 8)** | 5 users × 1h | ₫200k/user | ₫1,000,000 | 3.4% |
| **TOTAL QUALITY BUDGET** | **305h** | | **₫29,200,000** | **100%** |

**Quality as % of Total Budget:** ₫29.2M / ₫449.7M = **6.5%** (industry standard: 5-10% for software projects)

---

### 5.2 Quality Budget vs Total Project Budget

| Budget Category | Amount (₫) | % of Total |
|----------------|-----------|-----------|
| Labor (All roles) | ₫299,200,000 | 66.6% |
| Software & Infrastructure | ₫62,545,000 | 13.9% |
| **Quality Activities** | **₫29,200,000** | **6.5%** |
| Marketing & Onboarding | ₫29,000,000 | 6.5% |
| Contingency Reserve | ₫59,000,000 | 13.1% |
| **TOTAL PROJECT BUDGET** | **₫449,745,000** | **100%** |

**Note:** Quality budget is separate line item for transparency, but quality labor (QA Tester, Backend Dev testing hours) is also included in Labor category.

---

### 5.3 Quality ROI Analysis

**Prevention vs Detection Costs:**

| Approach | Cost | Timing | Effectiveness |
|----------|------|--------|--------------|
| **Prevention (Quality Gates)** | ₫6M | Week 6-14 | Avoid ₫92M+ rework (15:1 ROI) |
| **Detection (Testing)** | ₫23.2M | Week 9-12 | Find bugs before launch (5:1 ROI) |
| **Post-Launch Fixes** | ₫25M+ (avoided) | Week 15+ | Expensive + reputation damage |

**Total Quality Investment:** ₫29.2M  
**Estimated Rework Avoided:** ₫117M+  
**Net ROI:** ₫87.8M saved (300% return on quality investment)

---

## 6. CONTINUOUS IMPROVEMENT PROCESS

### 6.1 Retrospective Quality Reviews

**Per SE358 Course Requirement:** Retrospective B (200-300 words) at end of Phase B evaluates quality process effectiveness.

**Quality Retrospective Questions (Week 9 - Phase B End):**

1. **What quality practices worked well?**
   - Example: "SUS pre-testing at Week 8 caught dashboard complexity issue before development"

2. **What quality practices didn't work?**
   - Example: "Unit test coverage only reached 75% (missed 80% target) - insufficient time allocated"

3. **Quality lessons learned:**
   - Example: "UAT participants struggled with small mobile buttons - need minimum 44×44px touch targets"

4. **Improvement actions for Phase C (Agile Sprint):**
   - Example: "Implement daily test runs in CI/CD instead of weekly"

---

### 6.2 Quality Metrics Dashboard (Post-Launch - Week 15+)

**For Phase 2 Planning (Future):**

| Metric | Week 15 Baseline | Target Improvement (Phase 2) |
|--------|-----------------|------------------------------|
| Error Rate | <1% | <0.5% (50% reduction) |
| SUS Score | 68/100 | 75/100 (+7 points) |
| NPS | 30 | 40 (+10 points) |
| Rebooking Rate | 40% | 50% (+25% improvement) |
| Critical Bugs Post-Launch | 2-3 bugs | 0-1 bugs (90% reduction) |

**Continuous Improvement Cycle:**
1. **Measure:** Collect metrics Week 15-16 (post-launch data)
2. **Analyze:** Identify top 3 quality issues (e.g., "booking form too complex - 15% abandon rate")
3. **Improve:** Prioritize fixes for Phase 2 (e.g., "simplify booking form from 8 fields to 5")
4. **Validate:** A/B test improvements with 50 users
5. **Repeat:** Monthly quality review meetings

---

### 6.3 Lessons Learned Database

**Quality Issues Encountered & Solutions (To Be Updated Week 12-14):**

| Issue ID | Description | Root Cause | Solution | Outcome |
|----------|-------------|-----------|----------|---------|
| QL-001 | (TBD after UAT) | (TBD) | (TBD) | (TBD) |
| QL-002 | (TBD after UAT) | (TBD) | (TBD) | (TBD) |

**Purpose:** Document quality issues for future reference, training new team members, and Phase 2 planning.

---

## 7. APPROVAL & SIGN-OFF

**Quality Management Plan Prepared By:**  
🖊️ Lê Hùng Chính (BA/QA Lead)  

**Quality Management Plan Reviewed By:**  
🖊️ Đặng Ngọc Trường Giang (Project Manager)  

🖊️ Nguyễn Quốc Hải (Cost Analyst - Budget Validation)  

**Quality Management Plan Approved By:**  
🖊️ [SE358 Course Instructor - Project Sponsor]  
Date: _____________

---


**Change Control:**  
All changes to quality standards after approval require formal Quality Plan Change Request (QPCR) per PMBOK change management process.

---

**Related Phase B Documents:**
- `Budget_Phase_B.md` (Week 5) - Quality budget ₫29.2M allocation
- `Risk_Register.md` (Week 7) - Quality-related risks (UAT failure, CRITICAL bugs)
- `Resource_Plan.md` (Week 8) - RACI matrix for quality activities
- `Communication_Plan.md` (Week 9) - Quality reporting frequency

---

**END OF QUALITY MANAGEMENT PLAN - PHASE B WEEK 6**

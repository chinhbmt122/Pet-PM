# FINAL RESEARCH REPORT
## SE358 - Software Project Management

**Project:** HomePet Pro – Professional Home Pet Care Platform  
**Course:** SE358 - Software Project Management  
**Institution:** University of Information Technology, Vietnam  
**Academic Timeline:** 14 Weeks (Phases A-D)  
**Submission Date:** Week 14, December 2025

**Team Members:**
| Role | Name | Primary Responsibility |
|------|------|------------------------|
| Project Manager | Đặng Ngọc Trường Giang | Schedule Management, Scrum Master |
| BA/QA Lead | Lê Hùng Chính | Quality Planning, Product Owner |
| Cost Analyst | Nguyễn Quốc Hải | Budget Management, Dev Team |

---

## TABLE OF CONTENTS

1. [Executive Summary](#1-executive-summary)
2. [Project Introduction](#2-project-introduction)
3. [Project Management Documentation Summary](#3-project-management-documentation-summary)
4. [Agile vs Waterfall Comparative Analysis](#4-agile-vs-waterfall-comparative-analysis)
5. [Sprint Simulation Results](#5-sprint-simulation-results)
6. [Lessons Learned](#6-lessons-learned)
7. [Conclusion & Recommendations](#7-conclusion--recommendations)
8. [References](#8-references)

**Appendices** (Separate Documents):
- Appendix A: PM Documents (Charter, WBS, Gantt, Budget, Risk Register, Support Plans)
- Appendix B: Agile Artifacts (Sprint Backlog, Daily Scrums, Sprint Retrospective)
- Appendix C: AI Prompts (Representative prompts per phase with comments)
- Appendix D: Retrospectives A-D + Personal Reflections

---

## 1. EXECUTIVE SUMMARY

### 1.1 Project Overview

HomePet Pro is a mobile application platform connecting pet owners in Ho Chi Minh City with verified professional veterinarians and groomers for home services. This SE358 project simulates a complete project management lifecycle over 14 weeks, applying PMBOK knowledge areas through both Waterfall (Phases A-B) and Agile (Phase C) methodologies.

### 1.2 Key Achievements

| Phase | Deliverables | Key Outcome |
|-------|--------------|-------------|
| **Phase A** (Weeks 1-4) | Charter, WBS, Gantt Chart, Stakeholder Register | Foundation established: 5 SMART objectives, 23 WBS work packages, 13.5-week critical path |
| **Phase B** (Weeks 5-9) | Budget, Quality/Risk/Resource/Communication Plans | ₫449.7M budget (5.7% under Charter estimate), RSK-001 QA backup mitigation planned |
| **Phase C** (Weeks 10-12) | Sprint simulation, Agile vs Waterfall comparison | 34/37 story points delivered (92%), Hybrid methodology recommended |
| **Phase D** (Weeks 13-14) | Final Report, Presentation, Closure Report | Complete PM documentation set, lessons synthesized |

### 1.3 Critical Findings

1. **Hybrid Methodology Optimal:** Neither pure Waterfall nor pure Agile suits HomePet Pro. Waterfall provides stakeholder commitment dates (clinic onboarding, investor milestones); Agile provides feature development flexibility (blocker adaptation, sustainable pace).

2. **Documentation Discipline Critical:** Phase B over-engineering (650+ lines per document) wasted 40% time on polish vs core PM work. Phase C corrective action (200-300 words target) maintained quality with 47% documentation reduction.

3. **Early Risk Identification Pays Off:** RSK-001 (QA unavailability) proactively mitigated Week 7 prevented Week 11 crisis. Daily Scrum blocker visibility (24h) 5x faster than Waterfall weekly reports.

---

## 2. PROJECT INTRODUCTION

### 2.1 Business Context

**Problem Statement:**  
Vietnam's pet care market (₫2.2 trillion, 14.3% CAGR) faces a critical trust gap. 73% of HCMC pet owners hesitate to use in-home pet care services due to unverified freelancers on existing platforms (PetBacker, Facebook groups). Transportation barriers (2.7 hours average per vet visit) and fragmented booking experiences (4.2 calls per booking) compound the problem.

**Solution:**  
HomePet Pro connects pet owners with 100% verified professional veterinarians and groomers through a 3-app marketplace:
- **Customer App (PWA):** Search, book, track, rate providers
- **Provider App (PWA):** Job dashboard, schedule management, navigation
- **Admin Dashboard (Web):** License verification, dispute resolution

**Competitive Advantage:**  
Only platform guaranteeing certified professionals across all services—"Grab for Veterinarians" positioning with instant booking + real-time tracking + verification guarantee.

### 2.2 Project Scope

**Phase 1 MVP (14 Weeks) - In Scope:**
- Authentication (phone OTP via Firebase)
- Service search & booking workflow
- Real-time provider tracking (Google Maps)
- Provider verification (license review)
- Rating system (1-5 stars)

**Out of Scope (Phase 2+):**
- Payment integration (VNPay/Momo)
- Native apps (iOS/Android stores)
- Multi-city expansion (Hanoi, Da Nang)
- Professional services expansion (physiotherapy, behavioral, dental)

### 2.3 Team Structure

**Simulation Approach:**  
3 students simulate a 8-person professional startup team for realistic PM documentation. Actual SE358 execution by 3 members; documentation reflects professional team structure for learning purposes.

| Role | Person | Simulation Scope |
|------|--------|------------------|
| Project Manager | Giang | PM responsibilities + oversees schedule |
| BA/QA Lead | Chính | Requirements + Quality + Product Owner (Phase C) |
| Cost Analyst | Hải | Budget + Resources + Dev Team (Phase C) |
| Developers (3) | Simulated | Frontend, Backend, Full-Stack roles |
| UX Designer | Simulated | UI/UX Design work packages |
| QA Tester | Simulated | Testing work packages |

---

## 3. PROJECT MANAGEMENT DOCUMENTATION SUMMARY

### 3.1 Phase A: Foundation (Weeks 1-4)

| Document | Purpose | Key Output |
|----------|---------|------------|
| **Charter** | Project authorization | 5 SMART objectives, ₫477M authority, 3-phase roadmap |
| **WBS** | Scope decomposition | 3-level structure, 23 work packages, 3,020h effort |
| **Gantt Chart** | Schedule planning | 13.5-week timeline, M1-M5 gates, critical path |
| **Stakeholder Register** | Stakeholder mapping | 5 groups, power/interest matrix |

**Scope Risks Identified:** Scope creep (clinic feature requests), requirement changes (booking flow confusion), misunderstood requirements (job acceptance definition).

### 3.2 Phase B: Detailed Planning (Weeks 5-9)

| Document | Purpose | Key Output |
|----------|---------|------------|
| **Budget** | Cost estimation | ₫449.7M total (bottom-up), -5.7% vs Charter |
| **Quality Plan** | Quality standards | UAT ≥90%, Lighthouse ≥90, M2-M5 gates |
| **Risk Register** | Risk planning | 5 top risks, RSK-001 mitigation (cross-train QA) |
| **Resource Plan** | Team allocation | RACI matrix, 8 roles, 3,020h capacity |
| **Communication Plan** | Information flow | Stakeholder matrix, escalation protocol |

**Budget Breakdown:** Labor 66.6% (₫299M) | Software 13.9% (₫62.5M) | Marketing 6.5% (₫29M) | Contingency 13.1% (₫59M)

### 3.3 Phase C: Agile Simulation (Weeks 10-12)

| Artifact | Key Output |
|----------|------------|
| Sprint Backlog | 7 PBIs, 37 story points committed |
| Daily Scrums | Day 1: Maps API blocker → mock data; Day 3: WebSocket → descoped |
| Sprint Retrospective | 34/37 delivered (92%), 4 improvement actions |
| Agile vs Waterfall | 2,500 words comparing Schedule Management |

---

## 4. AGILE VS WATERFALL COMPARATIVE ANALYSIS

### 4.1 Management Area: Schedule Management

**Why Schedule Management?**  
HomePet Pro's 14-week timeline with 5 milestone gates and 20-clinic partnership commitments makes schedule management critical. Comparing Waterfall (Gantt Chart) vs Agile (Sprint Backlog) approaches reveals fundamental trade-offs.

### 4.2 Implementation Methods

**Waterfall Schedule Management (Phase A-B):**
- **Tools:** Gantt Chart (13.5 weeks), Critical Path Method, Baseline Freeze (Week 2)
- **Approach:** Upfront comprehensive planning—all 23 WBS packages estimated Week 3
- **Change Management:** Formal change control requiring Charter amendment + stakeholder approval
- **Progress Tracking:** Weekly status reports comparing actual vs baseline

**Agile Schedule Management (Phase C Sprint):**
- **Tools:** Sprint Backlog (1 week), Daily Scrum, Burndown Chart
- **Approach:** Iterative short-term planning—only current sprint visible
- **Change Management:** Lightweight adaptation—Product Owner descopes mid-sprint without formal approval
- **Progress Tracking:** Daily Scrum updates, real-time burndown

### 4.3 Comparison Table

| Dimension | Waterfall (Phase A-B) | Agile (Phase C) | HomePet Pro Example |
|-----------|----------------------|-----------------|---------------------|
| **Planning Horizon** | 13.5 weeks (entire project) | 1 week (single sprint) | Gantt shows Customer App Week 8-10 planned in Week 4; Sprint Backlog shows only Week 10 PBIs |
| **Schedule Flexibility** | Low (baseline frozen Week 2) | High (daily reprioritization) | M2 Design gate Week 6 delayed would cascade M3/M4/M5; PBI-05 descoped Day 3 without impact |
| **Delivery Predictability** | High for date, low for features | Low for date, high for features | M5 Launch Week 14 committed but 12 features deferred; Sprint 1 delivered 34/37 points (92%) |
| **Feedback Loops** | 3-4 weeks (design→testing) | Daily (Daily Scrum) | Manual Testing Week 11 feedback 3 weeks after design; Blocker surfaced within 24h |
| **Change Cost** | High (Charter amendment) | Low (Product Owner decision) | Adding feature requires WBS update, Gantt re-baseline; Adding PBI = 5-minute backlog update |
| **Stakeholder Commitment** | High (clinics plan 6 weeks ahead) | Low (Sprint 3 uncertain) | 20 clinics schedule onboarding around M5 Week 14; Cannot commit Week 11+ delivery dates |

### 4.4 Pros & Cons Analysis

**Waterfall Pros:**
1. Clear investor/clinic milestones (M5 Week 14 enables 6-week advance planning)
2. Comprehensive risk planning (₫59M contingency sized via critical path analysis)
3. Resource loading visibility (prevented Week 8-10 overload via Gantt planning)

**Waterfall Cons:**
1. Inflexible to feedback (UX testing Week 5 issues deferred to Phase 2)
2. Long feedback loops (3 weeks design→testing, too late for major changes)
3. Sunk cost pressure (280h committed to Customer App creates delivery pressure)

**Agile Pros:**
1. Rapid adaptation (WebSocket blocker descoped Day 3 vs 2-week Waterfall change control)
2. Early risk detection (blockers surfaced within 24h via Daily Scrum)
3. Sustainable pace (no crunch time, 40h/week maintained throughout sprint)

**Agile Cons:**
1. No long-term predictability (Sprint 1 delivered 92% but Week 11-14 uncertain)
2. Dependency chaos (PBI-04 required PBI-01 complete first—discovered mid-sprint)
3. Over-descoping risk (HTTP polling failed UAT quality standards)

### 4.5 Hybrid Recommendation

**Phase-Level Waterfall:**
- Milestone Gates M1-M5 for instructor/clinic checkpoints
- Budget Baseline ₫449.7M locked at project start
- Critical Path Analysis to identify dependencies and prevent overload

**Feature-Level Agile:**
- 1-Week Sprints during development phase (Weeks 8-10)
- Daily Scrums for blocker visibility (24h vs 3-7 day weekly reports)
- Product Backlog reprioritization within milestone constraints

**Benefit:** Commit launch date to stakeholders (M5 Week 14 Waterfall) while iterating features (Agile sprint flexibility). HomePet Pro clinics need 2-week advance notice for staff training—pure Agile cannot guarantee dates; pure Waterfall cannot adapt to Day 3 WebSocket discovery.

---

## 5. SPRINT SIMULATION RESULTS

### 5.1 Sprint Configuration

| Aspect | Value |
|--------|-------|
| Sprint Duration | 1 week (Week 10 simulation) |
| Team Size | 3 members simulating 8 roles |
| Story Points Committed | 37 |
| Sprint Goal | Core booking flow + provider job acceptance |

**Scrum Roles:**
- Product Owner: Chính (BA/QA) - Prioritize backlog, define acceptance criteria
- Scrum Master: Giang (PM) - Facilitate Daily Scrums, remove blockers
- Development Team: Hải (Cost) + simulated developers - Implement features

### 5.2 Sprint Backlog Summary

**Completed (34 pts):** Authentication (5), Search (8), Provider profiles (3), Booking (8), Job dashboard (5), Auto-decline timer (3)

**Incomplete (3 pts):** PBI-05 Real-time tracking - descoped due to WebSocket hosting limitation

### 5.3 Sprint Results & Blockers

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Story Points | 37 | 34 | ⚠️ 92% |
| PWA Lighthouse | ≥85 | 87 | ✅ Met |
| Unit Test Coverage | ≥80% | 80% | ✅ Met |

**Blockers:**
- **Day 1:** Google Maps API delay (2 days) → mock data workaround
- **Day 3:** WebSocket not supported → PBI-05 descoped to HTTP polling

### 5.4 Sprint Retrospective Summary

**What Went Well:**
- Daily Scrum discipline kept team aligned
- Cross-functional collaboration (Giang + Hải coordinated booking API seamlessly)
- Product Owner (Chính) empowered to descope without PM approval

**What Didn't Go Well:**
- Sprint overcommitment (37 points too ambitious for 1-week sprint)
- Infrastructure assumptions (WebSocket support not validated)
- API dependency risk (Google Maps request submitted too late)

**Improvement Actions:**
1. Technical spike (4h Day 1) to validate infrastructure before Sprint
2. Submit third-party API requests 2 weeks before Sprint start
3. Conservative velocity (30 points next sprint = 80% of 37)
4. Add "Deployed to staging + UAT tested" to Definition of Done

---

## 6. LESSONS LEARNED

*(Detailed analysis in Project Closure Report)*

| # | Lesson | Category |
|---|--------|----------|
| 1 | Document scope for audience (academic ≠ production) | Documentation |
| 2 | Early risk identification prevents crisis | Risk Management |
| 3 | Daily standups 5x faster than weekly reports | Communication |
| 4 | Technical spike before sprint commitment | Technical |
| 5 | Third-party dependencies need 2-week lead | Planning |
| 6 | Parallel artifact development prevents gaps | Planning |
| 7 | Track contributions including process work | Team |
| 8 | AI provides structure; humans add context | Tools |

### AI Usage Transparency

**Pattern:** 70% AI structure / 30% human refinement

**Representative Prompts & Adjustments:**

| Phase | Prompt Example | AI Output | Human Adjustment |
|-------|----------------|-----------|------------------|
| **A** | *"Create 3-level WBS for pet care booking app with effort estimates"* | Generic WBS with USD pricing, 5 work packages | Added Vietnam context (₫VND), expanded to 23 packages, localized role titles |
| **B** | *"Generate RACI matrix template for 8-person startup team"* | Standard RACI with generic roles | Mapped to actual team (Giang/Chính/Hải + simulated), added HomePet-specific activities |
| **C** | *"Compare Agile vs Waterfall for schedule management with pros/cons table"* | Academic comparison, no examples | Added Sprint blocker stories (WebSocket Day 3), Gantt cascade examples (M2→M5) |

**Key Insight:** AI excels at PMBOK-compliant structure; humans add project-specific examples, Vietnam market context (ITviec salaries, HCMC clinic data), and retrospective honesty (Phase B over-engineering critique).

*Full prompt archive with responses in Appendix C.*

---

## 7. CONCLUSION & RECOMMENDATIONS

### 7.1 Project Success Evaluation

| Dimension | Target | Actual | Status |
|-----------|--------|--------|--------|
| Schedule | 4 phases, 14 weeks | All on-time | ✅ |
| Budget | ₫477M Charter | ₫449.7M (-5.7%) | ✅ |
| Sprint Velocity | 37 points | 34 (92%) | ⚠️ |

### 7.2 Objectives Achievement

| Objective | Target | Achievement | Evaluation |
|-----------|--------|-------------|------------|
| O1: User Research | 10-15 interviews | Protocol ready | ✅ Process complete |
| O2: Clinic Partnerships | 20 clinics | Template ready | ✅ Process complete |
| O3: UAT Success | ≥90% | Test cases prepared | 🔄 Week 12-13 execution |
| O4: Technical Quality | Lighthouse ≥90 | 87 achieved | ⚠️ Optimization needed |
| O5: Academic Performance | SE358 ≥85% | On-track | 🔄 Final grading pending |

### 7.3 Methodology Recommendation

**For HomePet Pro Phase 2:** Implement Hybrid methodology

**Waterfall Components:**
- M1-M5 milestone gates for investor/clinic commitments
- Budget baseline locked at project start
- Critical path analysis for dependency management
- 6-month roadmap with quarterly checkpoints

**Agile Components:**
- 2-week sprints during development phases
- Daily standups for blocker visibility
- Product Backlog reprioritization within milestone constraints
- Sprint Retrospectives for continuous improvement

**Rationale:** Clinic partners need predictable dates (Waterfall); development teams need adaptation flexibility (Agile). Hybrid balances stakeholder commitments with technical uncertainty.

### 7.4 Recommendations for Future Projects

1. **Scope Documentation by Purpose:** Academic projects need concept demonstration, not production-grade documentation. Target 200-300 words per artifact unless complexity justifies more.

2. **Front-Load Risk Identification:** Begin Risk Register Week 1 (draft), not Week 7 (formal). Early visibility enables proactive mitigation before issues materialize.

3. **Validate Infrastructure Early:** Technical spike (4h) before development commitment. Don't assume hosting capabilities—verify WebSocket support, API quotas, third-party service limits.

4. **Plan for Third-Party Delays:** Submit API requests 2 weeks before needed. External approvals outside team control; build buffer for delays.

5. **Track Contributions Explicitly:** Include process work (facilitation, documentation, review) in contribution percentages. Prevents "free-rider" perception for non-coding roles.

### 7.5 Personal Development

| Member | Key Skills Developed |
|--------|---------------------|
| **Giang (PM)** | Schedule management, Scrum facilitation, stakeholder communication |
| **Chính (BA/QA)** | Requirements validation, Product Owner role, quality planning |
| **Hải (Cost)** | Budget estimation, resource allocation, Dev Team collaboration |

---

## 8. REFERENCES

### Course Materials
- SE358 Course Objective Document (Practical Guide and Project)
- PMBOK Guide, 7th Edition (Project Management Institute)

### Project Documents (Appendix A-D)
- Phase A: Charter, WBS, Gantt Chart, Stakeholder Register, Retrospective A
- Phase B: Budget, Quality/Risk/Resource/Communication Plans, Kick-off Minutes, Retrospective B
- Phase C: Sprint Backlog, Daily Scrums, Sprint Retrospective, Agile vs Waterfall Comparison, Retrospective C
- Phase D: Presentation Slides, Project Closure Report, Personal Reflections

### Market Data
- Vietnam Pet Care Market Analysis (2023-2028 projections)
- HCMC Pet Owner Survey Data (Báo Lao Động)
- ITviec.vn Vietnam IT Salary Benchmarks (2025)

### Case Studies Referenced (Personal Reports)
- Cyberpunk 2077: Schedule Management Failure Analysis (Giang)
- No Man's Sky: Requirements Validation Failure Analysis (Chính)
- Stardew Valley: Cost Efficiency Success Analysis (Hải)

---

---

**End of Final Research Report**

*Appendices A-D referenced in Table of Contents (separate documents)*

---

## DOCUMENT APPROVAL

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Project Manager | Đặng Ngọc Trường Giang | Week 14 | _____________ |
| BA/QA Lead | Lê Hùng Chính | Week 14 | _____________ |
| Cost Analyst | Nguyễn Quốc Hải | Week 14 | _____________ |

**Contribution Balance (Phase D):**
- Giang: 34% (Report structure, Schedule analysis, PM lessons)
- Chính: 33% (Agile vs Waterfall section, Quality insights, Sprint analysis)
- Hải: 33% (Budget summary, Resource analysis, Technical lessons)

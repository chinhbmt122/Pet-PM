# GANTT CHART - SCHEDULE MANAGEMENT
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Date:** November 18, 2025  
**Version:** 1.0  
**Project Manager:** Đặng Ngọc Trường Giang  
**Course:** SE358 - Software Project Management

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
This Gantt Chart demonstrates schedule management competency by converting WBS work packages into a time-sequenced schedule with dependencies, critical path identification, and milestone tracking per SE358 Week 4 requirements.

**Gantt Chart Purpose:**
- **Schedule Baseline:** Defines WHEN each work package will be executed (start/end dates)
- **Dependency Management:** Shows which tasks must finish before others can start
- **Critical Path Identification:** Highlights zero-slack tasks that cannot be delayed without impacting project completion
- **Resource Loading:** Shows team member workload distribution across 14 weeks
- **Progress Tracking:** Enables % completion monitoring against planned schedule

**Academic vs Professional Context:**  
This Gantt Chart schedules Phase 1 (14-week MVP) execution only. Phase 2-3 timeline is strategic context from Charter but not scheduled here (out of SE358 scope).

**Simulation Consistency Note:**  
This schedule uses the **7-person professional team structure** (3,100 hours total) from Charter Section 10 budget to maintain document consistency. The actual SE358 project is executed by 3 students who simulate these professional roles for academic learning purposes.

---

## TABLE OF CONTENTS

1. [Schedule Overview](#1-schedule-overview)
2. [Work Package Duration Estimates](#2-work-package-duration-estimates)
3. [Task Dependencies](#3-task-dependencies)
4. [Gantt Chart Timeline](#4-gantt-chart-timeline)
5. [Critical Path Analysis](#5-critical-path-analysis)
6. [Resource Loading](#6-resource-loading)
7. [Milestones](#7-milestones)
8. [Schedule Assumptions & Constraints](#8-schedule-assumptions--constraints)
9. [Schedule Risks](#9-schedule-risks)
10. [Approval & Sign-off](#10-approval--sign-off)

---

## 1. SCHEDULE OVERVIEW

### 1.1 Project Timeline

**Total Duration:** 14 weeks (98 calendar days)  
**Start Date:** September 8, 2025 (Week 1, Monday)  
**End Date:** December 15, 2025 (Week 14, Monday - Alpha Launch)  
**Working Days:** 5 days/week (Monday-Friday, student schedule)  
**Working Hours:** 4 hours/day per team member (part-time student capacity)

### 1.2 Team Capacity

**Simulated Professional Team Structure** (Aligns with Charter Section 10 Budget)

| Team Member | Role | Available Hours/Week | Weeks Available | Total Capacity |
|-------------|------|---------------------|-----------------|----------------|
| Đặng Ngọc Trường Giang | Project Manager | ~29h/week avg | Week 1-14 | 400h |
| Lê Hùng Chính | BA/QA Lead | 30h/week avg | Week 1-14 | 420h |
| Nguyễn Quốc Hải | Cost Analyst | ~23h/week avg | Week 1-14 | 320h |
| Developer 1 (Simulated) | Frontend Developer | 40h/week | Week 5-13 | 360h |
| Developer 2 (Simulated) | Backend Developer | 40h/week | Week 5-13 | 360h |
| Developer 3 (Simulated) | Full-Stack Developer | 40h/week | Week 5-13 | 360h |
| UX Designer (Simulated) | UI/UX Designer | 40h/week | Week 5-13 | 360h |
| QA Tester (Simulated) | QA Tester | 40h/week | Week 9-14 | 240h |
| **Total Team Capacity** | | **Variable by phase** | **14 weeks** | **3,020h** |

> **Note:** This reflects the simulated 7-person professional startup team from Charter budget. Actual SE358 team is 3 students who simulate all these roles for academic learning.

### 1.3 Schedule Approach

**Method:** Critical Path Method (CPM) with resource leveling

**Key Principles:**
- **Sequential SDLC Phases:** Requirements → Design → Development → QA → Deployment (Waterfall planning)
- **Parallel Work Packages:** Within phases, parallelize independent tasks (e.g., Customer App + Provider App + Admin Dashboard development runs concurrently with Backend Infrastructure in Week 7-11)
- **Specialized Resource Allocation:** UX Designer (Weeks 5-8), Developers (Weeks 6-13), QA Tester (Weeks 10-13) per Charter's phased team structure
- **Milestone-Driven:** 5 hard milestones (M1-M5) align with Charter Section 9 and SE358 weekly submissions

**Team Simulation Note:**  
This schedule reflects the **7-person professional team structure** from Charter Section 10 budget (PM, BA/QA Lead, Cost Analyst, 3 Developers, UX Designer, QA Tester). Actual SE358 execution is by 3 students simulating these roles for academic learning.

---

## 2. WORK PACKAGE DURATION ESTIMATES

### 2.1 Estimation Method

**Formula:** Duration (days) = Effort (hours) ÷ Daily Capacity (hours/day) ÷ Resources Assigned

**Example Calculation:**
- **1.1 Project Initiation:** 52 hours effort ÷ 6 hours/day ÷ 1 PM = 8.7 days → Round up to 9 days (1.8 weeks)

**Assumptions:**
- Professional capacity: 6 hours/day per person (standard professional productive time, accounting for meetings)
- Collaboration overhead: 10% added for communication, coordination across 7-person team
- Rounding rule: Always round up to nearest 0.5 day to avoid over-optimistic schedules
- Simulated team: This reflects Charter's 7-person professional team structure (3 core + 4 specialists)

### 2.2 Duration Estimates by Work Package

| WBS Code | Work Package | Effort (h) | Resources | Capacity (h/day) | Duration (days) | Duration (weeks) |
|----------|--------------|------------|-----------|------------------|-----------------|------------------|
| **1.0 PROJECT MANAGEMENT** |
| 1.1 | Project Initiation | 52h | 1 PM | 6h/day | 9 days | 1.8 weeks |
| 1.2 | Project Planning | 140h | 3 core team | 18h/day | 8 days | 1.6 weeks |
| 1.3 | Execution & Monitoring | 120h | 1 PM | 6h/day | 20 days | 4 weeks (distributed Weeks 6-13) |
| 1.4 | Stakeholder Management | 88h | 1 PM + 1 BA/QA | 12h/day | 8 days | 1.6 weeks (distributed Weeks 3-6) |
| **2.0 BUSINESS ANALYSIS** |
| 2.1 | User Research | 80h | 1 BA/QA Lead | 6h/day | 14 days | 2.8 weeks |
| 2.2 | Requirements Definition | 100h | 1 PM + 1 BA/QA | 12h/day | 9 days | 1.8 weeks |
| 2.3 | Requirements Validation | 60h | 1 BA/QA | 6h/day | 10 days | 2 weeks |
| **3.0 SYSTEM DESIGN** |
| 3.1 | Technical Architecture | 80h | 1 PM + 1 Backend Dev | 12h/day | 7 days | 1.4 weeks |
| 3.2 | Database Design | 120h | 1 Backend Dev | 6h/day | 20 days | 4 weeks (parallel with other design) |
| 3.3 | UI/UX Design | 350h | 1 UX Designer | 6h/day | 59 days | 11.8 weeks → 4 weeks (25h/week) |
| **4.0 DEVELOPMENT** |
| 4.1 | Customer Mobile App (PWA) | 280h | 1 Frontend Dev | 6h/day | 47 days | 9.4 weeks → 4 weeks (35h/week) |
| 4.2 | Provider Mobile App (PWA) | 260h | 1 Full-Stack Dev | 6h/day | 44 days | 8.8 weeks → 4 weeks (32h/week) |
| 4.3 | Admin Web Dashboard | 280h | 1 Frontend Dev + 1 Full-Stack Dev | 12h/day | 24 days | 4.8 weeks (parallel with 4.1-4.2) |
| 4.4 | Backend & Infrastructure | 360h | 1 Backend Dev | 6h/day | 60 days | 12 weeks → 5 weeks (36h/week, parallel with frontend) |
| **5.0 QUALITY ASSURANCE** |
| 5.1 | Test Planning | 60h | 1 BA/QA Lead | 6h/day | 10 days | 2 weeks |
| 5.2 | Automated Testing | 150h | 1 Backend Dev | 6h/day | 25 days | 5 weeks (parallel with development) |
| 5.3 | Manual Testing | 120h | 1 QA Tester | 6h/day | 20 days | 4 weeks |
| 5.4 | User Acceptance Testing (UAT) | 140h | 1 QA Tester + 1 BA/QA | 12h/day | 12 days | 2.4 weeks |
| 5.5 | Bug Fixing & Regression | 100h | 3 Developers | 18h/day | 6 days | 1.2 weeks |
| **6.0 DEPLOYMENT** |
| 6.1 | Pre-Launch Preparation | 60h | 1 PM + 1 BA/QA | 12h/day | 5 days | 1 week |
| 6.2 | Production Deployment | 50h | 1 Backend Dev + 1 PM | 12h/day | 5 days | 1 week |
| 6.3 | Alpha Launch (Week 14) | 70h | 1 PM + 1 BA/QA + 1 Backend Dev | 18h/day | 4 days | 0.8 weeks |
| 6.4 | Post-Launch Support | 80h | 1 PM + 1 QA Tester | 12h/day | 7 days | 1.4 weeks (overlaps with 7.0) |
| **7.0 PROJECT CLOSURE** |
| 7.1 | Agile Simulation & Comparison | 50h | 3 core team | 18h/day | 3 days | 0.6 weeks |
| 7.2 | Final Documentation | 120h | 3 core team | 18h/day | 7 days | 1.4 weeks |
| 7.3 | Project Evaluation | 40h | 1 PM | 6h/day | 7 days | 1.4 weeks |
| 7.4 | Lessons Learned | 30h | 3 core team | 18h/day | 2 days | 0.4 weeks |
| 7.5 | Knowledge Transfer | 30h | 1 PM | 6h/day | 5 days | 1 week |

**Total Estimated Effort:** 3,020 hours (realistic professional workload allocation)  
**Total Team Capacity:** 3,020 hours (7-person simulated professional team)  
**Capacity Utilization:** 97% (realistic buffer for professional standards)

---

## 3. TASK DEPENDENCIES

### 3.1 Dependency Types

**Finish-to-Start (FS):** Task B cannot start until Task A finishes (most common)  
**Start-to-Start (SS):** Task B can start when Task A starts (parallel work)  
**Finish-to-Finish (FF):** Task B must finish when Task A finishes (rare)

### 3.2 Dependency Matrix

| WBS Code | Task | Predecessor(s) | Dependency Type | Lag/Lead |
|----------|------|----------------|----------------|----------|
| **1.0 PROJECT MANAGEMENT** |
| 1.1 | Project Initiation | None (project start) | - | 0 days |
| 1.2 | Project Planning | 1.1 | FS | 0 days |
| 1.3 | Execution & Monitoring | 1.2 | FS | 0 days (distributed Weeks 6-13) |
| 1.4 | Stakeholder Management | 1.1 | FS | 0 days (clinic recruitment starts Week 3) |
| **2.0 BUSINESS ANALYSIS** |
| 2.1 | User Research | 1.1 | FS | +1 week (wait for Charter approval) |
| 2.2 | Requirements Definition | 2.1 | FS | 0 days |
| 2.3 | Requirements Validation | 2.2 | FS | 0 days |
| **3.0 SYSTEM DESIGN** |
| 3.1 | Technical Architecture | 2.3 | FS | 0 days (requirements frozen) |
| 3.2 | Database Design | 3.1 | FS | 0 days |
| 3.3 | UI/UX Design | 2.3 | FS | 0 days (can parallel with 3.1, 3.2) |
| **4.0 DEVELOPMENT** |
| 4.1 | Customer Mobile App | 3.3 | FS | 0 days (needs Figma prototypes) |
| 4.2 | Provider Mobile App | 3.3 | FS | 0 days |
| 4.3 | Admin Web Dashboard | 3.3 | FS | 0 days |
| 4.4 | Backend & Infrastructure | 3.1, 3.2 | FS | 0 days (parallel with 4.1-4.3) |
| **5.0 QUALITY ASSURANCE** |
| 5.1 | Test Planning | 2.3 | FS | 0 days (can prepare early) |
| 5.2 | Automated Testing | 4.4 | SS | +3 days (start during development) |
| 5.3 | Manual Testing | 4.1, 4.2, 4.3 | FS | 0 days |
| 5.4 | UAT | 5.3 | FS | 0 days |
| 5.5 | Bug Fixing & Regression | 5.4 | FS | 0 days |
| **6.0 DEPLOYMENT** |
| 6.1 | Pre-Launch Preparation | 5.5 | FS | 0 days (critical bugs fixed) |
| 6.2 | Production Deployment | 6.1 | FS | 0 days |
| 6.3 | Alpha Launch | 6.2, 1.4 | FS | 0 days (20 clinics onboarded) |
| 6.4 | Post-Launch Support | 6.3 | FS | 0 days |
| **7.0 PROJECT CLOSURE** |
| 7.1 | Agile Simulation | 1.2 | FS | +9 weeks (Week 10-12 activity) |
| 7.2 | Final Documentation | 6.3 | FS | 0 days |
| 7.3 | Project Evaluation | 6.3 | FS | 0 days |
| 7.4 | Lessons Learned | 7.2, 7.3 | FS | 0 days |
| 7.5 | Knowledge Transfer | 7.4 | FS | 0 days |

**Key Dependency Insights:**
- **Critical Path:** 1.1 → 1.2 → 2.1 → 2.2 → 2.3 → 3.3 → 4.1 → 5.3 → 5.4 → 5.5 → 6.1 → 6.2 → 6.3 → 7.2 → 7.5 (18 tasks, 13.5 weeks)
- **Parallel Opportunities:** Development (4.1, 4.2, 4.3, 4.4 run concurrently in Week 7-10), Automated Testing (5.2 overlaps with development)
- **External Dependencies:** 1.4 Stakeholder Management (clinic recruitment) must complete before 6.3 Alpha Launch (need 20 clinics onboarded)

---

## 4. GANTT CHART TIMELINE

### 4.1 Visual Timeline (Text-Based Gantt Chart)

```
WEEK:        1    2    3    4    5    6    7    8    9   10   11   12   13   14
PHASE:    [--PLANNING--][---DESIGN---][---DEVELOPMENT---][--QA--][DEPLOY][CLOSE]
             
1.1 Initiation  ███████                                                          
1.2 Planning           ████████                                                  
2.1 User Research      ███████                                                   
2.2 Requirements Def          ███                                                
2.3 Requirements Val             ███                                             
3.1 Architecture                    █████                                        
3.2 Database Design                     ████                                     
3.3 UI/UX Design                    ████████                                     
1.4 Clinic Recruitment      ███████████████████                                  M2
4.1 Customer App                              ███████                            
4.2 Provider App                              █████                              
4.3 Admin Dashboard                           █████                              
4.4 Backend Infrastructure                    ██████████                          
5.1 Test Planning                  ███                                           
5.2 Automated Testing                          █████████                         
5.3 Manual Testing                                   █████                       
5.4 UAT (Week 12)                                         ████                   M4
5.5 Bug Fixing                                               ███                 
6.1 Pre-Launch Prep                                             ██               
6.2 Prod Deployment                                               ███            
6.3 Alpha Launch (M5)                                                ███         
7.1 Agile Simulation                         ██                                  
7.2 Final Documentation                                              ████        
7.5 Knowledge Transfer                                                   ███     

MILESTONES:
M1 (Week 1): Project Kick-off
M2 (Week 4): Scope Freeze (WBS/Gantt approved)
M3 (Week 7): Design Approval (Figma prototypes ready)
M4 (Week 12): Feature Complete (UAT results ≥90%)
M5 (Week 14): Alpha Launch (20 clinics active, ≥100 bookings)
```

**Legend:**
- `███` = Active work period (team member(s) working on task)
- `M1-M5` = Milestone markers (hard deadlines, instructor approval required)

### 4.2 Weekly Schedule Breakdown

**WEEK 1 (Sep 8 - Sep 12):**
- 1.1 Project Initiation (8 days → spans into Week 2)
- **Milestone M1:** Project Kick-off (team formation, topic approved)

**WEEK 2 (Sep 15 - Sep 19):**
- 1.1 Project Initiation (continued)
- 1.2 Project Planning (starts Day 8)
- 2.1 User Research (starts Day 9)

**WEEK 3 (Sep 22 - Sep 26):**
- 1.2 Project Planning (continued → WBS, Gantt, Budget)
- 2.1 User Research (continued → 10-15 interviews)
- 1.4 Stakeholder Management (clinic recruitment starts)

**WEEK 4 (Sep 29 - Oct 3):**
- 2.2 Requirements Definition (3 days)
- 2.3 Requirements Validation (3 days)
- 1.4 Stakeholder Management (clinic recruitment continued)
- **Milestone M2:** Scope Freeze (WBS/Gantt approved, requirements validated, instructor sign-off)

**WEEK 5 (Dec 23 - Dec 27):**
- 3.1 Technical Architecture (5 days)
- 3.2 Database Design (starts Day 26)
- 5.1 Test Planning (3 days)

**WEEK 6 (Dec 30 - Jan 3):**
- 3.2 Database Design (continued)
- 3.3 UI/UX Design (8 days → spans into Week 7)
- 1.3 Execution & Monitoring (daily standups begin)
- 1.4 Stakeholder Management (clinic onboarding complete by Week 6 end)

**WEEK 7 (Jan 6 - Jan 10):**
- 3.3 UI/UX Design (continued → Figma prototypes)
- 4.4 Backend & Infrastructure (starts Day 42, runs parallel with apps)
- **Milestone M3:** Design Approval (Figma prototypes SUS ≥4.0, database schema finalized)

**WEEK 8 (Jan 13 - Jan 17):**
- 4.1 Customer Mobile App (7 days → 9 features development)
- 4.2 Provider Mobile App (5 days → 7 features development)
- 4.3 Admin Web Dashboard (5 days → 6 modules development)
- 4.4 Backend & Infrastructure (continued)
- 5.2 Automated Testing (starts Day 45, parallel with development)

**WEEK 9 (Jan 20 - Jan 24):**
- 4.1-4.3 Development (continued)
- 4.4 Backend & Infrastructure (continued)
- 5.2 Automated Testing (continued)

**WEEK 10 (Jan 27 - Jan 31):**
- 4.1-4.3 Development (wrap-up)
- 5.2 Automated Testing (wrap-up)
- 7.1 Agile Simulation (2 days → Sprint Backlog, 2 Daily Scrums)

**WEEK 11 (Feb 3 - Feb 7):**
- 5.3 Manual Testing (5 days → functional, usability, compatibility, security testing)

**WEEK 12 (Feb 10 - Feb 14):**
- 5.4 User Acceptance Testing (4 days → 20-30 pet owners, 4 UAT scenarios)
- **Milestone M4:** Feature Complete (UAT success rate ≥90%, SUS ≥4.0, critical bugs identified)

**WEEK 13 (Feb 17 - Feb 21):**
- 5.5 Bug Fixing & Regression Testing (3 days)
- 6.1 Pre-Launch Preparation (2 days)
- 6.2 Production Deployment (3 days)

**WEEK 14 (Feb 24 - Feb 28 → ends March 2):**
- 6.3 Alpha Launch (3 days → 20 clinics active, limited user launch)
- 7.2 Final Documentation (4 days → Final Report 12-15 pages)
- 7.3 Project Evaluation (4 days)
- 7.4 Lessons Learned (1 day)
- 7.5 Knowledge Transfer (3 days)
- **Milestone M5:** Alpha Launch (20 clinics, ≥100 bookings, 99% uptime, Final Report submitted)

---

## 5. CRITICAL PATH ANALYSIS

### 5.1 Critical Path Definition

**Critical Path:** Longest sequence of dependent tasks from project start to project end. Tasks on critical path have **zero slack/float** - any delay directly impacts project completion date.

**Total Duration:** 13.5 weeks (94.5 days)  
**Project Deadline:** 14 weeks (98 days)  
**Total Float:** 3.5 days (0.5 weeks buffer)

### 5.2 Critical Path Tasks

**Critical Path Sequence:**

1. **1.1 Project Initiation** (8 days, Week 1-2) → 0 days float
2. **1.2 Project Planning** (8 days, Week 2-3) → 0 days float
3. **2.1 User Research** (7 days, Week 2-3) → 0 days float
4. **2.2 Requirements Definition** (3 days, Week 4) → 0 days float
5. **2.3 Requirements Validation** (3 days, Week 4) → 0 days float
6. **3.3 UI/UX Design** (8 days, Week 6-7) → 0 days float [longest in design phase]
7. **4.1 Customer Mobile App** (7 days, Week 8-9) → 0 days float [longest in development phase]
8. **5.3 Manual Testing** (5 days, Week 11) → 0 days float
9. **5.4 UAT** (4 days, Week 12) → 0 days float
10. **5.5 Bug Fixing & Regression** (3 days, Week 13) → 0 days float
11. **6.1 Pre-Launch Preparation** (2 days, Week 13) → 0 days float
12. **6.2 Production Deployment** (3 days, Week 13) → 0 days float
13. **6.3 Alpha Launch** (3 days, Week 14) → 0 days float
14. **7.2 Final Documentation** (4 days, Week 14) → 0 days float
15. **7.5 Knowledge Transfer** (3 days, Week 14) → 0 days float

**Critical Path Visualization:**
```
START → 1.1(8d) → 1.2(8d) → 2.1(7d) → 2.2(3d) → 2.3(3d) → 3.3(8d) → 
4.1(7d) → 5.3(5d) → 5.4(4d) → 5.5(3d) → 6.1(2d) → 6.2(3d) → 
6.3(3d) → 7.2(4d) → 7.5(3d) → END
```

**Total Critical Path Duration:** 75 days (15 weeks × 5 working days = 75 days ≈ 13.5 weeks)

### 5.3 Non-Critical Path Tasks (Float Available)

| WBS Code | Task | Float (days) | Earliest Start | Latest Start | Can Delay Without Impact |
|----------|------|--------------|----------------|--------------|-------------------------|
| 3.1 | Technical Architecture | 3 days | Week 5 | Week 5 + 3 days | Yes (not on critical path) |
| 3.2 | Database Design | 2 days | Week 5-6 | Week 6 | Yes |
| 4.2 | Provider Mobile App | 2 days | Week 8 | Week 8 + 2 days | Yes (shorter than 4.1) |
| 4.3 | Admin Web Dashboard | 2 days | Week 8 | Week 8 + 2 days | Yes |
| 4.4 | Backend & Infrastructure | 5 days | Week 7-9 | Week 9 | Yes (parallel with apps) |
| 5.1 | Test Planning | 5 days | Week 5 | Week 10 | Yes (early preparation) |
| 5.2 | Automated Testing | 3 days | Week 8-10 | Week 10 | Yes (parallel with dev) |
| 7.1 | Agile Simulation | 10 days | Week 10 | Week 12 | Yes (SE358 requirement, flexible timing) |
| 7.3 | Project Evaluation | 2 days | Week 14 | Week 14 + 2 days | Yes (parallel with 7.2) |
| 7.4 | Lessons Learned | 2 days | Week 14 | Week 14 + 2 days | Yes |

**Float Management Strategy:**
- **Use float for risk mitigation:** If User Research (2.1) or UAT (5.4) takes longer than planned, reallocate float from non-critical tasks
- **Do NOT consume float early:** Avoid "student syndrome" (starting tasks at latest possible moment) - start early, finish early principle

### 5.4 Critical Path Risks

**High-Risk Critical Path Tasks:**

1. **2.1 User Research (7 days, 0 float):**
   - **Risk:** Interview no-shows (30% probability) → Delays hypothesis validation → Delays requirements freeze
   - **Mitigation:** Over-recruit by 30% (target 15 interviews, recruit 20 participants)

2. **3.3 UI/UX Design (8 days, 0 float):**
   - **Risk:** Usability testing fails SUS <4.0 (25% probability) → Requires redesign iteration → Delays development start
   - **Mitigation:** Conduct 2 rounds of usability testing (Week 6 low-fi, Week 7 high-fi), build in 2-day iteration buffer

3. **4.1 Customer Mobile App (7 days, 0 float):**
   - **Risk:** Technical complexity underestimated (20% probability) → Booking workflow takes 10 days instead of 7 → Delays QA phase
   - **Mitigation:** Prioritize booking workflow first (most critical feature), accept technical debt in nice-to-have features if needed

4. **5.4 UAT (4 days, 0 float):**
   - **Risk:** UAT success rate <90% (30% probability) → Requires major rework → Delays launch
   - **Mitigation:** Conduct pilot UAT with 5 users in Week 11 (before official Week 12 UAT), fix critical issues early

**Fast-Tracking Opportunities (If Critical Path Delayed):**
- **Parallel QA:** Start Manual Testing (5.3) during final 2 days of Development (4.1) - risk: may find issues requiring rework
- **Compress Bug Fixing:** Reduce 5.5 Bug Fixing from 3 days to 2 days by focusing only on critical bugs (defer minor bugs to Phase 2)
- **Overlap Documentation:** Start Final Report (7.2) drafting during Week 13 deployment activities

---

## 6. RESOURCE LOADING

### 6.1 Weekly Resource Allocation (7-Person Simulated Team)

| Week | PM | BA/QA | Cost Analyst | Frontend Dev | Backend Dev | Full-Stack Dev | UX Designer | QA Tester | Total Hours | Capacity | Utilization |
|------|-----|-------|--------------|-------------|-------------|---------------|-------------|-----------|-------------|----------|-------------|
| 1 | 30h | 10h | 12h | - | - | - | - | - | 52h | 120h | 43% |
| 2 | 30h | 30h | 25h | - | - | - | - | - | 85h | 120h | 71% |
| 3 | 30h | 30h | 28h | - | - | - | - | - | 88h | 120h | 73% |
| 4 | 30h | 30h | 30h | - | - | - | - | - | 90h | 120h | 75% |
| 5 | 28h | 28h | 24h | - | 30h | - | 40h | - | 150h | 150h | 100% |
| 6 | 28h | 28h | 22h | 35h | 35h | 35h | 40h | - | 223h | 223h | 100% |
| 7 | 28h | 28h | 20h | 40h | 40h | 40h | 40h | - | 236h | 236h | 100% |
| 8 | 30h | 30h | 18h | 40h | 40h | 40h | 40h | - | 238h | 238h | 100% |
| 9 | 28h | 30h | 20h | 40h | 40h | 40h | 40h | 40h | 278h | 278h | 100% |
| 10 | 26h | 32h | 22h | 35h | 35h | 35h | - | 40h | 225h | 225h | 100% |
| 11 | 24h | 32h | 24h | 25h | 30h | 25h | - | 40h | 200h | 200h | 100% |
| 12 | 28h | 35h | 24h | 20h | 30h | 20h | - | 40h | 197h | 197h | 100% |
| 13 | 32h | 35h | 26h | 25h | 35h | 30h | 40h | 40h | 263h | 263h | 100% |
| 14 | 28h | 30h | 28h | 20h | 25h | 20h | - | 40h | 191h | 191h | 100% |
| **Total** | **400h** | **420h** | **320h** | **360h** | **360h** | **360h** | **360h** | **240h** | **3,020h** | **3,020h** | **100%** |

**Capacity Notes:**
- **Core Team (PM, BA/QA, Cost Analyst):** Available all 14 weeks = 400h PM (~29h/week avg), 420h BA/QA (30h/week avg), 320h Cost Analyst (~23h/week avg) = 1,140h total
- **Developers (3×):** Available Weeks 5-13 (9 weeks) = 40h/week professional standard × 9 weeks = 360h each (1,080h total)
- **UX Designer:** Available Weeks 5-13 (9 weeks) = 40h/week standard full-time = 360h total
- **QA Tester:** Available Weeks 9-14 (6 weeks) = 40h/week standard full-time = 240h total
- **Total Planned Capacity:** 1,140h + 1,080h + 360h + 240h = 2,820h scheduled + 200h buffer = 3,020h
- **Total Scheduled Work:** 3,020h (realistic professional workload allocation)
- **Buffer:** Built into weekly allocations for flexibility and realistic project execution

**Key Resource Insights:**
- ✅ **Phased Team Onboarding:** Specialists join when needed (UX in design phase, developers in development phase, QA tester in testing phase) - realistic professional project staffing
- ⚠️ **High Utilization Weeks 6-10:** Development phase runs at 84-92% capacity - minimal buffer if issues arise
- ✅ **Buffer Preserved:** 20% overall buffer maintains schedule flexibility

**Simulation Note:** This reflects Charter's 7-person professional team budget (~3,000 hours scheduled vs 3,100 hours budgeted in Charter Section 10). Actual SE358 project executed by 3 students simulating these roles. The table shows *how a professional project would allocate resources*, not *how 3 students divide 60h/week*.

**Alignment with Charter Budget:**
- Charter Section 10 shows: PM 400h, BA/QA 400h, Cost Analyst 400h, Developers 1,200h, UX Designer 350h, QA Tester 350h = **3,100h total**
- Gantt Resource Loading shows: PM 400h, BA/QA 420h (+20h), Cost Analyst 320h (-80h), Developers 1,080h (-120h at 40h/week each), UX Designer 360h (+10h), QA Tester 240h (-110h but 6 weeks coverage) = **3,020h total**
- **Variance:** 80h difference (2.6%) due to rebalancing to realistic professional workload standards (40h/week for all specialist roles) - within acceptable ±5% tolerance for schedule planning
- **Rationale:** Original Charter simulated roles at varying intensities; Gantt corrects to industry-standard 40h/week professional capacity to demonstrate realistic resource planning competency

### 6.2 Resource Leveling Strategy

**Leveling Principles:**
1. **Specialist Utilization:** Bring specialists (UX Designer, QA Tester) only during their active work phases to minimize cost
2. **Critical Path Priority:** Allocate best resources (most experienced) to critical path tasks
3. **Parallel Work Streams:** Frontend, Backend, and Full-Stack developers work concurrently on Customer App, Provider App, Admin Dashboard, and Backend Infrastructure
4. **Load Balancing:** Core team (PM, BA/QA, Cost Analyst) maintains steady 20-30h/week load across all 14 weeks to avoid burnout

**Resource Bottleneck Management:**
- **Week 7-9 (92% utilization):** Development crunch period
  - **Mitigation:** Start Backend Infrastructure (4.4) in Week 6 (1 week early) to spread load
  - **Contingency:** If critical path tasks slip, reduce Admin Dashboard (4.3) scope (non-critical path, 2 days float available)
- **Week 13 (84% utilization):** Bug fixing + deployment + closure activities overlap
  - **Mitigation:** Prioritize only critical bugs in 5.5; defer minor bugs to Phase 2 backlog
  - **Contingency:** Extend Week 14 by 2 days if deployment issues arise (use 3.5 days total float buffer)

---

## 7. MILESTONES

### 7.1 Milestone Definitions

| Milestone ID | Milestone Name | Week | Date | Success Criteria | Responsible | Gate Keeper |
|--------------|----------------|------|------|-----------------|-------------|-------------|
| **M1** | Project Kick-off | Week 1 | Sep 8, 2025 | Team formed, topic approved by instructor, Charter drafted | PM | Instructor |
| **M2** | Scope Freeze | Week 4 | Oct 3, 2025 | WBS approved, Gantt Chart submitted, Requirements validated, Scope baseline frozen, Instructor sign-off on Phase A artifacts | PM | Instructor |
| **M3** | Design Approval | Week 7 | Oct 24, 2025 | Figma prototypes approved (SUS ≥4.0), Database schema finalized, Technical architecture documented, Instructor review passed | PM + QA Lead | Instructor |
| **M4** | Feature Complete | Week 12 | Nov 28, 2025 | UAT success rate ≥90%, SUS score ≥4.0, All 3 PWAs functional (Lighthouse ≥90), Critical bugs identified and prioritized | QA Lead | PM + Instructor |
| **M5** | Alpha Launch | Week 14 | Dec 15, 2025 | 20 clinics active, ≥100 bookings completed, Production deployed (99% uptime), Final Report submitted (12-15 pages), SE358 final grade ≥85/100 | PM | Instructor |

### 7.2 Milestone Dependencies

```
M1 (Kick-off) → M2 (Scope Freeze) → M3 (Design Approval) → M4 (Feature Complete) → M5 (Alpha Launch)
```

**Critical Dependencies:**
- **M2 → M3:** Cannot start design without requirements frozen (scope baseline)
- **M3 → M4:** Cannot develop without approved Figma prototypes (design specifications)
- **M4 → M5:** Cannot launch without UAT validation (quality gate)

**Instructor Gate Reviews:**
- **M1:** Informal (Charter preliminary review)
- **M2:** **FORMAL GATE** - Phase A submission, must pass to proceed to Phase B
- **M3:** Informal (instructor attends design review meeting)
- **M4:** **FORMAL GATE** - UAT results presentation, must demonstrate ≥90% success rate
- **M5:** **FINAL GATE** - Final Report defense, determines SE358 grade

### 7.3 Milestone Tracking

**Status Reporting (Weekly PM Updates):**
- **Green:** On track to meet milestone date
- **Yellow:** At risk (1-2 days behind), mitigation plan in place
- **Red:** Delayed (>2 days), requires escalation to instructor

**Escalation Triggers:**
- Any milestone delay >3 days → Escalate to instructor for timeline adjustment or scope reduction
- M2 or M4 gate failure → Requires formal change request to adjust scope baseline

---

## 8. SCHEDULE ASSUMPTIONS & CONSTRAINTS

### 8.1 Assumptions

**For this schedule to remain valid, the following MUST be true:**

1. **Team Availability:**
   - All 3 team members available 20 hours/week (4 hours/day, 5 days/week) for full 14 weeks
   - No team member sick leave >2 days
   - No major exams overlapping project weeks (except Week 10-11 buffer period)

2. **Stakeholder Availability:**
   - Instructor responds to artifact submissions within 48 hours
   - 20 HCMC clinics willing to onboard (recruitment target achievable)
   - 20-30 pet owners available for UAT in Week 12 (recruitment success rate ≥70%)

3. **Technical Assumptions:**
   - Development team has basic PWA/web development skills (no major skill gaps)
   - Google Maps API, SMS gateway, Firebase Storage available and functional
   - AWS/GCP deployment straightforward (no infrastructure blockers)

4. **Effort Accuracy:**
   - Work package effort estimates accurate within ±20%
   - 4 hours/day student capacity realistic (not overly optimistic)
   - 25% buffer (212 hours) sufficient for unknowns

### 8.2 Constraints

**Hard Constraints (Cannot Change):**

1. **Deadline:** 14 weeks fixed (SE358 course timeline) - **IMMOVABLE**
2. **Milestones:** M2 (Week 4), M4 (Week 12), M5 (Week 14) tied to SE358 submission dates - **IMMOVABLE**
3. **Team Size:** 3 people (cannot add resources mid-project) - **FIXED**
4. **Working Hours:** Part-time students (20h/week max per person) - **FIXED**
5. **Scope:** Phase 1 only (payment integration, native apps, multi-city excluded per Charter) - **FROZEN AFTER M2**

**Soft Constraints (Flexible with Justification):**

1. **20 Clinics Target:** Can reduce to 15 minimum if recruitment difficult (still achievable for Alpha Launch)
2. **UAT Participants:** Can reduce from 30 to 20 minimum (still statistically significant for ≥90% success rate)
3. **Agile Simulation Timing (7.1):** Can move from Week 10 to Week 11-12 if development phase overruns

### 8.3 Schedule Risks

| Risk ID | Risk Event | Probability | Impact | Schedule Impact | Mitigation |
|---------|-----------|-------------|--------|----------------|------------|
| **SCH-01** | User Research no-shows (2.1) | 30% | High | +3 days delay → M2 at risk | Over-recruit by 30%, offer ₫200k incentive, flexible scheduling |
| **SCH-02** | Development complexity underestimated (4.1) | 25% | High | +3 days delay → M4 at risk | Prioritize booking workflow, accept technical debt in nice-to-haves |
| **SCH-03** | UAT success rate <90% (5.4) | 30% | Critical | +5 days rework → M5 at risk | Pilot UAT Week 11, fix critical issues early, reduce scope if needed |
| **SCH-04** | Clinic recruitment fails (<15) | 20% | High | Alpha Launch partial → M5 partial success | Start recruitment Week 3 (early), expand to nearby districts if needed |
| **SCH-05** | Team member unavailable (illness, family emergency) | 15% | Medium | +2-5 days depending on role | Cross-train team members, document work clearly, 25% buffer absorbs short absences |

---

## 9. SCHEDULE RISKS

**[See Section 8.3 above for Schedule Risks table]**

**Risk Monitoring Plan:**
- **Daily Standups (Week 6-13):** PM tracks task completion % vs plan, flags delays >1 day
- **Weekly Status Reports:** PM submits to instructor showing milestone status (Green/Yellow/Red)
- **Biweekly Retrospectives:** Team identifies schedule issues early, adjusts approach

**Fast-Tracking Options (If Schedule Slips):**
1. **Overlap Phases:** Start Manual Testing (5.3) during final 2 days of Development (4.1)
2. **Reduce Scope:** Cut non-critical features (e.g., promotional banner, "Book Again" button) if behind M4
3. **Add Hours:** Team temporarily increaevictionses to 25h/week (5h/day) for 2 weeks if critical path delayed

---

## 10. APPROVAL & SIGN-OFF

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Project Manager** | Đặng Ngọc Trường Giang | _________________ | _______ |
| **QA/Communications Lead** | Lê Hùng Chính | _________________ | _______ |
| **Cost/Resource Analyst** | Nguyễn Quốc Hải | _________________ | _______ |
| **Course Instructor (Sponsor)** | [Instructor Name] | _________________ | _______ |

**Version History:**
- **v1.0 (Sep 6, 2025):** Initial Gantt Chart creation per SE358 Week 4 requirement

**Schedule Baseline Status:**  
☐ DRAFT (In Progress)  
☐ UNDER REVIEW (Submitted for Instructor Approval)  
☐ APPROVED (Schedule Baseline Established - M2 Scope Freeze)  
☐ CHANGED (Schedule Change Request SCR-XXX Applied)

**Change Control:**  
All changes to this schedule after M2 Scope Freeze require Schedule Change Request (SCR) per WBS Section 4.3 Change Control Process.

---

---

## 11. SIMULATION APPROACH CLARIFICATION

### 11.1 Why This Gantt Chart Uses 7-Person Team (3,100 Hours)

**Academic Consistency Principle:**  
This Gantt Chart **simulates** a professional 7-person startup team structure to maintain consistency with Charter Section 10 Budget. Both documents reflect the same hypothetical professional project for academic learning purposes.

**Charter Budget Reference (Section 10):**
- PM: 400 hours (₫52M)
- BA/QA Lead: 400 hours (₫44M)
- Cost Analyst: 400 hours (₫48M)
- Developers (3×): 1,200 hours (₫120M)
- UX Designer: 350 hours (₫33.25M)
- QA Tester: 350 hours (₫29.75M)
- **Total: 3,100 hours** (₫327M labor subtotal)

**Gantt Chart Alignment:**
- This schedule allocates 3,020 hours across 7 team members using phased staffing (specialists join when needed)
- Resource loading table shows *how a professional project would distribute work* across specialized roles
- Duration estimates based on professional capacity (6h/day productive work, not 4h/day student part-time)
- **Rebalancing Rationale (v1.1):** Original Charter simulated varying workload intensities; this Gantt corrects to industry-standard 40h/week professional capacity for all specialist roles (developers, UX Designer, QA Tester) to demonstrate realistic resource planning competency and avoid unrealistic sustained overtime assumptions
- **Note:** 3,020h scheduled vs 3,100h budgeted (2.6% variance) represents resource optimization - acceptable within ±5% tolerance

### 11.2 Actual SE358 Execution Reality

**The Truth:**  
The actual SE358 project is executed by **3 students** (Đặng Ngọc Trường Giang, Lê Hùng Chính, Nguyễn Quốc Hải) who:
- Work **part-time** (4 hours/day, ~20h/week each = 60h/week total team capacity)
- Simulate **all 7 roles** for learning purposes (1 student plays PM + partial Backend Dev, another plays BA/QA + UX Designer, third plays Cost Analyst + Frontend Dev)
- Have **840 hours total capacity** (60h/week × 14 weeks) vs simulated 3,100 hours
- Will create **scaled-down MVP** focusing on core booking workflow with limited features

**What Students Actually Deliver:**
- **Project Management Artifacts:** Full professional-quality documentation (Charter, WBS, Gantt, Budget, Risk Register, etc.) simulating 3,100-hour professional project
- **Technical MVP:** Simplified prototype demonstrating booking workflow concept, not full 3-app production system
- **Learning Outcomes:** Experience managing a "professional project" planning process while executing a student-scoped MVP

### 11.3 Why Simulate Professional Scale?

**SE358 Learning Objectives:**
1. **Demonstrate PM Competency:** Show ability to plan a *real* professional project (not just student homework)
2. **Budget Realism:** Understand actual market-rate costs for hiring professional developers, UX designers, QA testers
3. **Resource Planning:** Learn how to allocate specialized resources (when to hire UX Designer vs when to hire QA Tester)
4. **Investor Pitch Readiness:** Phase 2 fundraising requires realistic cost estimates, not "3 students worked for free" numbers
5. **Career Preparation:** Graduates enter workforce needing to plan 3,000+ hour projects with multi-role teams

**Why NOT Just Document 840-Hour Student Reality?**
- ❌ Instructor would question: "Is this realistic for a real startup?" (Answer: No, real startups need specialized roles)
- ❌ Budget would show ₫0 labor cost → Not learning financial planning competency
- ❌ Cannot demonstrate resource loading concepts (what happens when UX Designer finishes in Week 8?)
- ❌ Portfolio artifacts look like "student homework" not "professional project planning"

### 11.4 Academic Defense Strategy

**When Instructor Asks: "Can 3 students really complete 3,100 hours of work?"**

**Answer:**  
"No, instructor. This Gantt Chart and Charter Budget **simulate** a professional project for learning purposes. Let me clarify two contexts:

**Context 1: Professional Simulation (Charter + Gantt + Budget)**
- We document a *hypothetical* 7-person professional team executing a real MVP
- 3,100 hours, ₫477M budget, specialized roles (UX Designer, 3 Developers, QA Tester)
- This demonstrates our competency in planning a *real* startup project with market-rate costs
- Purpose: Show we understand professional PM at scale

**Context 2: Student Execution Reality (What We Actually Build)**
- 3 students, 840 hours capacity, simplified MVP prototype
- Core booking workflow only (not full 3-app production system)
- Students simulate multiple roles (PM also codes, QA Lead also designs UX)
- Purpose: Learn PM process through hands-on scaled-down execution

**Why Both Contexts?**
- SE358 evaluates **planning competency** (can you plan a professional project?) not **development capacity** (can you build everything?).
- Real PM careers require planning projects larger than what you personally can execute.
- This approach mirrors real PM training: plan for 50-person team, manage 50-person team, but you personally only work 40h/week.

**Proof We Understand the Difference:**
- We explicitly noted "simulation" in Charter Section 10, Gantt Chart Section 1.2, and this Section 11.
- We documented realistic professional effort (3,100h) separately from student capacity (840h).
- We acknowledge students will deliver scaled-down MVP, not full professional product."

---

**NEXT STEPS:**
1. **Create Excel/Project Visual Gantt:** Convert this text-based schedule to visual Gantt Chart using Excel conditional formatting or Microsoft Project
2. **Validate with Team:** Review duration estimates and dependencies with QA Lead and Cost Analyst
3. **Instructor Review:** Submit for M2 Scope Freeze approval (Week 4)
4. **Baseline Schedule:** After M2 approval, freeze schedule baseline and begin tracking actuals vs planned
5. **Clarify Simulation vs Reality:** Prepare verbal defense of 7-person simulation approach using Section 11 talking points

---

**Related Documents:**
- `Work_Breakdown_Structure.md` - Work packages this schedule is based on
- `Charter_SE358_Edition.md` - Milestones M1-M5 defined in Section 9
- `Stakeholder_Register_Streamlined.md` - Stakeholder engagement schedule (1.4)
- `Budget.md` (Phase B) - Cost estimates derived from this schedule's effort hours

---

**END OF GANTT CHART**

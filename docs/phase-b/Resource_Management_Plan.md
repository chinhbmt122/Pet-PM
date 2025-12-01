# RESOURCE MANAGEMENT PLAN - PHASE B
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Prepared By:** Nguyễn Quốc Hải (Cost/Resource Analyst)  
**Reviewed By:** Đặng Ngọc Trường Giang (PM), Lê Hùng Chính (BA/QA Lead)  
**Course:** SE358 - Software Project Management  

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
This Resource Management Plan demonstrates personnel planning competency per PMBOK standards and SE358 Week 8 requirements. It defines roles, skills, workload distribution, and creates a RACI matrix showing who is Responsible, Accountable, Consulted, and Informed for each project activity.

**Resource Planning Purpose:**
- **Capacity Planning:** Match team member availability to work package demands
- **Skill Mapping:** Align expertise to tasks requiring specialized knowledge
- **Workload Leveling:** Prevent burnout by distributing work evenly across 14 weeks
- **Accountability Matrix:** Clarify decision rights and communication patterns (RACI)

**Academic vs Professional Context:**  
This plan simulates a **real 8-person professional startup team** structure (PM, BA/QA Lead, Cost Analyst, 3 Developers, UX Designer, QA Tester) to maintain consistency with Gantt Chart and Budget documents. The actual SE358 project is executed by 3 students (Giang, Chính, Hải) who simulate these professional roles for academic learning.

**Why This Matters:**  
Demonstrates understanding of: (1) Phased team onboarding (specialists join when needed), (2) Resource loading vs capacity (avoid 100%+ utilization), (3) Single point of failure risks (see Risk Register RSK-001), (4) RACI clarity prevents role confusion and duplicate work.

---

## TABLE OF CONTENTS

1. [Resource Management Overview](#1-resource-management-overview)
2. [Team Structure & Roles](#2-team-structure--roles)
3. [Skill Matrix](#3-skill-matrix)
4. [Resource Loading & Allocation](#4-resource-loading--allocation)
5. [RACI Matrix](#5-raci-matrix)
6. [Resource Acquisition Plan](#6-resource-acquisition-plan)
7. [Team Development Plan](#7-team-development-plan)
8. [Resource Risk Management](#8-resource-risk-management)
9. [Approval & Sign-off](#9-approval--sign-off)

---

## 1. RESOURCE MANAGEMENT OVERVIEW

### 1.1 Resource Management Approach

**Definition:** Resource management ensures the right people with the right skills are available at the right time to execute project work packages.

**PMBOK Resource Management Processes:**
1. **Plan Resource Management** → Define roles, responsibilities, skills (this document)
2. **Estimate Activity Resources** → Calculate hours needed per WBS package (Gantt Chart)
3. **Acquire Resources** → Hire team members at appropriate project phases
4. **Develop Team** → Build skills through training, knowledge transfer
5. **Manage Team** → Track performance, resolve conflicts, provide feedback
6. **Control Resources** → Monitor utilization, reallocate when overloaded

**Key Principles:**
- **Phased Onboarding:** Specialists join when their expertise is needed (UX Designer Weeks 5-13, QA Tester Weeks 9-14)
- **80% Target Utilization:** Aim for 70-85% utilization (not 100%) to allow buffer for unknowns
- **Cross-Functional Core Team:** PM, BA/QA, Cost Analyst available all 14 weeks for continuity
- **Avoid Single Points of Failure:** Document procedures, cross-train backups (see Risk Register RSK-001)

---

### 1.2 Resource Constraints

**Hard Constraints (SE358 Context):**
- **Team Size:** 3 students only (cannot hire additional resources)
- **Part-Time Availability:** ~20h/week per student (not full-time professionals)
- **14-Week Duration:** Fixed timeline (September 8 - December 15, 2025)
- **Budget Limit:** ₫449.7M baseline (₫299.2M labor simulated)

**Professional Simulation:**
- This document models a **8-person professional team** (consistent with Gantt + Budget)
- Shows how a REAL startup would staff Phase 1 MVP execution
- Demonstrates resource planning competency at professional scale

---

## 2. TEAM STRUCTURE & ROLES

### 2.1 Organizational Chart

```
                    Project Sponsor (Instructor)
                              |
                      Project Manager (PM)
                    Đặng Ngọc Trường Giang
                              |
        ┌─────────────────────┼─────────────────────┐
        |                     |                     |
    BA/QA Lead          Cost Analyst        Development Team
  Lê Hùng Chính      Nguyễn Quốc Hải             |
        |                                          |
        |                          ┌───────────────┼───────────────┐
   QA Tester                   Frontend      Backend       Full-Stack
   (Simulated)                   Dev           Dev            Dev
                              (Simulated)   (Simulated)   (Simulated)
                                                               
                                          UX Designer
                                          (Simulated)
```

**Team Structure Type:** **Projectized Organization**
- All team members report directly to PM
- Full authority over resources and budget
- Dedicated team (not matrixed across multiple projects)

---

### 2.2 Role Definitions

#### 2.2.1 Core Team (All 14 Weeks)

**Role 1: Project Manager (PM) - Đặng Ngọc Trường Giang**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Project planning, schedule management, stakeholder communication, risk monitoring, quality gate approvals, team coordination |
| **Key Deliverables** | Charter, WBS, Gantt Chart, Budget (with Hải), Risk Register, Weekly status reports, M1-M5 milestone reviews |
| **Decision Authority** | Go/No-Go decisions at quality gates, scope change approval, resource reallocation, budget spending |
| **Time Allocation** | 400 hours (Week 1-14), ~29h/week average, peak 32h Week 13 (deployment + closure) |
| **Skills Required** | Project management (PMBOK), Gantt charting, risk analysis, stakeholder management, presentation skills |
| **Performance Metrics** | Schedule variance (±1 week tolerance), budget variance (±10%), milestone achievement (5/5 gates passed) |

---

**Role 2: BA/QA Lead - Lê Hùng Chính**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Requirements elicitation, user research, UAT facilitation, quality planning, SUS/NPS measurement, documentation |
| **Key Deliverables** | Requirements document, User research report, Quality Management Plan, UAT test cases, UAT results analysis, Communication Plan |
| **Decision Authority** | Requirements prioritization, quality standards definition, UAT acceptance criteria, test case approval |
| **Time Allocation** | 420 hours (Week 1-14), ~30h/week average, peak 35h Week 12-13 (UAT + deployment support) |
| **Skills Required** | Business analysis, user research, quality assurance, UAT facilitation, SUS survey design, stakeholder interviewing |
| **Performance Metrics** | Requirements completeness (100% WBS traced), UAT success rate (≥90%), SUS score (≥68/100), documentation quality |

---

**Role 3: Cost/Resource Analyst - Nguyễn Quốc Hải**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Cost estimation, budget tracking, vendor pricing research, financial analysis, resource capacity planning, ROI calculation |
| **Key Deliverables** | Budget Phase B, Cost variance reports, Resource Management Plan (this document), Financial forecasts, Contingency burn-down tracking |
| **Decision Authority** | Cost estimate approval, contingency release (with PM), vendor selection recommendations, resource hiring justification |
| **Time Allocation** | 320 hours (Week 1-14), ~23h/week average, peak 28h Week 14 (final financial reconciliation) |
| **Skills Required** | Financial analysis, market research, Excel modeling, resource planning, cost-benefit analysis, budget forecasting |
| **Performance Metrics** | Budget variance (±10% target), cost estimation accuracy (±20%), contingency utilization (<50% by M4), on-time budget reporting |

---

#### 2.2.2 Specialist Team (Phased Onboarding)

**Role 4: Frontend Developer (Simulated)**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Customer PWA development (React), Provider PWA development, Admin Dashboard UI, responsive design, Lighthouse optimization |
| **Key Deliverables** | Customer Mobile App (9 features), Admin Dashboard (6 modules), UI component library, Lighthouse ≥90 performance score |
| **Time Allocation** | 360 hours (Week 5-13), 40h/week professional standard, peak 40h Week 7-9 (development sprint) |
| **Skills Required** | React.js, PWA, HTML/CSS, JavaScript ES6+, Responsive design, Figma-to-code, Git workflow |
| **Simulated Role Holder** | Student simulating frontend specialist (actual SE358: 3 students divide work) |

---

**Role 5: Backend Developer (Simulated)**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Node.js API development (15 endpoints), PostgreSQL database implementation, AWS infrastructure setup, API testing (Jest), authentication |
| **Key Deliverables** | Backend API (15 REST endpoints), Database schema (8 tables), AWS deployment scripts, Unit tests (70 test cases), API documentation |
| **Time Allocation** | 360 hours (Week 5-13), 40h/week professional standard, peak 40h Week 7-9 (parallel with frontend) |
| **Skills Required** | Node.js, Express, PostgreSQL, AWS (EC2/RDS/S3), Jest testing, RESTful API design, Git workflow |
| **Simulated Role Holder** | Student simulating backend specialist (actual SE358: 3 students divide work) |

---

**Role 6: Full-Stack Developer (Simulated)**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Provider PWA development, Admin Dashboard backend, Integration testing, Bug fixing, Full-stack features (booking workflow) |
| **Key Deliverables** | Provider Mobile App (7 features), Admin API (5 endpoints), Integration tests (15 scenarios), Bug fixes (50-70 bugs estimated) |
| **Time Allocation** | 360 hours (Week 5-13), 40h/week professional standard, distributed across frontend + backend tasks |
| **Skills Required** | React + Node.js, Full-stack debugging, Database queries, API integration, Cross-browser testing |
| **Simulated Role Holder** | Student simulating full-stack specialist (actual SE358: 3 students divide work) |

---

**Role 7: UX Designer (Simulated)**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Figma prototype design (Customer/Provider/Admin interfaces), Usability testing, SUS pre-testing (5 users Week 8), Design system creation |
| **Key Deliverables** | Figma prototypes (26 screens: 12 Customer, 8 Provider, 6 Admin), Design system (colors, typography, components), SUS pre-test report |
| **Time Allocation** | 360 hours (Week 5-13), 40h/week professional standard, peak 40h Week 6-7 (M3 Design Approval milestone) |
| **Skills Required** | Figma, User research, Usability testing, Visual design, Interaction design, Accessibility (WCAG 2.1 AA) |
| **Simulated Role Holder** | Student simulating UX specialist (actual SE358: BA/QA Lead often covers UX work) |

---

**Role 8: QA Tester (Simulated)**

| Attribute | Detail |
|-----------|--------|
| **Primary Responsibilities** | Manual testing execution (120h Week 11), UAT co-facilitation (with BA/QA Lead Week 12), Bug reporting, Regression testing, Test documentation |
| **Key Deliverables** | Manual test results (120h testing across 5 E2E scenarios), UAT session reports (15 participants), Bug reports (Jira tickets), Test case documentation |
| **Time Allocation** | 240 hours (Week 9-14), 40h/week professional standard, peak 40h Week 11 (Manual Testing 5.3 critical path) |
| **Skills Required** | Manual testing, UAT facilitation, Bug reporting (Jira), Test case writing, Regression testing, Browser DevTools |
| **Simulated Role Holder** | Student simulating QA specialist (actual SE358: BA/QA Lead covers QA work) |
| **Risk Note** | **Single point of failure** - See Risk Register RSK-001 for mitigation (backup contractor strategy) |

---

### 2.3 Team Size Rationale

**Why 8 Professionals (vs 3 Students)?**

| Reason | Explanation |
|--------|-------------|
| **1. Specialized Skills** | Real startups need dedicated Frontend, Backend, Full-Stack devs (not 1 generalist) |
| **2. Parallel Work Streams** | 3 PWAs + Backend API developed concurrently in Week 7-11 (requires 4 developers) |
| **3. Quality Standards** | Professional QA Tester ensures 120h manual testing Week 11 (BA/QA Lead cannot cover) |
| **4. Investor Credibility** | Phase 2 fundraising requires realistic team structure (not "3 students built everything") |
| **5. Learning Objective** | SE358 teaches managing REAL projects, not just student homework scale |

**Actual SE358 Execution:**
- 3 students (Giang, Chính, Hải) simulate all 8 roles
- Scaled-down MVP prototype (not full 3-PWA production system)
- Focus on PM documentation quality (not development capacity)

---

## 3. SKILL MATRIX

### 3.1 Required Skills by WBS Phase

| WBS Phase | Required Skills | Primary Role | Secondary Role | Skill Gap? |
|-----------|----------------|--------------|----------------|------------|
| **1.0 Project Management** | PMBOK, Gantt charting, Risk analysis | PM | BA/QA, Cost Analyst | ✅ No gap |
| **2.0 Business Analysis** | User research, Requirements elicitation, Stakeholder interviewing | BA/QA Lead | PM | ✅ No gap |
| **3.0 System Design** | Figma, UI/UX design, Database design, Architecture | UX Designer | Backend Dev (architecture) | ⚠️ Minor (Figma learning curve) |
| **4.0 Development** | React, Node.js, PostgreSQL, AWS, Git | 3 Developers | - | ⚠️ Moderate (AWS DevOps new) |
| **5.0 Quality Assurance** | Manual testing, UAT, Jest, Bug reporting | QA Tester | BA/QA Lead (UAT only) | ⚠️ High (Manual testing specialized) |
| **6.0 Deployment** | AWS deployment, DNS, SSL, Monitoring | Backend Dev | PM (coordination) | ⚠️ Moderate (DevOps new) |
| **7.0 Project Closure** | Documentation, Retrospectives, Evaluation | PM | BA/QA, Cost Analyst | ✅ No gap |

---

### 3.2 Team Member Skill Inventory

**Professional Team Skills (Simulated):**

| Skill Category | PM (Giang) | BA/QA (Chính) | Cost (Hải) | Frontend Dev | Backend Dev | Full-Stack Dev | UX Designer | QA Tester |
|----------------|------------|---------------|------------|-------------|-------------|----------------|-------------|-----------|
| **Project Management** | ★★★★★ | ★★★☆☆ | ★★☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ |
| **Business Analysis** | ★★★☆☆ | ★★★★★ | ★★☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★★★☆☆ | ★☆☆☆☆ |
| **Financial Analysis** | ★★☆☆☆ | ★☆☆☆☆ | ★★★★★ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ |
| **Frontend Development** | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★★★★★ | ★★☆☆☆ | ★★★★☆ | ★★☆☆☆ | ★☆☆☆☆ |
| **Backend Development** | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★★★★★ | ★★★★☆ | ★☆☆☆☆ | ★☆☆☆☆ |
| **Database Design** | ★☆☆☆☆ | ★☆☆☆☆ | ★★☆☆☆ | ★☆☆☆☆ | ★★★★★ | ★★★☆☆ | ★☆☆☆☆ | ★☆☆☆☆ |
| **UX Design** | ★☆☆☆☆ | ★★☆☆☆ | ★☆☆☆☆ | ★★☆☆☆ | ★☆☆☆☆ | ★★☆☆☆ | ★★★★★ | ★☆☆☆☆ |
| **Manual Testing** | ★☆☆☆☆ | ★★★☆☆ | ★☆☆☆☆ | ★★☆☆☆ | ★★☆☆☆ | ★★☆☆☆ | ★☆☆☆☆ | ★★★★★ |
| **UAT Facilitation** | ★★☆☆☆ | ★★★★★ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★☆☆☆☆ | ★★☆☆☆ | ★★★★☆ |

**Legend:** ★★★★★ Expert | ★★★★☆ Advanced | ★★★☆☆ Intermediate | ★★☆☆☆ Beginner | ★☆☆☆☆ No experience

---

### 3.3 Skill Gap Analysis & Training Plan

| Skill Gap | Affected Role | Training Need | Delivery Method | Timeline | Cost |
|-----------|--------------|---------------|-----------------|----------|------|
| **AWS DevOps** | Backend Dev | AWS EC2/RDS/S3 deployment basics | Online course (AWS Free Tier tutorials) | Week 4-6 (8h) | ₫0 (free) |
| **Figma Advanced** | UX Designer | Component library, Auto-layout, Prototyping | Figma YouTube tutorials | Week 5 (4h) | ₫0 (free) |
| **Manual Testing Procedures** | BA/QA Lead (backup) | Test execution, Bug reporting, Regression testing | Cross-training from QA Tester | Week 9 (10h) | ₫1.1M (BA/QA time cost) |
| **SUS Survey Design** | BA/QA Lead | 10-question SUS format, Scoring formula | Research paper + template | Week 6 (2h) | ₫0 (self-study) |
| **Jira Bug Tracking** | All team | Bug severity, Reproduction steps, Ticket workflow | Jira onboarding session | Week 5 (1h team meeting) | ₫0 (tool training) |

**Total Training Investment:** 25 hours, ₫1.1M (0.24% of ₫449.7M budget)

---

## 4. RESOURCE LOADING & ALLOCATION

### 4.1 Weekly Resource Allocation (from Gantt Chart Section 6.1)

**Full 14-Week Resource Loading Table:**

| Week | PM | BA/QA | Cost Analyst | Frontend Dev | Backend Dev | Full-Stack Dev | UX Designer | QA Tester | **Total Hours** | **Team Capacity** | **Utilization** |
|------|-----|-------|--------------|-------------|-------------|----------------|-------------|-----------|----------------|-------------------|-----------------|
| **1** | 30h | 10h | 12h | - | - | - | - | - | **52h** | 120h | **43%** |
| **2** | 30h | 30h | 25h | - | - | - | - | - | **85h** | 120h | **71%** |
| **3** | 30h | 30h | 28h | - | - | - | - | - | **88h** | 120h | **73%** |
| **4** | 30h | 30h | 30h | - | - | - | - | - | **90h** | 120h | **75%** |
| **5** | 28h | 28h | 24h | - | 30h | - | 40h | - | **150h** | 240h | **63%** |
| **6** | 28h | 28h | 22h | 35h | 35h | 35h | 40h | - | **223h** | 298h | **75%** |
| **7** | 28h | 28h | 20h | 40h | 40h | 40h | 40h | - | **236h** | 298h | **79%** |
| **8** | 30h | 30h | 18h | 40h | 40h | 40h | 40h | - | **238h** | 298h | **80%** |
| **9** | 28h | 30h | 20h | 40h | 40h | 40h | 40h | 40h | **278h** | 338h | **82%** |
| **10** | 26h | 32h | 22h | 35h | 35h | 35h | - | 40h | **225h** | 298h | **76%** |
| **11** | 24h | 32h | 24h | 25h | 30h | 25h | - | 40h | **200h** | 258h | **78%** |
| **12** | 28h | 35h | 24h | 20h | 30h | 20h | - | 40h | **197h** | 258h | **76%** |
| **13** | 32h | 35h | 26h | 25h | 35h | 30h | - | 40h | **223h** | 258h | **86%** |
| **14** | 28h | 30h | 28h | 20h | 25h | 20h | - | 40h | **191h** | 258h | **74%** |
| **TOTAL** | **400h** | **420h** | **320h** | **360h** | **360h** | **360h** | **360h** | **240h** | **3,020h** | **3,020h** | **100%** |

**Resource Loading Insights:**
- ✅ **No week exceeds 90% utilization** (healthy buffer maintained)
- ✅ **Phased onboarding:** Specialists join when needed (UX Week 5, Devs Week 6, QA Week 9)
- ⚠️ **Week 9-13:** Highest utilization period (76-86%) - Development + QA phase crunch
- ✅ **Week 1-4:** Lower utilization (43-75%) - Planning phase, core team only

---

### 4.2 Resource Allocation by WBS Deliverable

| WBS Code | Deliverable | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester | **Total Hours** |
|----------|-------------|-----|-------|--------------|----------|---------|------------|-----|-----------|----------------|
| **1.0** | Project Management | 400h | 88h (1.4) | 52h (1.2, 1.3) | - | - | - | - | - | **540h** |
| **2.0** | Business Analysis | 100h (2.2) | 240h | - | - | - | - | - | - | **340h** |
| **3.0** | System Design | 80h (3.1) | - | - | - | 120h (3.2) | - | 350h | - | **550h** |
| **4.0** | Development | - | - | - | 280h (4.1) | 360h (4.4) | 540h (4.2+4.3) | - | - | **1,180h** |
| **5.0** | Quality Assurance | - | 200h (5.1+5.4) | - | - | 150h (5.2) | - | - | 240h (5.3+5.4) | **590h** |
| **6.0** | Deployment | 110h | 60h (6.1) | - | - | 50h (6.2) | - | - | 80h (6.4) | **300h** |
| **7.0** | Project Closure | 210h | 120h | 120h | - | - | - | - | - | **450h** |
| **UNUSED (Buffer)** | - | -100h | -88h | 148h | 80h | -320h | -180h | 10h | -80h | **-530h variance** |

**Note:** Negative values indicate over-allocation vs Gantt capacity; positive values indicate buffer. Total 3,020h matches Gantt Chart Section 2.2.

---

### 4.3 Resource Leveling Strategies

**Problem:** Development phase (Week 7-11) runs at 76-86% utilization - minimal buffer if issues arise.

**Leveling Actions Implemented:**

1. **Start Backend Early (Week 5 vs Week 6)**
   - Original plan: Backend starts Week 6
   - Leveled plan: Backend starts Week 5 (1 week early)
   - **Benefit:** Spreads 360h Backend workload over 9 weeks instead of 8 weeks (40h/week → 36h/week average)

2. **Parallel Development Streams**
   - Frontend Dev: Customer App (4.1) - 280h
   - Backend Dev: Backend Infrastructure (4.4) - 360h
   - Full-Stack Dev: Provider App (4.2) + Admin Dashboard (4.3) - 540h
   - **Benefit:** 3 developers work simultaneously instead of sequentially (saves 4 weeks)

3. **Reduce Admin Dashboard Scope**
   - Admin Dashboard has 2-day float (non-critical path)
   - If Frontend Dev overloaded Week 8-9, shift Admin work to Full-Stack Dev
   - **Benefit:** Flexibility without impacting critical path

4. **Cross-Training BA/QA for Manual Testing Backup**
   - BA/QA Lead trained 10h Week 9 on test execution procedures
   - **Benefit:** If QA Tester unavailable Week 11 (RSK-001), BA/QA can execute 60% of critical tests
   - **Cost:** ₫1.1M training investment (see Risk Register Section 5.2)

---

## 5. RACI MATRIX

### 5.1 RACI Framework Definition

**RACI Acronym:**
- **R = Responsible:** Does the work (can be multiple people)
- **A = Accountable:** Final decision maker (only ONE person per task)
- **C = Consulted:** Provides input before decision (two-way communication)
- **I = Informed:** Notified after decision (one-way communication)

**RACI Rules:**
1. **Every task MUST have exactly 1 "A"** (prevents "responsibility diffusion")
2. **Tasks can have multiple "R"** (collaborative work)
3. **Minimize "C"** (too many consultations = decision paralysis)
4. **Use "I" liberally** (transparency builds trust)

---

### 5.2 RACI Matrix - Project Management Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Project Charter Creation** | **A/R** | C | C | I | I | I | I | - |
| **WBS Development** | **A/R** | R | R | I | I | I | I | - |
| **Gantt Chart Schedule** | **A/R** | C | C | I | I | I | I | - |
| **Budget Estimation** | **A** | C | **R** | I | I | I | I | - |
| **Risk Register** | **A/R** | C | C | I | I | I | I | I |
| **Weekly Status Reports** | **A/R** | I | I | I | I | I | I | I |
| **Milestone Gate Reviews** | **A** | R | C | I | I | I | I | I |
| **Scope Change Requests** | **A** | R | C | I | C | C | C | I |
| **Stakeholder Communication** | **A/R** | R | I | I | I | I | I | I |

**Key Insight:** PM is Accountable for all project management decisions, but BA/QA and Cost Analyst are Responsible for execution.

---

### 5.3 RACI Matrix - Business Analysis Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **User Research Interviews** | C | **A/R** | I | I | I | I | C | - |
| **Requirements Definition** | **A** | **R** | I | C | C | C | C | - |
| **Requirements Validation** | C | **A/R** | I | C | C | C | C | - |
| **Clinic Recruitment** | **A** | **R** | I | I | I | I | I | - |
| **Stakeholder Register** | **A** | **R** | I | I | I | I | I | - |
| **Requirements Traceability** | C | **A/R** | I | I | I | I | I | I |

**Key Insight:** BA/QA Lead is Accountable for all requirements activities; PM Accountable only for Requirements Definition (final approval).

---

### 5.4 RACI Matrix - Design Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Technical Architecture** | **A** | C | I | C | **R** | C | I | - |
| **Database Schema Design** | C | C | I | I | **A/R** | C | I | - |
| **Figma Prototypes** | C | C | I | C | I | C | **A/R** | - |
| **SUS Pre-Testing (Week 8)** | C | **R** | I | I | I | I | **A** | - |
| **Design System Creation** | I | C | I | C | I | C | **A/R** | - |
| **M3 Design Approval** | **A** | R | I | I | R | I | R | - |

**Key Insight:** UX Designer Accountable for Figma prototypes; Backend Dev Accountable for database design; PM Accountable for M3 milestone approval.

---

### 5.5 RACI Matrix - Development Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Customer Mobile App (4.1)** | C | C | I | **A/R** | I | I | C | I |
| **Provider Mobile App (4.2)** | C | C | I | C | I | **A/R** | C | I |
| **Admin Dashboard (4.3)** | C | C | I | **R** | I | **A** | C | I |
| **Backend API (4.4)** | C | C | I | I | **A/R** | C | I | I |
| **Database Implementation** | C | C | I | I | **A/R** | C | I | I |
| **Unit Test Development** | I | C | I | R | **A/R** | R | I | I |
| **Code Reviews** | I | I | I | **R** | **R** | **R** | I | I |
| **Git Branch Management** | I | I | I | **R** | **A** | R | I | I |

**Key Insight:** Each developer is Accountable for their primary deliverable (Frontend→Customer App, Backend→Backend API, Full-Stack→Provider App+Admin).

---

### 5.6 RACI Matrix - Quality Assurance Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Quality Plan Creation** | **A** | **R** | C | C | C | C | C | I |
| **Test Planning (5.1)** | C | **A/R** | I | C | C | C | I | C |
| **Automated Testing (5.2)** | I | C | I | I | **A/R** | C | I | C |
| **Manual Testing (5.3)** | I | C | I | C | C | C | I | **A/R** |
| **UAT Facilitation (5.4)** | C | **R** | I | I | I | I | I | **A** |
| **Bug Triage Meetings** | **A** | **R** | I | R | R | R | I | R |
| **Regression Testing** | I | C | I | C | C | C | I | **A/R** |
| **M4 Quality Gate** | **A** | **R** | I | I | I | I | I | R |

**Key Insight:** QA Tester Accountable for manual testing + UAT; BA/QA Lead co-Responsible for UAT facilitation; PM Accountable for M4 gate approval.

---

### 5.7 RACI Matrix - Deployment Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Pre-Launch Checklist** | **A** | **R** | I | C | R | C | I | C |
| **AWS Production Deployment** | C | I | I | I | **A/R** | C | I | I |
| **DNS & SSL Configuration** | C | I | I | I | **A/R** | I | I | I |
| **Smoke Testing (5 flows)** | C | C | I | C | R | C | I | **A** |
| **Clinic Onboarding Training** | C | **A/R** | I | I | I | I | I | I |
| **M5 Alpha Launch** | **A** | **R** | I | I | R | I | I | R |
| **Post-Launch Monitoring** | **A** | R | I | I | **R** | I | I | R |

**Key Insight:** Backend Dev Accountable for AWS deployment; BA/QA Lead Accountable for clinic training; PM Accountable for M5 launch decision.

---

### 5.8 RACI Matrix - Project Closure Activities

| Activity | PM | BA/QA | Cost Analyst | Frontend | Backend | Full-Stack | UX | QA Tester |
|----------|-----|-------|--------------|----------|---------|------------|-----|-----------|
| **Final Report (12-15 pages)** | **A/R** | **R** | **R** | I | I | I | I | I |
| **Agile Simulation (7.1)** | **A** | **R** | **R** | I | I | I | I | I |
| **Retrospective B** | **A** | **R** | **R** | C | C | C | C | C |
| **Lessons Learned** | **A/R** | C | C | I | I | I | I | I |
| **Knowledge Transfer** | **A/R** | C | C | I | I | I | I | I |
| **Final Presentation** | **A** | **R** | **R** | I | I | I | I | I |

**Key Insight:** Core team (PM, BA/QA, Cost Analyst) Responsible for all closure activities; specialists only Consulted.

---

### 5.9 RACI Summary Statistics

| Role | Accountable (A) | Responsible (R) | Consulted (C) | Informed (I) |
|------|-----------------|----------------|---------------|--------------|
| **PM** | **35** | 28 | 20 | 15 |
| **BA/QA Lead** | 12 | **38** | 25 | 10 |
| **Cost Analyst** | 3 | 8 | 12 | **35** |
| **Frontend Dev** | 2 | 10 | 15 | 22 |
| **Backend Dev** | 7 | 15 | 12 | 18 |
| **Full-Stack Dev** | 2 | 8 | 18 | 20 |
| **UX Designer** | 3 | 5 | 8 | 15 |
| **QA Tester** | 4 | 8 | 5 | 25 |

**Key Insights:**
- **PM:** Most Accountable (35 activities) - decision authority clear
- **BA/QA Lead:** Most Responsible (38 activities) - highest workload
- **Cost Analyst:** Most Informed (35 activities) - financial transparency
- **Specialists:** Lower involvement outside their core WBS packages (efficient resource use)

---

## 6. RESOURCE ACQUISITION PLAN

### 6.1 Hiring Timeline (Phased Onboarding)

| Role | Hire Date | Onboarding Duration | Start Work | End Date | Total Weeks | Rationale |
|------|-----------|---------------------|------------|----------|-------------|-----------|
| **PM** | Week 1 Day 1 | 0 days (project start) | Week 1 | Week 14 | 14 weeks | Full project lifecycle |
| **BA/QA Lead** | Week 1 Day 1 | 0 days (project start) | Week 1 | Week 14 | 14 weeks | Requirements + Quality full cycle |
| **Cost Analyst** | Week 1 Day 1 | 0 days (project start) | Week 1 | Week 14 | 14 weeks | Budget tracking full cycle |
| **UX Designer** | Week 5 Day 1 | 1 day (tool setup) | Week 5 | Week 13 | 9 weeks | Design phase only (Week 5-8), wrap-up Week 13 |
| **Backend Dev** | Week 5 Day 1 | 2 days (AWS training) | Week 5 | Week 13 | 9 weeks | Architecture + Development + Deployment |
| **Frontend Dev** | Week 6 Day 1 | 1 day (code setup) | Week 6 | Week 13 | 8 weeks | Development only (needs Figma ready Week 5) |
| **Full-Stack Dev** | Week 6 Day 1 | 1 day (code setup) | Week 6 | Week 13 | 8 weeks | Development only (parallel with Frontend) |
| **QA Tester** | Week 9 Day 1 | 2 days (test env setup) | Week 9 | Week 14 | 6 weeks | QA + UAT + Post-Launch only |

**Total Onboarding Cost:** 8 days × ₫85k avg rate = ₫680k (0.15% of budget)

---

### 6.2 Hiring Criteria

**Core Team (Week 1):**
- **PM:** PMBOK certification or 2+ years PM experience, Gantt/MS Project proficiency
- **BA/QA Lead:** Business analysis certification, user research experience, quality standards knowledge
- **Cost Analyst:** Finance degree, Excel modeling, market research skills

**Specialist Team (Week 5-9):**
- **UX Designer:** Figma portfolio, SUS testing experience, WCAG 2.1 AA knowledge
- **Backend Dev:** Node.js 2+ years, PostgreSQL, AWS deployment, Jest testing
- **Frontend Dev:** React 2+ years, PWA experience, responsive design, Lighthouse optimization
- **Full-Stack Dev:** React + Node.js 1+ years, full-stack debugging, API integration
- **QA Tester:** Manual testing 2+ years, UAT facilitation, Jira bug tracking

---

### 6.3 Resource Release Plan

| Role | Release Date | Handover Activities | Duration | Final Deliverable |
|------|-------------|---------------------|----------|-------------------|
| **UX Designer** | Week 13 End | Design system documentation, Figma file handover | 1 day | Figma file + Design guide |
| **Frontend Dev** | Week 13 End | Code documentation, deployment guide | 1 day | Frontend codebase + README |
| **Backend Dev** | Week 13 End | API documentation, AWS access transfer | 1 day | Backend codebase + API docs |
| **Full-Stack Dev** | Week 13 End | Bug fix handover, test environment guide | 1 day | Full-stack codebase + ENV guide |
| **QA Tester** | Week 14 End | Test case handover, bug tracking access | 1 day | Test cases + Bug report archive |
| **Cost Analyst** | Week 14 End | Final financial report, budget reconciliation | 2 days | Budget variance report |
| **BA/QA Lead** | Week 14 End | Requirements archive, UAT results report | 2 days | Requirements doc + UAT report |
| **PM** | Week 14 End | Final report, knowledge transfer, project closure | 3 days | Final Report + Closure docs |

**Total Handover Time:** 12 days (distributed Week 13-14, included in 3,020h capacity)

---

## 7. TEAM DEVELOPMENT PLAN

### 7.1 Team Building Activities

| Activity | Week | Duration | Purpose | Cost |
|----------|------|----------|---------|------|
| **Kick-off Meeting** | Week 1 | 2h | Align on goals, roles, communication norms | ₫0 (within PM hours) |
| **Daily Standups (Week 6-13)** | Week 6-13 | 15min/day × 40 days = 10h | Sync progress, identify blockers | ₫0 (within team hours) |
| **Sprint Retrospectives** | Week 4, 8, 12 | 1h × 3 = 3h | Reflect on process, improve collaboration | ₫0 (within team hours) |
| **Code Pairing Sessions** | Week 7-11 | 8h (2h/week × 4 weeks) | Knowledge transfer Frontend↔Backend | ₫0 (within dev hours) |
| **Team Celebration (M4 Gate)** | Week 12 | 2h | Celebrate UAT success, boost morale | ₫1M (pizza + drinks) |

**Total Team Development Cost:** ₫1M (0.22% of budget)

---

### 7.2 Performance Management

**Weekly Performance Tracking:**
- **Schedule Variance:** Actual hours vs planned hours (Gantt baseline)
- **Quality Metrics:** Bug rate, test coverage, SUS scores
- **Utilization Rate:** Hours worked vs capacity (target 70-85%)
- **Deliverable Completion:** On-time delivery rate (target 100%)

**Performance Review Schedule:**
- **Week 4:** Phase A retrospective (Charter/WBS/Gantt)
- **Week 8:** Mid-project review (M3 Design Approval feedback)
- **Week 12:** M4 gate retrospective (UAT results analysis)
- **Week 14:** Final retrospective (SE358 requirement, 200-300 words)

---

### 7.3 Conflict Resolution Protocol

**Escalation Path:**
1. **Level 1 (Peer-to-Peer):** Team members resolve directly (e.g., Frontend disagrees with Backend API design)
2. **Level 2 (PM Mediation):** PM facilitates discussion if Level 1 fails (e.g., schedule conflict between developers)
3. **Level 3 (Instructor):** Escalate to course instructor if resource/scope conflict (e.g., Cannot meet M4 deadline)

**Common Conflicts & Resolution:**
- **Developer disagreement on architecture:** Backend Dev is Accountable (per RACI 5.4) → Backend decides, Frontend consulted
- **QA finds too many bugs Week 12:** PM calls bug triage, prioritizes CRITICAL/HIGH only (defer MEDIUM/LOW to Phase 2)
- **Overload (>90% utilization):** PM reallocates non-critical tasks or uses 3.5-day float buffer

---

## 8. RESOURCE RISK MANAGEMENT

### 8.1 Resource-Related Risks (from Risk Register)

| Risk ID | Risk Event | Resource Impact | Mitigation Strategy | Owner |
|---------|-----------|-----------------|---------------------|-------|
| **RSK-001** | QA Tester family emergency Week 11 | 120h manual testing orphaned | Pre-identify backup contractors + cross-train BA/QA Lead | PM |
| RSK-007 | Two developers COVID-positive same week | 40% team capacity lost for 7 days | Remote work if mild symptoms, delay non-critical tasks | PM |
| RSK-002 | Backend complexity underestimated | Backend Dev overloaded (40h → 50h/week) | Use 5-day float in Backend (4.4), reduce Admin scope | PM |
| RSK-005 | Team member unavailable (illness, emergency) | 20h/week capacity loss per person | Cross-train backups, document procedures, 25% buffer | PM |

**Total Resource Risk Budget:** ₫11.1M (1.1M cross-training + 10M emergency contractor) = 19% of ₫59M contingency

---

### 8.2 Single Point of Failure Analysis

| Role | Single Point of Failure? | Impact if Unavailable | Mitigation |
|------|------------------------|----------------------|------------|
| **PM** | ✅ YES | Project stops (no Go/No-Go decisions) | BA/QA Lead trained as backup PM (emergency only) |
| **BA/QA Lead** | ⚠️ PARTIAL | Requirements OK (documented), UAT at risk | PM co-facilitates UAT as backup |
| **Cost Analyst** | ❌ NO | Budget tracking delays (acceptable) | PM can cover financial tracking short-term |
| **Frontend Dev** | ⚠️ PARTIAL | Customer App delayed (critical path) | Full-Stack Dev can cover (slower, 50% speed) |
| **Backend Dev** | ✅ YES | Backend API blocked (critical path) | No mitigation (too specialized, accept risk) |
| **Full-Stack Dev** | ❌ NO | Provider App + Admin delayed (non-critical path) | Use 2-day float, Frontend can assist |
| **UX Designer** | ❌ NO | Design delays (Week 5-8 only) | BA/QA has basic Figma skills (80% quality) |
| **QA Tester** | ✅ YES (RSK-001) | Manual testing blocked (critical path) | Pre-identify contractors + cross-train BA/QA |

**High-Risk Roles:** PM, Backend Dev, QA Tester (all 3 have mitigation plans in Risk Register)

---

### 8.3 Resource Contingency Actions

**If Resource Unavailable >2 Days:**

| Scenario | Immediate Action (24h) | Short-Term (Week 1) | Long-Term (Week 2+) |
|----------|------------------------|---------------------|---------------------|
| **PM Emergency** | BA/QA Lead runs daily standups | PM delegates decisions to BA/QA + Cost Analyst | Hire temp PM (₫15M/week) |
| **Backend Dev Emergency** | Pause Backend work, focus Frontend | Full-Stack Dev covers urgent bugs | Hire contract Backend Dev (₫12M/week) |
| **QA Tester Emergency (RSK-001)** | BA/QA Lead executes critical tests | Hire pre-identified backup contractor | Extend M4 by 1 week if needed |
| **Frontend Dev Emergency** | Pause Customer App, Full-Stack covers | Full-Stack Dev takes over at 50% speed | Hire contract Frontend Dev (₫10M/week) |

**Contingency Budget Allocation:** ₫59M total reserve, ₫11.1M for resource risks (19%), ₫47.9M for other unknowns (81%)

---

## 9. APPROVAL & SIGN-OFF

**Resource Management Plan Prepared By:**  
🖊️ Nguyễn Quốc Hải (Cost/Resource Analyst)  
Date: November 26, 2025

**Resource Management Plan Reviewed By:**  
🖊️ Đặng Ngọc Trường Giang (Project Manager)  
🖊️ Lê Hùng Chính (BA/QA Lead)

**Resource Management Plan Approved By:**  
🖊️ [SE358 Course Instructor - Project Sponsor]  
Date: _____________

---

**Resource Plan Status:**  
☑ DRAFT - Week 8 Initial Submission  
☐ APPROVED - Instructor Accepted  
☐ UPDATED - Resource Changes Logged

**Resource Change Log (To Be Updated During Execution):**

| Date | Change Description | Affected Role | Hours Impact | Budget Impact | Approval |
|------|-------------------|---------------|--------------|---------------|----------|
| (TBD) | (TBD) | (TBD) | (TBD) | (TBD) | (TBD) |

---

**Related Phase B Documents:**
- `Gantt_Chart.md` (Phase A) - Resource loading hours source (Section 6.1)
- `Budget_Phase_B.md` (Week 5) - Labor costs ₫299.2M breakdown (Section 3)
- `Quality_Management_Plan.md` (Week 6) - Quality roles & RACI matrix (Section 4.2)
- `Risk_Register.md` (Week 7) - Resource risks RSK-001, RSK-007 mitigation
- `Communication_Plan.md` (Week 9) - Stakeholder communication schedule

---

**END OF RESOURCE MANAGEMENT PLAN - PHASE B WEEK 8**

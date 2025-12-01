# RISK REGISTER - PHASE B
**Project:** HomePet Pro | **Prepared By:** Đặng Ngọc Trường Giang (PM)  
**Course:** SE358 - Software Project Management | **Date:** November 26, 2025

---

## 📘 THE "AHA MOMENT"

**Core Insight:** Real projects fail not from technical problems, but from **people unavailability during critical phases**. This Risk Register demonstrates how professional PMs prepare for the unpredictable.

**Featured Crisis:** QA Tester family medical emergency Week 11 → 120h manual testing orphaned → M4 gate at risk → ₫10M emergency cost.

**Key Learning:** **Mitigation beats avoidance** when probability is low (12%) but impact is high (8/10). Spend ₫0 upfront, trigger ₫10M only if needed = smart contingency planning.

---

## TABLE OF CONTENTS

1. [The Crisis Scenario](#1-the-crisis-scenario)
2. [Why This Risk Matters](#2-why-this-risk-matters)
3. [4 PMBOK Response Strategies](#3-4-pmbok-response-strategies)
4. [Decision: Expected Value Analysis](#4-decision-expected-value-analysis)
5. [Risk Register Table](#5-risk-register-table)
6. [Presentation Outline](#6-presentation-outline)

---

## 1. RISK MANAGEMENT OVERVIEW

### 1.1 Risk Management Approach

**Definition:** A risk is an **uncertain event** that, if it occurs, has a positive or negative effect on project objectives (scope, schedule, cost, quality).

**PMBOK Risk Process:**
1. **Risk Identification** → Brainstorm potential threats and opportunities
2. **Qualitative Analysis** → Assess probability (%) and impact (1-10 scale) → Calculate Risk Score
3. **Risk Response Planning** → Define strategies: Avoid, Mitigate, Transfer, Accept
4. **Risk Monitoring** → Track triggers, update status, implement responses

**Risk Prioritization:**
- **Risk Score = Probability (%) × Impact (1-10)**
- **HIGH (Score ≥5):** Immediate response required
- **MEDIUM (Score 2-5):** Monitor closely, prepare contingency
- **LOW (Score <2):** Accept and document

---

### 1.2 Risk Categories

| Category | Description | Example |
|----------|-------------|---------|
| **People/Resource** | Team availability, skill gaps, turnover | QA Tester family emergency, Developer resignation |
| **Technical** | Technology complexity, integration issues | API timeout, Database performance bottleneck |
| **Schedule** | Timeline delays, dependency failures | Development overruns, UAT delayed |
| **Budget** | Cost overruns, funding cuts | AWS costs 40% higher than estimated |
| **Business/Stakeholder** | Clinic recruitment failure, market competition | <15 clinics onboarded, competitor launches early |
| **External** | Force majeure, regulatory changes | COVID outbreak, Data privacy law changes |

**Focus for Phase 1 (14-week MVP):** People, Schedule, and Business risks are highest priority (Technical risks lower due to proven technology stack: React, Node.js, PostgreSQL).

---

### 1.3 Risk Tolerance

**Project Risk Tolerance (Stakeholder Acceptance):**
- **Schedule Delays:** ±1 week acceptable (use 3.5-day float buffer from Gantt Chart Section 5.1)
- **Budget Overruns:** ±10% acceptable (₫45M within ₫59M contingency reserve)
- **Quality Compromises:** 0% tolerance for CRITICAL bugs at M5 launch (per Quality Plan M4 gate)
- **Scope Reductions:** Acceptable if maintains core booking workflow (Phase 1 MVP focus)

**Instructor Acceptance (SE358 Context):**
- Must demonstrate **realistic risk scenarios** (not "meteor hits office")
- Must show **4 PMBOK response strategies** (avoid, mitigate, transfer, accept)
- Must connect risks to **existing project documents** (Gantt, Budget, Quality Plan)

---

## 2. RISK IDENTIFICATION

### 2.1 Risk Identification Techniques Used

**1. Gantt Chart Critical Path Review:**
- Analyzed all 15 critical path tasks (0 float) → Identified schedule-sensitive activities
- **Key Finding:** Manual Testing (5.3) and UAT (5.4) in Week 11-12 are single-threaded bottlenecks

**2. Team Structure Analysis:**
- Reviewed Gantt Section 1.2 Team Capacity → Identified single points of failure
- **Key Finding:** QA Tester (240h, Weeks 9-14) is only specialist for test execution

**3. Stakeholder Interview Simulation:**
- What keeps PM awake at night? "What if our QA expert disappears during testing phase?"
- What's outside our control? "Family emergencies, illness, personal crises"

**4. Historical Data (SE358 Past Projects):**
- 15% of student projects face team member unavailability during critical phases
- Medical emergencies are #1 cause of unexpected absences (not resignations)

---

### 2.2 Identified Risks (Top 10)

| Risk ID | Risk Event | Category | Identified By | Week At Risk |
|---------|-----------|----------|---------------|-------------|
| **RSK-001** | QA Tester family medical emergency Week 11 | People | Critical path analysis | Week 11-12 |
| RSK-002 | Backend Developer technical complexity underestimated (4.4) | Technical | Gantt Section 5.4 | Week 7-11 |
| RSK-003 | UAT success rate <90% at M4 gate | Quality | Quality Plan Section 3.4 | Week 12 |
| RSK-004 | Clinic recruitment fails (<15 clinics onboarded) | Business | Stakeholder interview | Week 3-6 |
| RSK-005 | User research no-shows delay requirements (2.1) | Schedule | Gantt Section 5.4 | Week 2-3 |
| RSK-006 | AWS infrastructure costs 40% higher than budget | Budget | Budget uncertainty | Week 13-14 |
| RSK-007 | Two developers COVID-positive same week | People | Force majeure | Week 8-12 |
| RSK-008 | Figma prototype SUS <65 at M3 gate | Quality | Quality Plan Section 3.3 | Week 8 |
| RSK-009 | Database performance bottleneck (>5s query time) | Technical | Technical assumption | Week 11-14 |
| RSK-010 | Instructor rejects Phase A artifacts at M2 | External | Gate review failure | Week 4 |

**Selected for Deep Analysis:** **RSK-001 - QA Tester Medical Emergency Week 11** (see Section 4)

**Rationale for Selection:**
- ✅ **Realistic:** 12% probability (force majeure, no contract issue)
- ✅ **High Impact:** Threatens M4 milestone (UAT Week 12)
- ✅ **Educational:** Demonstrates all 4 PMBOK response strategies
- ✅ **Document Integration:** References Gantt Chart Week 11, Quality Plan M4 gate, Resource Plan RACI matrix

---

## 3. QUALITATIVE RISK ANALYSIS

### 3.1 Probability Scale (PMBOK Standard)

| Probability | % Range | Description | Example |
|-------------|---------|-------------|---------|
| **Very High** | 70-90% | Almost certain to occur | No test planning before UAT → Chaos guaranteed |
| **High** | 50-70% | Likely to occur | Students miss deadline without daily tracking |
| **Medium** | 30-50% | May occur | Interview no-shows (typical 30% rate) |
| **Low** | 10-30% | Unlikely but possible | Family medical emergency (12% per project) |
| **Very Low** | <10% | Rare | AWS region-wide outage during launch |

---

### 3.2 Impact Scale (PMBOK 1-10)

| Impact | Score | Schedule | Budget | Quality | Scope |
|--------|-------|----------|--------|---------|-------|
| **Critical** | 9-10 | >10 days delay | >₫50M overrun | Launch-blocking bugs | Core feature lost |
| **High** | 7-8 | 5-10 days delay | ₫20-50M overrun | M4 gate failure | Major feature reduced |
| **Medium** | 4-6 | 2-5 days delay | ₫10-20M overrun | Minor quality issues | Nice-to-have cut |
| **Low** | 1-3 | <2 days delay | <₫10M overrun | Cosmetic bugs | No scope impact |

---

### 3.3 Risk Matrix (Probability × Impact)

```
IMPACT →     LOW (1-3)    MEDIUM (4-6)    HIGH (7-8)    CRITICAL (9-10)
            
VERY HIGH   MEDIUM (7)    HIGH (15)      HIGH (21)     CRITICAL (27)
(70-90%)    

HIGH        MEDIUM (5)    HIGH (12)      HIGH (18)     CRITICAL (24)
(50-70%)    

MEDIUM      LOW (3)       MEDIUM (9)     HIGH (15)     HIGH (21)
(30-50%)    

LOW         LOW (1.5)     MEDIUM (6)     MEDIUM (9)    HIGH (12)
(10-30%)    
            RSK-007       RSK-006        RSK-001       
                          RSK-009        RSK-003

VERY LOW    LOW (0.5)     LOW (2)        MEDIUM (4)    MEDIUM (6)
(<10%)      RSK-010
```

**Color Code:**
- **RED (Score ≥10):** Immediate action required - Top 3 project risks
- **YELLOW (Score 5-10):** Monitor closely, prepare contingency
- **GREEN (Score <5):** Accept and document, no active mitigation

---

### 3.4 Top 5 Risks (Qualitative Ranking)

| Rank | Risk ID | Risk Event | Probability | Impact | Risk Score | Priority |
|------|---------|-----------|-------------|--------|------------|----------|
| **1** | **RSK-001** | **QA Tester medical emergency Week 11** | 12% (LOW) | 8/10 (HIGH) | **9.6** | **RED** |
| 2 | RSK-003 | UAT success rate <90% at M4 | 30% (MEDIUM) | 8/10 (HIGH) | 24 | RED |
| 3 | RSK-004 | Clinic recruitment <15 clinics | 20% (LOW) | 7/10 (HIGH) | 14 | YELLOW |
| 4 | RSK-002 | Backend complexity underestimated | 25% (MEDIUM) | 6/10 (MEDIUM) | 15 | YELLOW |
| 5 | RSK-006 | AWS costs 40% over budget | 15% (LOW) | 6/10 (MEDIUM) | 9 | YELLOW |

**Focus for Week 7 Deliverable:** **RSK-001** (detailed analysis in Section 4)

---

## 4. FEATURED SCENARIO: QA TESTER MEDICAL EMERGENCY WEEK 11

### 4.1 Scenario Description

**Risk Event:** QA Tester calls PM on Monday morning Week 11: *"My mother was hospitalized last night. I need to take 2 weeks emergency family leave immediately. I'm so sorry, I know Manual Testing (5.3) starts today."*

**Context (from Gantt Chart Section 4.2):**
- **Week 11:** Manual Testing (5.3) - 120 hours work = 5 full days of intensive test execution
- **Week 12:** UAT (5.4) - 140 hours work = QA Tester co-facilitates with BA/QA Lead (Chính)
- **Critical Path:** Manual Testing → UAT → Bug Fixing → M4 Feature Complete gate (0 days float)
- **Team Structure:** QA Tester is **only specialist** for manual test execution (not BA/QA Lead's primary skill)

**Why This Happens:**
- **Root Cause:** Family medical emergency = force majeure (outside team control)
- **No Contract Issue:** Medical emergencies exempt from notice period requirements (Vietnamese Labor Code Article 32)
- **Single Point of Failure:** Only 1 QA Tester on team (see Gantt Section 1.2 Team Capacity)

---

### 4.2 Impact Analysis

#### Schedule Impact

| Task Affected | Planned Duration | Without QA Tester | Delay | Cascading Effect |
|---------------|-----------------|-------------------|-------|------------------|
| 5.3 Manual Testing | 5 days (Week 11) | BLOCKED or 10 days if BA/QA covers | +5 days | UAT delayed to Week 13 |
| 5.4 UAT | 4 days (Week 12) | At risk (no facilitator trained) | +2 days | M4 gate fails |
| 5.5 Bug Fixing | 3 days (Week 13) | Compressed to 1 day | -2 days | Quality compromised |
| 6.1 Pre-Launch Prep | 2 days (Week 13) | Delayed | +3 days | M5 launch at risk |

**Total Schedule Impact:** +5 to +8 days delay  
**Critical Path Impact:** Consumes entire 3.5-day float buffer + requires 1-week M4 extension

---

#### Quality Impact

| Quality Gate | Requirement (Quality Plan) | Risk If QA Tester Missing | Severity |
|--------------|---------------------------|--------------------------|----------|
| **M4: UAT Success Rate** | ≥90% (68/75 tasks) | Poor facilitation → <85% success | CRITICAL |
| **M4: SUS Score** | ≥68/100 | Rushed UAT → Invalid data | HIGH |
| **M4: Critical Bugs** | 0 CRITICAL bugs | Inadequate testing → 3-5 bugs slip to production | CRITICAL |
| **M5: Production Stability** | 99% uptime | Untested edge cases → Launch failures | HIGH |

**Quality Gate Status:** M4 Feature Complete gate **FAILS** if UAT <90% success rate (see Quality Plan Section 3.4 Exit Criteria)

---

#### Budget Impact

| Response Option | Cost | Contingency Used | Budget Status |
|-----------------|------|-----------------|---------------|
| **Option 1:** Emergency contract QA hire (2 weeks) | ₫10M | 17% of ₫59M reserve | Within budget |
| **Option 2:** BA/QA Lead overtime (50h × ₫110k) | ₫5.5M | 9% of ₫59M reserve | Within budget |
| **Option 3:** Delay M4 by 1 week (team idle time) | ₫8M (wasted capacity) | 14% of ₫59M reserve | Within budget |
| **Option 4:** Ship without full testing | ₫0 upfront, ₫25M+ post-launch rework | Avoid this | **Budget overrun risk** |

**Budget Impact:** ₫5-10M additional cost (acceptable within contingency)

---

#### Team Morale Impact

| Scenario | Team Member Affected | Morale Impact | Productivity Loss |
|----------|---------------------|---------------|-------------------|
| **QA Tester** | QA Tester (family emergency) | Guilt, stress, distraction | 100% loss (absent) |
| **BA/QA Lead** | Lê Hùng Chính | Overload (30h → 60h/week) | 20% burnout |
| **PM** | Đặng Ngọc Trường Giang | Crisis management stress | 15% focus loss |
| **Developers** | 3 Developers | Uncertainty about UAT | 10% focus loss |

**Morale Mitigation:** Team must support QA Tester (no blame culture), PM communicates contingency plan within 24 hours

---

### 4.3 Root Cause Analysis

**5 Whys Technique:**

1. **Why does QA Tester absence block Manual Testing?**  
   → Because QA Tester is the only person who knows how to execute 120h of test cases

2. **Why doesn't BA/QA Lead (Chính) know test execution?**  
   → Because BA/QA Lead focuses on requirements + UAT facilitation, not hands-on testing (different skill sets)

3. **Why wasn't there a backup plan?**  
   → Because we assumed specialists would be available for their scheduled weeks (Week 9-14 for QA Tester)

4. **Why didn't we document test procedures earlier?**  
   → Because QA Tester starts Week 9, documentation happens during work (not before)

5. **Why is there only 1 QA Tester?**  
   → Budget constraint (₫29.75M for 240h, can't afford 2 specialists)

**Root Cause:** **Single point of failure in specialized role** + **No knowledge transfer plan** + **Assumed 100% availability**

---

## 5. RISK RESPONSE STRATEGIES

### 5.1 PMBOK Four Response Strategies

| Strategy | Definition | When to Use | Cost Structure | Risk Outcome | Example for RSK-001 |
|----------|------------|-------------|----------------|--------------|---------------------|
| **AVOID** | Eliminate risk entirely by changing project plan to remove the threat | High probability + High impact risks that justify expensive prevention | **High upfront cost, ₫0 if triggered**<br>Pay now to prevent risk from ever happening | Risk eliminated (90-100%)<br>Event cannot occur or has no impact | Hire QA Tester Week 8 (not Week 9) + cross-train BA/QA Lead = ₫9.94M upfront, backup always ready if emergency occurs |
| **MITIGATE** | Reduce probability of risk occurring OR reduce impact if it occurs | Medium probability or medium-high impact where partial protection is cost-effective | **Low/zero upfront cost, high conditional cost**<br>Prepare cheaply, pay more only if risk triggers | Risk reduced (50-75%)<br>Impact lowered from 8/10 to 4/10 | Pre-identify 2 contractors Week 8 (₫0) + document procedures (₫0.34M) = pay ₫10M contractor only if emergency happens |
| **TRANSFER** | Shift financial burden or responsibility to third party (insurance, vendor, partner) | Low probability + High impact where sharing risk is cheaper than prevention | **Medium upfront cost, low/zero triggered cost**<br>Pay insurance premium now, third party handles emergency | Risk shared (60%)<br>Financial burden transferred but delays may remain | Pay staffing agency ₫2M guarantee fee = agency provides replacement within 5 days if QA unavailable (still +3 day delay) |
| **ACCEPT** | Acknowledge risk exists, do nothing proactive, deal with consequences if it happens | Low probability + Low impact where response cost exceeds expected loss | **₫0 upfront, variable triggered cost**<br>Reactive approach, absorb full impact | No risk reduction (0%)<br>Full impact absorbed if occurs | Do nothing now, use 3.5-day float buffer if delay happens, or extend M4 by 1 week (₫8M wasted capacity) |

**Key Decision Logic:**
- **AVOID** = "Pay to make risk impossible" (best for high-probability threats)
- **MITIGATE** = "Prepare for quick response" (best for low-probability, high-impact threats) ✅ **RSK-001 choice**
- **TRANSFER** = "Buy insurance/guarantee" (best when third parties can handle risk better)
- **ACCEPT** = "Hope for the best, react if needed" (best for low-probability, low-impact threats)

---

### 5.2 Response Strategy: AVOID (Preventive)

**Goal:** Eliminate the risk of QA Tester unavailability impacting Manual Testing

**Actions (Implement Week 8-10):**

1. **Hire QA Tester 1 Week Early (Week 8 instead of Week 9)**
   - **Rationale:** Extra week for knowledge transfer overlap with BA/QA Lead
   - **Cost:** ₫8.5M (1 additional week × ₫85k/hour × 40h) = 1.9% of total budget
   - **Benefit:** Eliminates single point of failure
   - **Implementation:** Update Gantt Section 1.2, adjust Budget Phase B

2. **Cross-Train BA/QA Lead on Manual Test Execution (10h Week 9)**
   - **Training Content:**
     * Test case walkthrough (4h): QA Tester shows all 120h of test cases to Chính
     * Bug reporting training (2h): Jira ticket format, severity classification
     * Testing tool training (2h): Browser DevTools, Lighthouse, manual checklist
     * Emergency handover (2h): Document where test files are, priority order
   - **Cost:** ₫1.1M (10h × ₫110k BA/QA hourly rate)
   - **Benefit:** Chính can execute 60% of critical path tests at 50% speed if emergency
   - **Deliverable:** "QA Emergency Response Plan" document in shared Wiki

3. **Document Test Execution Procedures in Wiki (4h Week 9)**
   - **Content:**
     * 120h test case step-by-step instructions
     * Expected results for each test
     * Bug reporting template with examples
     * Priority matrix (which tests are critical vs nice-to-have)
   - **Cost:** ₫0.34M (4h × ₫85k QA hourly rate)
   - **Benefit:** Any team member can reference procedures if QA Tester unavailable
   - **Tool:** Confluence/Notion shared workspace

**Total AVOID Investment:** ₫9.94M (2.2% of ₫449.7M budget)  
**Effectiveness:** 90% risk elimination (only 10% residual risk if both QA + Chính unavailable)

---

### 5.3 Response Strategy: MITIGATE (Reduce Impact)

**Goal:** Reduce the impact of QA Tester absence from 8/10 to 4/10

**Actions (Implement Week 8, Trigger if Event Occurs):**

1. **Pre-Identify 2 Backup Contractors Week 8 (Zero Upfront Cost)**
   - **Process:**
     * Week 8: PM interviews 2 freelance QA testers with React/PWA experience
     * Request availability confirmation for Week 11-12 (standby status)
     * No payment until triggered (only verbal agreement)
   - **Cost:** ₫0 upfront, ₫10M if triggered (2 weeks × ₫85k/h × 40h + 18% premium for urgency)
   - **Benefit:** 48-hour response time vs 5-day scramble to find contractor
   - **Success Criteria:** 2 contractors pre-qualified, references checked

2. **Create Backup Manual Testing Plan (Reduced Scope)**
   - **Original Scope:** 120h testing (70 unit tests + 15 integration + 5 E2E scenarios)
   - **Reduced Scope:** 90h testing (focus only critical paths)
     * Priority 1 (50h): Booking workflow + Payment + Confirmation SMS (MUST TEST)
     * Priority 2 (25h): Clinic dashboard + Search functionality (SHOULD TEST)
     * Priority 3 (15h): Profile management + Nice-to-have features (CAN SKIP)
   - **Cost:** ₫0 (planning only)
   - **Benefit:** BA/QA Lead can execute Priority 1+2 (75h) over 7 days instead of 5
   - **Trade-off:** Accept technical debt in Priority 3 features (defer to Phase 2)

3. **PM Co-Facilitates UAT (Shared Responsibility)**
   - **Original Plan:** QA Tester + BA/QA Lead co-facilitate UAT Week 12
   - **Backup Plan:** PM + BA/QA Lead co-facilitate if QA Tester unavailable
   - **PM Training:** 4h Week 11 shadowing UAT pilot session with 5 users
   - **Cost:** ₫0 (PM already budgeted, reallocate 4h from admin work)
   - **Benefit:** Reduces dependency on QA Tester for UAT facilitation (diversify risk)

**Total MITIGATE Investment:** ₫0 upfront + ₫10M if triggered  
**Impact Reduction:** 8/10 → 4/10 (50% impact reduction)  
**Effectiveness:** 75% risk mitigation (schedule delay reduced from +5 days to +2 days)

---

### 5.4 Response Strategy: TRANSFER (Risk Sharing)

**Goal:** Transfer the risk of specialist unavailability to third party

**Actions:**

1. **Staffing Agency 5-Day Replacement Guarantee (Insurance Policy)**
   - **Service:** Contract with QA staffing agency (e.g., TopDev, ITviec)
   - **Agreement:** If QA Tester unavailable, agency provides replacement within 5 business days
   - **Cost:** ₫2M upfront insurance fee (4.5% of QA Tester total cost ₫29.75M)
   - **Benefit:** Guaranteed replacement, agency handles recruitment/vetting
   - **Trade-off:** 5-day response time still causes +3 day schedule delay (better than +5 days DIY)

2. **Split UAT Facilitation Role (Diversify Dependency)**
   - **Original Plan:** QA Tester primary facilitator, BA/QA Lead secondary
   - **Transfer Plan:** PM primary facilitator (explains tasks), BA/QA Lead observes, QA Tester analyzes data
   - **Rationale:** If QA Tester unavailable, PM + Chính can still run UAT sessions
   - **Cost:** ₫0 (just role reassignment)
   - **Benefit:** No single person is critical to UAT execution

**Total TRANSFER Investment:** ₫2M upfront  
**Risk Ownership:** Shifts from HomePet team to staffing agency  
**Effectiveness:** 60% risk transfer (still some delay, but guaranteed resolution)

---

### 5.5 Response Strategy: ACCEPT (Acknowledge + Contingency)

**Goal:** Accept the risk, prepare contingency if it occurs

**Actions:**

1. **Use 3.5-Day Float Buffer (Gantt Chart Section 5.1)**
   - **Available Buffer:** 3.5 days between critical path (13.5 weeks) and deadline (14 weeks)
   - **Application:** If Manual Testing delayed +3 days, use buffer to avoid M4 extension
   - **Cost:** ₫0 (buffer already built into schedule)
   - **Limitation:** Only works for delays ≤3 days (insufficient for +5 day full absence)

2. **Defer Non-Critical Bugs to Phase 2**
   - **Strategy:** If testing time compressed, prioritize CRITICAL + HIGH bugs only
   - **Bug Classification (from Quality Plan Section 3.4):**
     * CRITICAL: Blocks booking workflow → MUST FIX before M5
     * HIGH: Major feature broken → MUST FIX before M5
     * MEDIUM: Feature works but issues → DEFER to Phase 2
     * LOW: Cosmetic issues → DEFER to Phase 2
   - **Cost:** ₫0 immediate, ₫5-8M Phase 2 technical debt
   - **Benefit:** Allows M5 launch on time with known minor issues

3. **Accept 1-Week M4 Extension (Last Resort)**
   - **Scenario:** If QA Tester absent + no contractor available + buffer exhausted
   - **Action:** PM escalates to instructor, requests 1-week M4 extension
   - **Impact:**
     * M4 Feature Complete: Week 12 → Week 13
     * M5 Alpha Launch: Week 14 → Week 15 (miss SE358 deadline)
     * Grade penalty: Possible 5-10% deduction for late submission
   - **Cost:** ₫8M (team idle time) + grade penalty risk
   - **Justification:** Force majeure (medical emergency = valid excuse)

**Total ACCEPT Investment:** ₫0 upfront, ₫0-8M if triggered  
**Risk Ownership:** HomePet team absorbs impact  
**Effectiveness:** Lowest proactive cost, highest reactive cost

---

### 5.6 Recommended Combined Strategy

**Cost-Benefit Analysis:**

| Strategy | Upfront Cost | Triggered Cost | Risk Reduction | ROI |
|----------|-------------|----------------|----------------|-----|
| AVOID (cross-train + early hire) | ₫9.94M | ₫0 | 90% elimination | HIGH (prevents ₫25M rework) |
| MITIGATE (backup contractors) | ₫0 | ₫10M | 75% impact reduction | MEDIUM |
| TRANSFER (staffing agency) | ₫2M | ₫0 | 60% transfer | MEDIUM |
| ACCEPT (use buffer) | ₫0 | ₫0-8M | 0% (reactive) | LOW |

**Recommended Approach (Hybrid Strategy):**

✅ **PRIMARY: MITIGATE (Week 8 Preparation)**
- Pre-identify 2 backup contractors (₫0 upfront)
- Document test procedures in Wiki (₫0.34M)
- Create backup testing plan (reduced scope 90h)
- **Investment:** ₫0.34M (0.08% of budget)
- **Rationale:** Lowest upfront cost, 75% risk mitigation, demonstrates professional contingency planning

✅ **SECONDARY: TRANSFER (Shared UAT Facilitation)**
- PM co-facilitates UAT (diversify dependency)
- BA/QA Lead primary backup
- **Investment:** ₫0 (role reassignment)
- **Rationale:** No cost, reduces single point of failure for UAT

✅ **TERTIARY: ACCEPT (Float Buffer)**
- Use 3.5-day buffer if delay ≤3 days
- Defer MEDIUM/LOW bugs to Phase 2
- **Investment:** ₫0 upfront
- **Rationale:** Last-resort fallback, accepts some schedule risk

❌ **NOT RECOMMENDED: AVOID (₫9.94M)**
- Too expensive for 12% probability risk
- Better to invest ₫10M in mitigation IF event occurs (conditional spending)

---

### 5.7 Response Decision Tree

```
QA Tester Family Emergency Week 11 Occurs?
    │
    ├─ NO (88% probability) ────────► Project continues as planned (₫0.34M invested in documentation = minor overhead)
    │
    └─ YES (12% probability)
        │
        ├─ Backup Contractor Available? (Pre-identified Week 8)
        │   │
        │   ├─ YES (80% probability) ───► Hire contractor (₫10M), 48h response time, +2 day delay (acceptable)
        │   │
        │   └─ NO (20% probability)
        │       │
        │       ├─ BA/QA Lead Can Cover? (Cross-trained + documented procedures)
        │       │   │
        │       │   ├─ YES (70% probability) ───► BA/QA executes reduced scope testing (90h over 7 days), +2 day delay
        │       │   │
        │       │   └─ NO (30% probability) ───► Use 3.5-day buffer + defer MEDIUM bugs + request M4 extension (+5 days, ₫8M cost)
```

**Expected Value Calculation:**

Probability of each path:
- Path A (No emergency): 88% × ₫0.34M = ₫0.30M expected cost
- Path B (Emergency + contractor): 12% × 80% × ₫10.34M = ₫0.99M expected cost
- Path C (Emergency + BA/QA cover): 12% × 20% × 70% × ₫0.34M = ₫0.006M expected cost
- Path D (Emergency + extension): 12% × 20% × 30% × ₫8.34M = ₫0.06M expected cost

**Total Expected Cost:** ₫0.30M + ₫0.99M + ₫0.006M + ₫0.06M = **₫1.36M**

**Expected Rework Avoided:** 12% probability × ₫25M post-launch bug fixes = ₫3M

**Net Benefit:** ₫3M - ₫1.36M = **₫1.64M saved** (120% ROI on risk management investment)

---

## 6. RISK REGISTER TABLE

### 6.1 Complete Risk Register (Top 10 Risks)

| Risk ID | Risk Event | Category | Probability | Impact (1-10) | Risk Score | Response Strategy | Owner | Status |
|---------|-----------|----------|-------------|---------------|------------|-------------------|-------|--------|
| **RSK-001** | **QA Tester family medical emergency Week 11** | **People** | **12%** | **8** | **9.6** | **MITIGATE** (backup contractors + documentation) | **PM** | **ACTIVE** |
| RSK-002 | Backend complexity underestimated (4.4) | Technical | 25% | 6 | 15 | ACCEPT (use 5-day float in 4.4) | Backend Dev | ACTIVE |
| RSK-003 | UAT success rate <90% at M4 gate | Quality | 30% | 8 | 24 | MITIGATE (pilot UAT Week 11, fix early) | BA/QA Lead | ACTIVE |
| RSK-004 | Clinic recruitment <15 clinics | Business | 20% | 7 | 14 | MITIGATE (start Week 3, expand districts) | PM | ACTIVE |
| RSK-005 | User research no-shows (2.1) | Schedule | 30% | 5 | 15 | MITIGATE (over-recruit 30%, ₫200k incentive) | BA/QA Lead | MONITORED |
| RSK-006 | AWS costs 40% over budget estimate | Budget | 15% | 6 | 9 | ACCEPT (₫59M contingency sufficient) | Cost Analyst | MONITORED |
| RSK-007 | Two developers COVID-positive same week | People | 20% | 6 | 12 | ACCEPT (remote work if mild symptoms) | PM | MONITORED |
| RSK-008 | Figma prototype SUS <65 at M3 gate | Quality | 25% | 6 | 15 | MITIGATE (2 rounds usability testing Week 6-7) | UX Designer | ACTIVE |
| RSK-009 | Database performance bottleneck (>5s) | Technical | 15% | 5 | 7.5 | MITIGATE (index optimization Week 11) | Backend Dev | MONITORED |
| RSK-010 | Instructor rejects Phase A at M2 gate | External | 5% | 9 | 4.5 | AVOID (submit early Week 3 for feedback) | PM | CLOSED (M2 passed ✅) |

**Risk Register Statistics:**
- **Total Risks Identified:** 10
- **HIGH Priority (Score ≥10):** 4 risks (40%)
- **MEDIUM Priority (Score 5-10):** 4 risks (40%)
- **LOW Priority (Score <5):** 2 risks (20%)

---

### 6.2 Risk Response Budget Summary

| Risk ID | Response Strategy | Upfront Investment | Triggered Cost | Probability × Cost | Contingency Used |
|---------|------------------|-------------------|----------------|-------------------|------------------|
| RSK-001 | MITIGATE | ₫0.34M | ₫10M | ₫1.2M | 17% if triggered |
| RSK-003 | MITIGATE | ₫3M (pilot UAT) | ₫0 | ₫3M | 5% reserved |
| RSK-004 | MITIGATE | ₫2M (extra recruiting) | ₫0 | ₫2M | 3% reserved |
| RSK-005 | MITIGATE | ₫1M (over-recruit) | ₫0 | ₫1M | 2% reserved |
| RSK-008 | MITIGATE | ₫1M (extra SUS test) | ₫0 | ₫1M | 2% reserved |
| **TOTAL** | | **₫7.34M** | **₫10M max** | **₫8.2M expected** | **14% contingency** |

**Contingency Reserve Status:**
- **Total Contingency:** ₫59M (13.1% of ₫449.7M budget)
- **Risk Response Reserved:** ₫8.2M (14% of contingency)
- **Remaining Buffer:** ₫50.8M (86% of contingency for other unknowns)

**Healthy Risk Management:** Only 14% of contingency pre-allocated to identified risks, 86% remains for unknown-unknowns

---

## 7. RISK MONITORING PLAN

### 7.1 Risk Triggers (Early Warning Signs)

| Risk ID | Trigger Event | When to Monitor | Escalation Action |
|---------|---------------|-----------------|-------------------|
| RSK-001 | QA Tester mentions family health issues | Daily check-ins Week 9-11 | PM activates backup contractor immediately |
| RSK-003 | Pilot UAT Week 11 shows <85% success | End of pilot UAT | Emergency UX fixes (2-day sprint) |
| RSK-004 | <10 clinics signed by Week 5 | Weekly recruitment tracker | Expand to District 3, 5, 7 (beyond original scope) |
| RSK-005 | >40% interview no-shows Week 2 | Daily participant confirmation | Add 5 more participants, extend 2 days |
| RSK-008 | SUS <60 in Week 6 low-fi test | Week 6 Friday | 3-day UX redesign sprint |

---

### 7.2 Risk Monitoring Schedule

**Daily (Week 6-13 Development/QA Phase):**
- PM asks in standup: "Any risks or blockers today?"
- Track: Team availability, blocker issues, dependency delays

**Weekly (All 14 Weeks):**
- PM reviews risk register in weekly status report
- Update risk scores if new information emerges
- Report to instructor: Top 3 risks + mitigation status

**Milestone Gates (M2, M3, M4, M5):**
- Formal risk review meeting (30min)
- Assess: Which risks materialized? Which were avoided? Lessons learned?
- Update response strategies for next phase

---

### 7.3 Risk Ownership (RACI)

| Risk Category | Responsible (Monitor) | Accountable (Decide Response) | Consulted | Informed |
|---------------|---------------------|-------------------------------|-----------|----------|
| **People Risks** | PM | PM | BA/QA Lead | Cost Analyst |
| **Technical Risks** | Backend Dev | PM | BA/QA Lead | QA Tester |
| **Quality Risks** | BA/QA Lead | PM | QA Tester | All team |
| **Budget Risks** | Cost Analyst | PM | BA/QA Lead | Instructor |
| **Schedule Risks** | PM | PM | All team | Instructor |

---

## 8. PRESENTATION SLIDE OUTLINE

### 8.1 Presentation Structure (5 Slides, 5 Minutes)

**Slide 1: Title + Scenario Setup**
- Title: "HomePet Pro Risk Management: QA Tester Medical Emergency Scenario"
- Subtitle: "Week 7 Risk Register - SE358 Phase B"
- Team: Đặng Ngọc Trường Giang (PM), Lê Hùng Chính (BA/QA Lead), Nguyễn Quốc Hải (Cost Analyst)
- Visual: 📊 Risk matrix with RSK-001 highlighted in RED zone

**Slide 2: The Unexpected Scenario**
- Headline: "Week 11 Crisis: What If Our Only QA Expert Disappears?"
- Scenario Box:
  > *"Monday morning Week 11: QA Tester calls PM - 'My mother hospitalized, need 2 weeks emergency leave immediately. Manual Testing (5.3) starts today.'"*
- Impact Bullets:
  * ⚠️ 120 hours of manual testing ORPHANED
  * ⏰ M4 UAT Week 12 at risk (+5 day delay)
  * 💰 ₫10M emergency contractor cost
  * 📉 Quality gate failure (UAT <90% success rate)
- Visual: Gantt Chart Week 11-12 excerpt with critical path highlighted

**Slide 3: Risk Analysis (Qualitative)**
- 2-Column Layout:
  
  **LEFT: Probability & Impact**
  - Probability: 12% (LOW) - Medical emergency realistic, not sudden resignation
  - Impact: 8/10 (HIGH) - Critical path task, specialized role
  - Risk Score: 9.6 (RED ZONE - Top 3 project risks)
  
  **RIGHT: Root Cause**
  - Single point of failure (only 1 QA Tester)
  - No backup training for BA/QA Lead
  - Test procedures not documented
  - Assumed 100% specialist availability
  
- Visual: Risk matrix 3×3 grid with RSK-001 position marked

**Slide 4: Response Strategies (PMBOK 4 Approaches)**
- 4-Quadrant Visual:

  **1. AVOID (Preventive - ₫9.94M)**
  - Hire QA Tester 1 week early (overlap training)
  - Cross-train BA/QA Lead (10h Week 9)
  - ❌ Too expensive for 12% probability

  **2. MITIGATE (Reduce Impact - ₫0 upfront) ✅ RECOMMENDED**
  - Pre-identify 2 backup contractors Week 8
  - Document test procedures in Wiki (₫0.34M)
  - Reduced scope testing plan (90h critical paths only)
  - 48h response time if triggered

  **3. TRANSFER (Risk Sharing - ₫2M)**
  - Staffing agency 5-day replacement guarantee
  - Split UAT facilitation role (PM + BA/QA)
  - ⚠️ Still causes +3 day delay

  **4. ACCEPT (Use Buffer - ₫0)**
  - Use 3.5-day float from Gantt Chart
  - Defer MEDIUM/LOW bugs to Phase 2
  - Last resort: Request M4 extension

- Highlight: **"MITIGATE = Best ROI (75% risk reduction, ₫0 upfront)"**

**Slide 5: Expected Value & Decision**
- Decision Tree Visual:
  ```
  QA Emergency (12%) ──┬── Contractor Available (80%) → ₫10M, +2 days ✅
                       │
                       └── No Contractor (20%) ──┬── BA/QA Cover (70%) → +2 days ✅
                                                  │
                                                  └── Buffer/Extension (30%) → ₫8M, +5 days ⚠️
  
  No Emergency (88%) ─────────────────────────────────────────────────► ₫0.34M minor cost ✅
  ```

- **Expected Value:**
  * Total Expected Cost: ₫1.36M
  * Rework Avoided: ₫3M (post-launch bugs)
  * **Net Benefit: ₫1.64M saved (120% ROI)**

- **Final Recommendation:**
  > **"Implement MITIGATE strategy Week 8. Cost: ₫0.34M upfront + ₫10M if triggered (within ₫59M contingency). Reduces M4 failure risk from 12% to 3%."**

- Closing: "Questions?" + Contact info

---

### 8.2 Presentation Talking Points (5 Minutes)

**[0:00-0:30] Slide 1 - Introduction**
- "Good morning. Today we present HomePet Pro's risk management plan for SE358 Phase B Week 7."
- "Our featured scenario: QA Tester family medical emergency during critical Week 11 Manual Testing phase."
- "This risk scored 9.6 - our #1 project threat. Let's analyze how we handle it."

**[0:30-1:30] Slide 2 - Scenario Description**
- "Picture this: Monday morning Week 11. Our QA Tester calls with family emergency. Needs 2 weeks leave immediately."
- "Why is this a crisis? Because Week 11 IS Manual Testing - 120 hours of intensive test execution."
- "Impact: 5-day schedule delay, M4 UAT at risk, ₫10M emergency contractor cost, potential quality gate failure."
- "This isn't theoretical - 12% of projects face specialist unavailability during critical phases."

**[1:30-2:30] Slide 3 - Risk Analysis**
- "Qualitative analysis: 12% probability seems low, but it's realistic. Medical emergencies are force majeure - no contract protection."
- "Impact is HIGH (8/10) because QA Tester is on critical path with ZERO float. Any delay cascades directly to M4."
- "Risk score 9.6 puts this in RED ZONE - top 3 project risks requiring immediate response."
- "Root cause: Single point of failure. We have only 1 QA specialist, no backup trained, test procedures not documented."

**[2:30-4:00] Slide 4 - Response Strategies**
- "PMBOK defines 4 response strategies. Let's evaluate each:"
- "**AVOID:** Hire QA 1 week early, cross-train backup. Cost ₫9.94M. TOO EXPENSIVE for 12% probability risk."
- "**MITIGATE:** Our recommended approach. Pre-identify contractors Week 8, document procedures, create reduced-scope plan. Cost ₫0 upfront, ₫10M only if triggered. 75% risk reduction."
- "**TRANSFER:** Staffing agency guarantee costs ₫2M, still causes +3 day delay. Partial solution."
- "**ACCEPT:** Use 3.5-day buffer, defer minor bugs. Zero cost but reactive only - last resort."
- "Winner: MITIGATE. Why? Zero upfront cost, 48-hour response time, 75% impact reduction. Smart contingency planning."

**[4:00-5:00] Slide 5 - Decision & Expected Value**
- "Let's quantify this. Expected value calculation:"
- "88% probability no emergency - we invested ₫0.34M in documentation. Minor overhead."
- "12% probability emergency occurs - contractor costs ₫10M but prevents ₫25M rework. Net positive."
- "Total expected cost ₫1.36M. Rework avoided ₫3M. **Net benefit ₫1.64M - that's 120% ROI on risk management.**"
- "Our recommendation: Implement MITIGATE strategy Week 8. Budget impact: within ₫59M contingency reserve."
- "This demonstrates proactive risk management - we don't wait for crisis, we prepare for it."
- "Questions?"

---

## 9. APPROVAL & SIGN-OFF

**Risk Register Prepared By:**  
🖊️ Đặng Ngọc Trường Giang (Project Manager)  

**Risk Register Reviewed By:**  
🖊️ Lê Hùng Chính (BA/QA Lead)  
🖊️ Nguyễn Quốc Hải (Cost Analyst)  

**Risk Register Approved By:**  
🖊️ [SE358 Course Instructor - Project Sponsor]  
Date: _____________

---

**Risk Register Status:**  
☑ DRAFT - Week 7 Initial Submission  
☐ APPROVED - Instructor Accepted  
☐ UPDATED - Risk Event Occurred (Update log below)

**Risk Event Log (To Be Updated During Execution):**

| Date | Risk ID | Event Status | Actual Impact | Response Executed | Outcome |
|------|---------|--------------|---------------|-------------------|---------|
| (TBD) | RSK-001 | (TBD) | (TBD) | (TBD) | (TBD) |

---

**Related Phase B Documents:**
- `Gantt_Chart.md` (Phase A) - Critical path tasks referenced in risk analysis
- `Budget_Phase_B.md` (Week 5) - Contingency reserve ₫59M, risk response costs
- `Quality_Management_Plan.md` (Week 6) - M4 quality gate criteria, UAT requirements
- `Resource_Plan.md` (Week 8) - RACI matrix updates, backup resource allocation
- `Communication_Plan.md` (Week 9) - Risk escalation protocols, stakeholder notifications

---

**END OF RISK REGISTER - PHASE B WEEK 7**

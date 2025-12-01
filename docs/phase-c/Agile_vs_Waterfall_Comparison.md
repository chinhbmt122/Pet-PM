# AGILE VS WATERFALL COMPARISON - Schedule Management

**Management Area:** Schedule Management  
**Project Context:** HomePet Pro Phase 1 MVP (14 weeks, 3-person team simulating 7-role professional team)  
**Comparison Focus:** How Waterfall (Phase A-B) and Agile (Phase C Sprint) approaches differ in planning, executing, and adapting project schedules

---

## 1. IMPLEMENTATION METHODS

### WATERFALL SCHEDULE MANAGEMENT (Phase A-B Experience)

**Tools Used:**
- **Gantt Chart** (Week 4) - 13.5-week timeline with 15 milestones (M1-M5 gates)
- **Critical Path Method (CPM)** - 15 tasks with zero slack identified
- **Baseline Freeze** - Schedule locked Week 2 after Charter approval

**Key Characteristics:**

| Aspect | Waterfall Implementation |
|--------|--------------------------|
| **Planning Approach** | Upfront, comprehensive (all 23 WBS packages estimated Week 3) |
| **Task Dependencies** | Sequential phases with some parallel work: Requirements → Design → Development (with parallel Automated Testing Week 8-10) → Manual Testing/UAT → Deployment |
| **Schedule Visibility** | Gantt Chart shows entire 14-week timeline at project start |
| **Change Management** | Formal change control: scope changes require Charter amendment + stakeholder approval |
| **Progress Tracking** | Weekly status reports comparing actual vs baseline (Friday submissions to instructor) |
| **Milestone Gates** | Fixed quality checkpoints (M2 Design Approval Week 6, M3 Dev Complete Week 10, M4 UAT Week 12) |

**Example from HomePet Pro:**
- **WBS 4.1 (Customer App Development):** Estimated 280 hours, scheduled Week 8-10 (3 weeks fixed)
- **Parallel Work:** Backend (4.4) + Frontend Apps (4.1-4.3) run concurrently Week 7-10, Automated Testing (5.2) overlaps Week 8-10 with development
- **Sequential Constraint:** All development (4.1-4.4) blocked until UI/UX Design (3.3) completes Week 7 M3 gate (need Figma wireframes), Manual Testing (5.3) waits until Week 11
- **Adjustment:** When UX testing revealed booking flow issues Week 5, no schedule flexibility—changes deferred to Phase 2 to maintain M3 Dev Complete Week 10 milestone

---

### AGILE SCHEDULE MANAGEMENT (Phase C Sprint Experience)

**Tools Used:**
- **Sprint Backlog** (Week 10) - 1-week iteration with 7 PBIs (37 story points)
- **Daily Scrum** - 15-minute standups tracking yesterday/today/blockers
- **Burndown Chart** - Real-time story point completion tracking

**Key Characteristics:**

| Aspect | Agile Implementation |
|--------|----------------------|
| **Planning Approach** | Iterative, short-term (1-week Sprint planning, not 14-week upfront) |
| **Task Dependencies** | Flexible ordering: Product Owner reprioritizes daily based on blockers |
| **Schedule Visibility** | Only current Sprint visible (7 PBIs), future work in Product Backlog (unscheduled) |
| **Change Management** | Lightweight adaptation: Product Owner descopes mid-Sprint without formal approval |
| **Progress Tracking** | Daily Scrum updates, burndown chart refreshed every morning |
| **Milestone Gates** | Sprint Review/Retro every 5 days, no multi-week gates |

**Example from HomePet Pro:**
- **PBI-05 (Real-time Tracking):** Estimated 5 story points (2 days)
- **Dependencies:** Requires PBI-04 (Booking) complete first
- **Adjustment:** When WebSocket limitation discovered Day 3, Product Owner immediately descoped to HTTP polling (lower quality) to meet Sprint Goal—no change control bureaucracy

---

## 2. COMPARISON TABLE

| Dimension | Waterfall (Phase A-B) | Agile (Phase C Sprint) | HomePet Pro Example |
|-----------|----------------------|------------------------|---------------------|
| **Planning Horizon** | 13.5 weeks (entire project) | 1 week (single sprint) | **Waterfall:** Gantt Chart shows Customer App Week 8-10 planned in Week 4. **Agile:** Sprint Backlog shows only Week 10 PBIs, Week 11+ undefined. |
| **Estimation Method** | Bottom-up hours (3,020h total) | Relative story points (37pts Sprint 1) | **Waterfall:** WBS 4.1 = 280h based on developer productivity (35h/week). **Agile:** PBI-04 = 8pts based on team comparison (simpler than PBI-02's 8pts search). |
| **Schedule Flexibility** | Low (baseline frozen Week 2) | High (daily reprioritization) | **Waterfall:** M2 Design gate Week 6 delayed would cascade M3/M4/M5. **Agile:** PBI-05 descoped Day 3 without impacting Sprint Goal. |
| **Dependency Management** | Predecessors/successors defined upfront | Emergence-based, resolved in Daily Scrum | **Waterfall:** All Development (4.1-4.4) blocked until M3 Design Approval Week 7 (need Figma wireframes + DB schema), then run parallel Week 7-10. **Agile:** Giang/Hải coordinated booking API Day 2 (discovered dependency, resolved same day). |
| **Risk Response** | Proactive mitigation (Risk Register Week 7) | Reactive adaptation (blocker removal) | **Waterfall:** RSK-001 QA backup planned ₫24M contingency Week 7. **Agile:** Google Maps API blocker Day 1 → Chính used mock data workaround (no budget impact). |
| **Stakeholder Updates** | Weekly status reports (Friday) | Sprint Review (every 5 days) | **Waterfall:** Instructor receives written report every Friday. **Agile:** Sprint Review Day 5 demo (PBI-01→PBI-04 live demo, not document). |
| **Change Cost** | High (Charter amendment, stakeholder approval, re-baseline Gantt) | Low (Product Owner decision in <1 day) | **Waterfall:** Adding vaccination reminders Week 5 requires Charter v5, WBS update, Gantt re-baseline. **Agile:** Adding vaccination PBI = Product Owner adds to next sprint backlog (5-minute decision). |
| **Schedule Predictability** | High for delivery date, low for feature completeness | Low for delivery date, high for feature completeness | **Waterfall:** Committed to M5 Launch Week 14 (predictable), but deferred 12 features to Phase 2 (incomplete). **Agile:** Delivered 34/37 story points (92% predictable), but PBI-05 incomplete (tracking quality compromised). |

---

## 3. PROS & CONS ANALYSIS

### WATERFALL SCHEDULE PROS ✅

1. **Clear Investor Milestones**
   - M2 Design Approval (Week 6) gave instructor checkpoint to validate UX before coding
   - 20 clinic partners could plan onboarding around M5 Launch Week 14 (6-week advance notice)
   - Budget release tied to milestones (₫59M contingency not released until M3 Dev Complete)

2. **Predictable Long-Term Timeline**
   - Gantt Chart showed all 3 team members' workload Week 1-14 (no scheduling conflicts)
   - Critical path visibility prevented resource overload (caught Dev 3 bottleneck Week 8-10 in planning)
   - SE358 submission deadlines aligned perfectly (Phase A Week 4, Phase B Week 9, Phase C Week 12)

3. **Comprehensive Risk Planning**
   - Risk Register Week 7 proactively identified RSK-001 QA Tester conflict (12% probability)
   - Contingency reserve (₫59M = 15%) built into budget based on critical path analysis
   - Cross-training plan started Week 6 (before Week 11 QA need), not reactive scramble

### WATERFALL SCHEDULE CONS ❌

1. **Inflexible to Feedback**
   - UX testing Week 5 revealed booking flow confusion, but changes deferred to Phase 2 (M2 gate already passed)
   - Clinic interviews Week 3-6 suggested pet vaccination reminders, but adding to WBS requires Charter amendment (2-week approval process)
   - Automated testing Week 8-10 catches technical bugs, but usability feedback delayed until Manual Testing Week 11 (3 weeks after dev starts)—too late for major UX changes

2. **Long Feedback Loops**
   - Automated testing runs parallel Week 8-10 (unit/integration tests), but user-facing feedback delayed until Manual Testing Week 11—3 weeks after design finalized Week 7
   - If Week 11 manual testing revealed critical UX flaws, too late to fix without delaying M5 Launch Week 14 (automated tests don't catch usability issues)
   - Weekly status reports too slow—Chính's Quality Plan issue Week 7 not visible to Giang until Friday report (3-day delay vs Daily Scrum 15-minute visibility)

3. **Sunk Cost Pressure**
   - 280 hours committed to Customer App Week 8-10 creates pressure to deliver original scope even if features low-value
   - M3 Dev Complete gate Week 10 "approved" features that UAT Week 12 rated mediocre (SUS 3.8/5)—Waterfall disincentivizes mid-course quality improvements after development phase ends

---

### AGILE SCHEDULE PROS ✅

1. **Rapid Adaptation**
   - WebSocket limitation discovered Day 3 → Product Owner descoped PBI-05 same day (vs 2-week Waterfall change control)
   - Google Maps API delay Day 1 → Chính used mock data workaround (vs Waterfall baseline breach)
   - Pair programming PBI-04 accelerated delivery (Agile self-organizing team vs Waterfall fixed RACI assignments)

2. **Early Risk Detection**
   - Daily Scrum surfaced blockers within 24h (Maps API Day 1, WebSocket Day 3) vs Waterfall weekly reports (3-7 day delay)
   - Burndown chart showed velocity mismatch Day 2 (8pts/day vs 7.4pts needed), enabling Day 3 descoping decision
   - Failed UAT on PBI-05 Day 4 prevented "complete" status (vs Waterfall M3 gate approval, UAT deferred to Week 12)

3. **Sustainable Pace**
   - No "crunch time" Week 10—team maintained 40h/week (vs Waterfall Phase B Week 9 crunch: 650-line documents)
   - Sprint Retrospective identified overcommitment (37pts) → Next sprint reduced to 30pts (vs Waterfall no mechanism to adjust velocity mid-project)
   - Product Owner empowered to descope without PM approval (vs Waterfall PM gatekeeper bottleneck)

### AGILE SCHEDULE CONS ❌

1. **No Long-Term Predictability**
   - Sprint 1 delivered 34/37 points (92%) but no visibility if Week 11-14 features achievable
   - Clinic partners cannot plan onboarding around "Sprint 3 maybe launches" (vs Waterfall M5 Week 14 commitment)
   - SE358 Phase D deadline Week 14 at risk—no Gantt showing if Final Report feasible (vs Waterfall WBS 7.2 allocated 40h Week 13-14)

2. **Dependency Chaos**
   - PBI-04 (Booking) required PBI-01 (Auth) complete first—discovered mid-sprint, not planned upfront
   - Hải's PBI-06 (Job Dashboard) blocked Day 1-2 waiting for Giang's booking API (vs Waterfall Gantt predecessors prevent this)
   - No critical path analysis—team doesn't know if PBI-05 tracking delay cascades to other features

3. **Over-Descoping Risk**
   - Product Owner descoped PBI-05 to meet Sprint Goal, but HTTP polling failed UAT quality standards
   - "Velocity-driven delivery" prioritizes story points over business value (34pts delivered, but tracking feature incomplete = marketplace unusable)
   - No M2 Design gate equivalent—could've built wrong features fast (vs Waterfall instructor checkpoint Week 6)

---

## 4. SUITABILITY ANALYSIS FOR HOMEPET PRO

### Recommendation: **HYBRID APPROACH**

**Rationale:**  
HomePet Pro has competing needs that pure Waterfall or Agile cannot satisfy:

| Stakeholder Need | Best Model | Why |
|------------------|------------|-----|
| **Instructor Milestones (M1-M5)** | Waterfall | SE358 grading requires Phase A/B/C/D submissions Week 4/9/12/14—predictable dates mandatory |
| **Clinic Onboarding Coordination** | Waterfall | 20 clinics need 2-week advance notice for training, license verification—cannot adapt to sprint uncertainty |
| **Customer App Feature Development** | Agile | User feedback (booking flow, search UX) requires rapid iteration—Waterfall 3-week design cycles too slow |
| **Budget Control** | Waterfall | ₫449.7M fixed budget, ₫59M contingency requires upfront planning—Agile velocity variance risks overrun |
| **Risk Management** | Hybrid | Proactive mitigation (RSK-001 QA backup) + reactive adaptation (WebSocket blocker workaround) |

---

### Hybrid Implementation for HomePet Pro

**Phase-Level (Waterfall):**
- **Milestone Gates:** Keep M1-M5 for instructor/clinic checkpoints (M2 Design Week 6, M5 Launch Week 14)
- **Budget Baseline:** Bottom-up estimation (3,020h, ₫449.7M) locked at project start
- **Critical Path:** Use Gantt to identify dependencies (Design must complete before Dev)

**Feature-Level (Agile):**
- **1-Week Sprints:** Break Customer App (280h) into 3 sprints (Week 8, 9, 10) with Sprint Review/Retro each Friday
- **Daily Scrums:** 15-minute standups during Development phase (Week 8-10) to surface blockers early
- **Product Backlog:** Maintain prioritized feature list (23 WBS packages → 50+ PBIs) allowing reprioritization within milestone constraints

**Example Week 8 (Sprint 1 - Customer App Development):**
- **Waterfall:** M3 Dev Complete gate Week 10 end → All Customer App features must finish before Manual Testing Week 11 starts
- **Agile:** Sprint 1 starts Monday with PBIs: "Authentication", "Search UI", "Booking Form" → Team can reorder PBIs daily based on blockers, but must deliver by Friday Sprint Review (partial testing allowed mid-development)

**Risk Strategy:**
- **Proactive (Waterfall):** Identify RSK-001 QA backup Week 7, allocate ₫24M contingency
- **Reactive (Agile):** If QA Tester actually unavailable Week 11 Sprint 7, Scrum Master (Giang) reassigns PBIs to BA/QA Lead (Chính) same day

---

## 5. LESSONS LEARNED

### What HomePet Pro Learned from Waterfall (Phase A-B):
1. **Gantt Chart critical path analysis prevented resource overload** (caught Dev 3 bottleneck Week 8-10 in planning, not execution)
2. **Parallel automated testing (Week 8-10) caught technical bugs early** (unit/integration tests during development, not waiting until Week 11)
3. **Milestone gates provided clear stakeholder checkpoints** (M2 Design Approval gave instructor confidence before ₫299.2M dev labor investment)
4. **BUT: Manual testing delayed until Week 11** (usability feedback 3 weeks after dev starts—too late for major UX changes)
5. **BUT: 650-line documents over-engineered** (spent 40% time on polish vs 60% PM work—Retrospective B critique)

### What HomePet Pro Learned from Agile (Phase C Sprint):
1. **Daily Scrums surfaced blockers 5x faster than weekly reports** (Google Maps API Day 1 vs typical Friday status report delay)
2. **Mid-sprint descoping maintained sustainable pace** (no Week 10 crunch vs Phase B Week 9 documentation marathon)
3. **BUT: No long-term predictability** (Sprint 1 delivered 92% but cannot forecast Week 11-14 feasibility without Gantt)

### Hybrid Recommendation:
- **Use Waterfall for "skeleton":** Milestones (M1-M5), critical path, budget baseline, risk register
- **Use Agile for "muscles":** Feature development (sprints), daily coordination, quality adaptation
- **Balance predictability with flexibility:** Commit launch date to clinics (M5 Week 14 Waterfall) but iterate features within sprints (Agile PBI reprioritization)

---

**End of Agile vs Waterfall Comparison**

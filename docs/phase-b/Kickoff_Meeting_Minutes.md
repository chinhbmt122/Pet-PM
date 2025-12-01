# KICK-OFF MEETING MINUTES
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Meeting Type:** Project Kick-off Meeting  
**Time:** 2:00 PM - 4:00 PM (2 hours)  
**Location:** Virtual Meeting (Zoom)  
**Facilitator:** Đặng Ngọc Trường Giang (Project Manager)  
**Prepared By:** Lê Hùng Chính (BA/QA Lead)  
**Course:** SE358 - Software Project Management  

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
These minutes document the simulated kick-off meeting per SE358 Week 9 requirement: "simulate kick-off meeting; record minutes (video not required)." The kick-off meeting formally transitions from planning (Weeks 1-4) to execution (Weeks 5-9), ensuring all team members understand project objectives, scope, schedule, roles, and communication protocols.

**Kick-off Meeting Purpose:**
- **Alignment:** Ensure all team members share common understanding of project goals, scope boundaries, and success criteria
- **Commitment:** Secure team agreement on schedule, budget, quality standards, and risk response plans
- **Communication:** Establish communication channels, meeting cadence, escalation protocols
- **Relationship Building:** Foster team cohesion and stakeholder engagement from project start

**Academic vs Professional Context:**  
While this simulates a 7-person professional team kick-off, actual SE358 execution involves 3 students (Giang, Chính, Hải). The meeting format demonstrates professional documentation standards expected in real startup environments.

---

## ATTENDEES

### Core Team (7 Members - Simulated Professional Team)

| Name | Role | Attendance | Contact |
|------|------|-----------|---------|
| Đặng Ngọc Trường Giang | Project Manager | ✅ Present | giang.dang@homepet.vn |
| Lê Hùng Chính | BA/QA Lead | ✅ Present | chinh.le@homepet.vn |
| Nguyễn Quốc Hải | Cost/Resource Analyst | ✅ Present | hai.nguyen@homepet.vn |
| [Dev 1] | Full-Stack Developer | ✅ Present | dev1@homepet.vn |
| [Dev 2] | Full-Stack Developer | ✅ Present | dev2@homepet.vn |
| [Dev 3] | Full-Stack Developer | ✅ Present | dev3@homepet.vn |
| [UX Designer] | UX/UI Designer | ✅ Present | ux@homepet.vn |

### Key Stakeholders (Observers)

| Name | Organization | Attendance | Role |
|------|--------------|-----------|------|
| Dr. [Instructor Name] | UIT SE358 Course | ✅ Present | Project Sponsor |
| Dr. Nguyễn Văn Tuấn | HCMC Veterinary Association | ❌ Excused (Clinic hours) | External Advisor |

---

## MEETING AGENDA

1. **Welcome & Introductions** (10 min)
2. **Project Overview & Business Case** (15 min)
3. **Project Objectives (SMART)** (10 min)
4. **Scope Baseline** (15 min)
5. **Schedule & Milestones** (15 min)
6. **Budget & Resources** (10 min)
7. **Quality Standards** (10 min)
8. **Risk Management** (10 min)
9. **Communication Plan** (10 min)
10. **Roles & Responsibilities (RACI)** (10 min)
11. **Q&A & Next Steps** (15 min)

---

## MEETING MINUTES

### 1. WELCOME & INTRODUCTIONS (2:00 PM - 2:10 PM)

**Facilitator:** Giang (PM) opened meeting, welcomed all attendees, confirmed Zoom recording for documentation purposes.

**Team Introductions:**
- Giang (PM): 3 years startup PM experience, led 2 mobile app launches
- Chính (BA/QA): Former clinic management system analyst, strong healthcare domain knowledge
- Hải (Cost Analyst): 2 years financial planning, managed ₫800M budgets
- Dev Team: Full-stack JavaScript specialists (React, Node.js, PostgreSQL)
- UX Designer: 5 years mobile-first design, pet industry portfolio

**Icebreaker Question:** "What pet do you have, and what's your biggest pet care frustration?"
- **Key Insight:** 5/7 team members own pets (dogs/cats). Common frustration: "Finding trustworthy vet for home visits." This validates our **trust gap** business case.

---

### 2. PROJECT OVERVIEW & BUSINESS CASE (2:10 PM - 2:25 PM)

**Presented by:** Giang (PM)  
**Reference:** Project Charter v4.0, Sections 1-2

**Problem Statement:**
- HCMC pet care market = ₫15 trillion/year, but **fragmented** (150+ independent clinics, no unified booking system)
- Pet owners' #1 pain point: **Trust Gap** - existing platforms (PetConnect, PawsHome) allow unverified freelancers
- Clinic owners' pain point: **Idle hours** - 40% clinic capacity unused during weekday mornings

**Solution: HomePet Pro Platform**
- **Customer App (PWA):** Pet owners book verified clinic professionals for home veterinary & grooming services
- **Provider App (PWA):** Clinic professionals manage schedules, accept jobs, earn during idle hours
- **Admin Dashboard (Web):** Manual verification of professional licenses, dispute resolution, analytics

**Value Proposition:**
- For Pet Owners: Convenience + Trust (100% verified professionals)
- For Clinics: Revenue diversification (earn during idle hours without hiring)
- For HomePet Pro: 15% commission per booking (Phase 2 revenue model)

**Market Opportunity:**
- **Phase 1 Target:** 20 clinics, ≥100 bookings, HCMC District 1-3 only
- **Phase 2 Vision (Post-MVP):** Payment integration, native iOS/Android apps, expand to 5 HCMC districts
- **Phase 3 Vision (18 months):** Hanoi, Da Nang expansion, 25% premium pet care market share

**Team Discussion:**
- **Q (Chính):** "Why PWA instead of native apps for Phase 1?"
- **A (Giang):** "Development time: PWA = 280h vs Native iOS+Android = 520h. We need market validation before investing in native. PWA covers 85% of use cases (except background GPS tracking)."
- **Agreement:** All team members aligned on **Phase 1 = Proof of concept, not revenue optimization**.

---

### 3. PROJECT OBJECTIVES (SMART) (2:25 PM - 2:35 PM)

**Presented by:** Giang (PM)  
**Reference:** Project Charter v4.0, Section 5

Giang reviewed 5 SMART objectives and asked each objective owner to confirm understanding:

| ID | Objective | Owner | Status |
|----|-----------|-------|--------|
| **O1** | **Market Validation:** Conduct 10-15 user interviews (Weeks 3-6) proving ≥70% willingness to pay 20-30% premium for verified home services | Chính (BA) | ✅ Confirmed. Script ready, recruiting via HCMC pet owner Facebook groups. Target: 2-3 interviews/week. |
| **O2** | **Clinic Adoption:** Onboard ≥20 clinics to platform by Week 8, with ≥15 active providers completing profile verification | Hải (Resource) | ✅ Confirmed. Partner list: 25 clinics identified in District 1-3. Outreach starts Week 5. Risk: Busy clinics may delay onboarding. |
| **O3** | **User Acceptance (UAT):** Achieve ≥90% task completion rate in UAT (Week 11-12) with ≥20 participants completing 4 scenarios (booking, tracking, rating, history) | Chính (QA) | ✅ Confirmed. UAT scenarios drafted. Recruiting pet owners Week 10. Success threshold: 18/20 complete all tasks. |
| **O4** | **Technical Quality:** Customer App achieves Google Lighthouse score ≥90 (Performance, Accessibility, Best Practices, SEO) by Week 13 | Dev 1 | ✅ Confirmed. Target: ≥95 for Performance, ≥90 for Accessibility. Weekly Lighthouse audits starting Week 9. |
| **O5** | **Academic Excellence:** Achieve ≥85% grade on SE358 final project, demonstrating complete PMBOK lifecycle simulation across 10 knowledge areas | All Team | ✅ Confirmed. Weekly artifact reviews (Charter, WBS, Gantt, Budget, Risk Register). PM will prepare defense presentation scripts. |

**Key Discussion:**
- **Q (Dev 2):** "What happens if we only get 18 clinics by Week 8, not 20?"
- **A (Giang):** "O2 target is ≥20, but Charter success criteria (Section 11) states minimum 15 clinics. So 18 = acceptable, not ideal. We'll adjust risk mitigation if <15 by Week 6."
- **Decision:** All objectives approved. No changes requested.

---

### 4. SCOPE BASELINE (2:35 PM - 2:50 PM)

**Presented by:** Chính (BA/QA Lead)  
**Reference:** WBS v1.0, Charter Section 6

Chính walked through 3-level WBS hierarchy:

**Level 1:** HomePet Pro Phase 1 MVP (14 weeks)

**Level 2 (7 Major Deliverables):**
1. **1.0 Project Management** - Charter, Gantt, Budget, Risk Register, Weekly status reports
2. **2.0 Business Analysis** - User interviews, requirements, stakeholder engagement
3. **3.0 System Design** - UI/UX mockups, database schema, API design, architecture
4. **4.0 Development** - Customer App (12 features), Provider App (7 features), Admin Dashboard (6 modules), Backend API (15 endpoints)
5. **5.0 Quality Assurance** - Test cases, automated testing, UAT, SUS survey
6. **6.0 Deployment** - Hosting setup, clinic onboarding, soft launch
7. **7.0 Project Closure** - Final report, lessons learned, SE358 presentation

**Level 3 Highlights (23 Work Packages):**
- **4.1 Customer App:** Authentication, Search, Booking, Tracking, Rating, History, PWA optimization
- **4.2 Provider App:** Job dashboard, Schedule, Navigation, Earnings
- **4.3 Admin Dashboard:** License verification, Dispute resolution, Analytics
- **4.4 Backend:** API development, Database, Google Maps integration, SMS gateway

**Scope Boundaries (In-Scope vs Out-of-Scope):**

| In-Scope ✅ | Out-of-Scope ❌ |
|------------|-----------------|
| Cash payment (customer pays provider directly) | Payment gateway integration (Phase 2) |
| PWA (iOS/Android browser apps) | Native iOS/Android apps (Phase 2) |
| HCMC District 1-3 only | Multi-city expansion (Phase 3) |
| Manual admin verification (human reviews licenses) | Automated government registry API (Phase 2) |
| Google Maps integration (simulated GPS tracking) | Real-time GPS tracking (requires native app) |
| 2 core services (veterinary, grooming) | Pet hotel, telemedicine (Phase 3) |

**Team Discussion:**
- **Q (UX Designer):** "Can we add pet vaccination reminder notifications? Small feature, high user value."
- **A (Chính):** "That's classic scope creep risk (SR-01). Let's log as Phase 2 feature. If UAT feedback in Week 11 shows it's critical, we'll evaluate via Change Control process (WBS Section 6)."
- **Agreement:** UX will add reminder notification to **Phase 2 backlog**, not Phase 1 WBS.

**Action Item:**
- ✅ Chính to create **Phase 2 Feature Backlog** spreadsheet for ideas that don't fit Phase 1 scope.

---

### 5. SCHEDULE & MILESTONES (2:50 PM - 3:05 PM)

**Presented by:** Giang (PM)  
**Reference:** Gantt Chart v1.0

**Project Timeline:** November 25, 2025 - March 2, 2026 (14 weeks)

**5 Major Milestones (M1-M5 Gates):**

| Milestone | Week | Date | Exit Criteria | Owner |
|-----------|------|------|--------------|-------|
| **M1: Scope Freeze** | Week 2 | Dec 9, 2025 | WBS approved, Charter signed, Requirements baseline | Chính (BA) |
| **M2: Design Approval** | Week 6 | Jan 6, 2026 | UI/UX mockups approved, Database schema signed off, API spec finalized | UX + Dev 1 |
| **M3: Alpha Build Ready** | Week 9 | Jan 27, 2026 | All 3 apps functional (Customer + Provider + Admin), Core booking flow works end-to-end | Dev Team |
| **M4: UAT Complete** | Week 12 | Feb 17, 2026 | ≥90% task completion rate, SUS ≥68, Critical bugs fixed | Chính (QA) |
| **M5: Go-Live** | Week 13 | Feb 24, 2026 | Production deployment, 20 clinics onboarded, Lighthouse ≥90 | Giang (PM) |

**Critical Path (15 Tasks, 0 Float):**
- **Weeks 2-4:** Business Analysis → Requirements Definition → Database Design
- **Weeks 5-8:** Customer App Development (280h) → Integration Testing
- **Weeks 9-11:** System Testing → UAT Preparation → UAT Execution
- **Weeks 12-13:** Bug Fixes → Production Deployment

**Schedule Risks:**
- **RSK-001 (High Probability):** QA Tester availability conflict Week 11 → **Mitigation:** BA/QA Lead (Chính) cross-trained to conduct UAT
- **Buffer:** 10% schedule reserve (1.4 weeks) allocated to critical path tasks

**Team Discussion:**
- **Q (Dev 3):** "280 hours for Customer App = 70 hours/week for 4 weeks. That's aggressive for 3 developers."
- **A (Giang):** "Good catch. Actual allocation: 3 devs × 25h/week each = 75h/week capacity × 4 weeks = 300h available. So 280h Customer App + 20h contingency. We have 20h buffer."
- **Adjustment:** Hải (Resource) to update Resource Management Plan Section 6.1 with detailed weekly hour breakdown.

**Action Item:**
- ✅ Hải to send **Weekly Resource Loading Table** by November 27 (Friday).

---

### 6. BUDGET & RESOURCES (3:05 PM - 3:15 PM)

**Presented by:** Hải (Cost Analyst)  
**Reference:** Budget_Phase_B.md

**Phase 1 Budget: ₫449.7M** (Under Charter ₫477M estimate by ₫27.3M)

**Budget Breakdown:**

| Category | Amount (VND) | % of Total | Key Assumptions |
|----------|--------------|------------|-----------------|
| **Labor** | ₫299.2M | 66.5% | 3,020h professional team capacity (PM 400h, BA 420h, Cost 320h, 3 Devs 1,080h, UX 360h, QA 240h, Buffer 200h) @ blended ₫99,073/hour |
| **Software & Tools** | ₫62.5M | 13.9% | Google Maps API (₫30M/14 weeks), Hosting (₫12M), Figma (₫5.6M), Dev tools (₫14.9M) |
| **Marketing & Outreach** | ₫29M | 6.4% | Clinic onboarding incentives (₫10M), UAT participant incentives (₫12M), Market research (₫7M) |
| **Contingency Reserve** | ₫59M | 13.1% | 15% of base budget (₫390.7M × 15% = ₫58.6M) for RSK-001 backup QA Tester (₫24M) and scope creep buffer |

**Resource Capacity:**
- **Total Team Capacity:** 3,020 hours (7 roles × 14 weeks)
- **Utilization Target:** 85% (to allow slack for meetings, rework)
- **Critical Resource:** Full-Stack Developers (1,080h = 36% of capacity)

**Cost Control Measures:**
1. **Weekly Burn Rate Tracking:** Hải to report actual vs planned spend every Friday
2. **Milestone-Based Release:** Contingency funds released only when milestones pass gates
3. **No-Cost Change Policy:** Any scope change must be budget-neutral (swap features) unless contingency approved

**Team Discussion:**
- **Q (Dev 1):** "What if Google Maps API costs exceed ₫30M due to higher usage?"
- **A (Hải):** "Phase 1 estimate assumes 5,000 API calls/month × ₫143/call × 3.5 months = ₫2.5M. We budgeted ₫30M for 12× safety margin. If we exceed, it means we have >60,000 API calls = proof of strong demand = good problem. We'd use contingency."
- **Agreement:** Team comfortable with budget. No concerns raised.

---

### 7. QUALITY STANDARDS (3:15 PM - 3:25 PM)

**Presented by:** Chính (BA/QA Lead)  
**Reference:** Quality_Management_Plan.md

**Quality Philosophy:** "Quality gates prevent rework, not block progress."

**3 Quality Dimensions:**

**1. Functional Quality (Does it work?)**
- **M2 Gate (Design):** UI/UX passes 5 heuristic principles (consistency, error prevention, recognition, flexibility, aesthetic)
- **M3 Gate (Alpha):** Core booking flow works end-to-end (no critical bugs blocking usage)
- **M4 Gate (UAT):** ≥90% task completion rate, ≥85% user satisfaction

**2. Technical Quality (Is it maintainable?)**
- **Code Quality:** ESLint + Prettier enforced, code review required for all PRs
- **Performance:** Google Lighthouse ≥90 for Customer App (target: 95+ Performance, 90+ Accessibility)
- **Security:** OWASP Top 10 checklist (SQL injection, XSS, authentication bypass tested)

**3. Process Quality (Are we following PM discipline?)**
- **Documentation:** All WBS work packages have entry/exit criteria
- **Retrospectives:** Weekly team retrospectives (15 minutes, what went well / not well / actions)
- **Change Control:** Scope changes require PM approval + impact assessment (schedule, budget, risk)

**Quality Budget: ₫29.2M** (from Quality_Management_Plan.md)
- Testing tools (₫8.5M), UAT incentives (₫12M), Bug bounty reserve (₫5M), QA Tester backup (₫3.7M)

**Team Discussion:**
- **Q (Dev 2):** "90% UAT task completion seems high. What if pet owners struggle with PWA installation?"
- **A (Chính):** "Good point. That's why we have **Task 0 (Pre-test):** 'Add HomePet Pro to your home screen.' If <80% complete Task 0, we know onboarding is broken. We'll have live support during UAT sessions to assist."
- **Adjustment:** UAT plan to include **in-person support option** (not remote-only).

**Action Item:**
- ✅ Chính to add **UAT Live Support** logistics to Quality Plan (location, helpers).

---

### 8. RISK MANAGEMENT (3:25 PM - 3:35 PM)

**Presented by:** Giang (PM)  
**Reference:** Risk_Register.md

**Top 5 Risks (Probability × Impact ≥ 8):**

| Risk ID | Risk Event | Probability | Impact | Score | Response Strategy |
|---------|-----------|-------------|--------|-------|-------------------|
| **RSK-001** | QA Tester unavailable Week 11 (exam conflict) | 12% | 8/10 | 9.6 | **MITIGATE:** Cross-train BA/QA Lead (Chính) as backup UAT facilitator. Cost: ₫24M contingency allocation. |
| **SR-001** | Scope creep: Stakeholders request Phase 2 features mid-project | 25% | 7/10 | 17.5 | **AVOID:** Strict Change Control Board (PM + BA + Cost). All requests logged for Phase 2. |
| **TR-002** | Google Maps API rate limit exceeded during UAT | 15% | 6/10 | 9.0 | **ACCEPT:** Monitor daily API usage Week 10-12. If >80% quota, upgrade plan (₫5M from contingency). |
| **BR-001** | Clinic onboarding slower than planned (<15 by Week 8) | 30% | 5/10 | 15.0 | **MITIGATE:** Start outreach Week 5 (not Week 6). Offer ₫500k early-adopter incentive (₫10M budget). |
| **SR-003** | UAT reveals critical usability flaw requiring redesign | 20% | 7/10 | 14.0 | **MITIGATE:** Conduct pilot test Week 10 with 3 users (before full UAT Week 11). Budget 40h rework buffer. |

**Risk Monitoring Cadence:**
- **Weekly:** PM reviews Risk Register with team, updates probabilities/impacts
- **Trigger-Based:** If RSK-001 probability >50% by Week 9 → Immediately activate backup QA plan
- **Retrospective:** Add "Near-Miss Risks" agenda item (risks that almost happened but didn't)

**Team Discussion:**
- **Q (UX Designer):** "What if pilot test (Week 10) shows redesign needed? Do we have time?"
- **A (Giang):** "Pilot test is Tuesday Week 10. If major issues found, we have Wednesday-Friday (3 days) + Weekend (optional 2 days) = 5 days max for rework before UAT starts Monday Week 11. Dev team can allocate 20h each = 60h rework capacity."
- **Agreement:** Team comfortable with pilot test buffer.

---

### 9. COMMUNICATION PLAN (3:35 PM - 3:45 PM)

**Presented by:** Chính (BA/QA Lead)  
**Reference:** Communication_Plan.md

**Communication Philosophy:** "Right information → Right people → Right time → Right format"

**4 Communication Tiers:**

**Tier 1: Daily Updates (Async)**
- **Channel:** Telegram group "HomePet Core Team"
- **Content:** Blockers, quick questions, FYI updates
- **Response SLA:** <4 hours during work hours (9 AM - 6 PM)

**Tier 2: Weekly Status (Formal)**
- **Meeting:** Friday 4:00 PM, 30 minutes (Zoom)
- **Agenda:** Milestone progress, top 3 risks, decisions needed, next week plan
- **Output:** PM sends **Weekly Status Report** to Instructor (Sponsor) by Friday 6 PM
- **Template:** Traffic light (🟢 On Track / 🟡 At Risk / 🔴 Off Track) + 3 bullet points

**Tier 3: Milestone Reviews (Formal)**
- **Frequency:** M1, M2, M3, M4, M5 gates (5 times over 14 weeks)
- **Format:** 60-minute presentation + Q&A with Instructor
- **Preparation:** PM + deliverable owner prepare slide deck 2 days before gate

**Tier 4: Stakeholder Updates (External)**
- **Audience:** 20 clinics (onboarding partners)
- **Channel:** Email newsletter "HomePet Partner Update"
- **Frequency:** Bi-weekly (Weeks 5, 7, 9, 11, 13)
- **Content:** Platform development progress, onboarding timeline, launch date

**Escalation Protocol:**
1. **Level 1 (Team):** Issue raised in Telegram → Resolved within team
2. **Level 2 (PM):** If unresolved >24h → PM arbitrates decision
3. **Level 3 (Sponsor):** If budget/schedule/scope change needed → PM escalates to Instructor

**Team Discussion:**
- **Q (Hải):** "What if clinic partners ask for features not in Phase 1 scope?"
- **A (Chính):** "Email response template: 'Thank you for feedback. We've logged [feature] for Phase 2 evaluation. Phase 1 focuses on core booking workflow. We'll update you in Q2 2026 roadmap.' Then forward to PM for Phase 2 backlog."
- **Decision:** Chính to draft **Email Response Templates** for common stakeholder questions.

**Action Item:**
- ✅ Chính to send **Email Templates Document** by November 29 (Sunday).

---

### 10. ROLES & RESPONSIBILITIES (RACI) (3:45 PM - 3:55 PM)

**Presented by:** Hải (Resource Analyst)  
**Reference:** Resource_Management_Plan.md, RACI Matrix

**RACI Legend:**
- **R (Responsible):** Does the work
- **A (Accountable):** Approves the work (only 1 per task)
- **C (Consulted):** Provides input
- **I (Informed):** Receives updates

**Sample RACI Assignments (8 Key Activities):**

| Activity | PM (Giang) | BA (Chính) | Cost (Hải) | Dev 1 | Dev 2 | Dev 3 | UX | QA |
|----------|------------|------------|------------|-------|-------|-------|----|----|
| **Charter Approval** | **A** | R | C | I | I | I | I | I |
| **Requirements Definition** | C | **A** | I | C | C | C | C | I |
| **Database Design** | I | C | I | **A** | R | C | I | I |
| **Customer App Dev** | I | C | I | **A** | R | R | C | I |
| **UI/UX Mockups** | C | C | I | I | I | I | **A/R** | I |
| **UAT Execution** | I | **A** | I | C | C | C | C | R |
| **Budget Tracking** | A | I | **R** | I | I | I | I | I |
| **Weekly Status Report** | **A/R** | C | C | I | I | I | I | I |

**Key Clarifications:**
- **Single Accountable Rule:** Every work package has exactly 1 **A** (prevents diffusion of responsibility)
- **Consulted vs Informed:** If your input changes the decision → **C**. If you just need to know → **I**.
- **Escalation Chain:** If R cannot deliver → Notify A immediately → A escalates to PM if needed

**Team Discussion:**
- **Q (Dev 1):** "For Customer App Dev, I see 3 R's (Dev 1, Dev 2, Dev 3). How do we split work?"
- **A (Hải):** "Dev 1 is Accountable (owns delivery). Internally, you'll assign: Dev 1 = Authentication + Booking, Dev 2 = Search + Tracking, Dev 3 = Rating + History. You coordinate among yourselves."
- **Agreement:** Dev team to create internal **Dev Task Board** on Trello with assignments.

**Action Item:**
- ✅ Dev 1 to set up **Trello Dev Board** by November 27 (Friday).

---

### 11. Q&A & NEXT STEPS (3:55 PM - 4:10 PM)

**Open Questions:**

**Q1 (UX Designer):** "When do I start mockups? WBS says Week 5, but I could start now (Week 2)."  
**A (Giang):** "Good initiative. You CAN start early, but milestone M2 (Design Approval) is Week 6. Starting Week 2 gives 4 weeks → risk of rework if requirements change. **Recommendation:** Draft low-fidelity wireframes Week 3-4 (faster to iterate), then high-fidelity mockups Week 5 after M1 Scope Freeze."  
**Decision:** ✅ UX starts wireframes Week 3 (not Week 2).

**Q2 (Chính):** "For user interviews (O1), can we use video calls instead of in-person? Easier to recruit."  
**A (Giang):** "Yes, Zoom interviews acceptable. But try for 30% in-person (3-4 out of 10-15) to observe actual pet owner home environment (e.g., apartment size, pet behavior). Those observations inform UX design."  
**Decision:** ✅ Target 70% Zoom + 30% in-person interviews.

**Q3 (Hải):** "What if clinic onboarding hits 20 by Week 6 (early)? Can we increase target to 25?"  
**A (Giang):** "Excellent problem to have. If we hit 20 by Week 6, we'll evaluate: (1) Are all 20 actively providing availability? (2) Do we have bandwidth to onboard +5 more? If yes to both → Increase target. If not → Focus on quality (ensure 20 are well-trained, not just signed up)."  
**Decision:** ✅ Re-evaluate clinic target at M2 gate (Week 6).

**Q4 (Dev 2):** "Can we use ChatGPT for code generation? Or is that against SE358 rules?"  
**A (Chính):** "SE358 encourages responsible AI use (see Course_Objective.md Section I.1). **Allowed:** ChatGPT for boilerplate code, debugging suggestions, test case ideas. **Required:** (1) Cite AI usage in code comments, (2) Human review all generated code, (3) Log 2-3 representative prompts in Final Report Appendix D."  
**Decision:** ✅ AI tools allowed with transparency. Chính to add **AI Usage Log** template to project wiki.

---

**NEXT STEPS & ACTION ITEMS:**

| # | Action Item | Owner | Deadline | Status |
|---|-------------|-------|----------|--------|
| 1 | Create Phase 2 Feature Backlog spreadsheet | Chính | Nov 27 (Fri) | ⏳ Pending |
| 2 | Send Weekly Resource Loading Table (detailed hour breakdown) | Hải | Nov 27 (Fri) | ⏳ Pending |
| 3 | Add UAT Live Support logistics to Quality Plan | Chính | Nov 29 (Sun) | ⏳ Pending |
| 4 | Draft Email Response Templates for clinic partners | Chính | Nov 29 (Sun) | ⏳ Pending |
| 5 | Set up Trello Dev Board with task assignments | Dev 1 | Nov 27 (Fri) | ⏳ Pending |
| 6 | Add AI Usage Log template to project wiki | Chính | Dec 2 (Wed) | ⏳ Pending |
| 7 | Start low-fidelity wireframes (Customer App) | UX | Dec 9 (Week 3) | ⏳ Pending |
| 8 | Begin clinic outreach for onboarding (20 target) | Hải | Dec 16 (Week 5) | ⏳ Pending |
| 9 | Schedule M1 Scope Freeze gate review with Instructor | Giang | Dec 9 (Week 2) | ⏳ Pending |

---

**IMMEDIATE PRIORITIES (Week 2-3):**
1. **Chính:** Recruit 10-15 pet owners for user interviews (Weeks 3-6)
2. **UX:** Draft wireframes based on Charter scope baseline
3. **Giang:** Prepare M1 gate presentation (Charter, WBS, Stakeholder Register)
4. **Hải:** Finalize Budget v1.0 with weekly burn rate tracking sheet
5. **Dev Team:** Review WBS work packages, estimate detailed task hours for Gantt Chart

---

**CLOSING REMARKS (4:10 PM):**

**Giang (PM):** "Thank you everyone for 2 productive hours. Three key takeaways:
1. **We have a clear plan:** Charter, WBS, Gantt, Budget, Risk Register all aligned
2. **We have a committed team:** No major concerns raised, everyone understands their role
3. **We have a realistic scope:** Phase 1 = Proof of concept, not perfection. Quality gates prevent chaos.

**Remember our project motto:** 'Ship fast, learn faster, iterate smarter.' Let's make HomePet Pro the trusted pet care platform HCMC pet owners deserve.

**Next Milestone:** M1 Scope Freeze (Week 2, December 9). I'll send meeting invite by Wednesday.

**See you all Friday 4 PM for our first Weekly Status sync. Meeting adjourned at 4:10 PM."**

---

## MEETING ARTIFACTS

**Documents Referenced:**
1. Project Charter v4.0
2. Work Breakdown Structure (WBS) v1.0
3. Gantt Chart v1.0
4. Budget_Phase_B.md (₫449.7M budget)
5. Quality_Management_Plan.md (₫29.2M quality budget)
6. Risk_Register.md (RSK-001 QA Tester backup)
7. Resource_Management_Plan.md (RACI Matrix)
8. Communication_Plan.md (stakeholder matrix)

**Post-Meeting Deliverables:**
- Meeting recording (Zoom, 2h 10min)
- These meeting minutes (distributed November 26)
- 9 action items tracked in Trello

---

## ATTENDANCE SUMMARY

**Total Attendees:** 8 (7 core team + 1 sponsor)  
**Attendance Rate:** 87.5% (7/8 invited, Dr. Tuấn excused)  
**Average Engagement:** High (13 questions asked, 0 distractions observed)

---

## APPROVAL

**Prepared By:**  
Lê Hùng Chính (BA/QA Lead)  
Date: November 25, 2025

**Reviewed By:**  
Đặng Ngọc Trường Giang (Project Manager)  
Date: November 25, 2025

**Distributed To:**
- All Core Team Members (7)
- Dr. [Instructor Name] (Sponsor)
- Project Repository (docs/phase-b/Kickoff_Meeting_Minutes.md)

---

**End of Kick-off Meeting Minutes**

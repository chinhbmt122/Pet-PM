# STAKEHOLDER REGISTER - SE358 Edition
**Project:** HomePet Pro - Professional Home Pet Care Platform  
**Date:** November 18, 2025  
**Version:** 2.0 (Streamlined)  
**Project Manager:** Đặng Ngọc Trường Giang  
**Course:** SE358 - Software Project Management

---

## 📘 SE358 CONTEXT BOX

**What This Document Is:**  
This register demonstrates stakeholder management competency by identifying all individuals/groups who can impact or be impacted by the HomePet Pro project. It follows PMBOK's "Identify Stakeholders" process (Section 13.1) and applies Power/Interest Matrix analysis to prioritize engagement strategies.

**Simulated vs Real Stakeholders:**  
Some stakeholders are **real** (course instructor, team members, app store policies) while others are **simulated targets** (clinics we'll recruit Week 3-5, pet owners for UAT). For academic purposes, we document HOW we would engage simulated stakeholders in real execution, demonstrating professional PM thinking without fabricating interactions that haven't occurred yet.

---

## 1. EXECUTIVE SUMMARY

### Total Stakeholders Identified: 10

**Distribution by Engagement Quadrant:**
- **Manage Closely** (High Power + High Interest): 2 stakeholders
- **Keep Satisfied** (High Power + Low Interest): 3 stakeholders  
- **Keep Informed** (Low Power + High Interest): 3 stakeholders
- **Monitor** (Low Power + Low Interest): 2 stakeholders

**Phase A Critical Stakeholders:**
1. **Course Instructor** - Project sponsor, scope approver, evaluator (HIGHEST PRIORITY)
2. **Service Provider Representatives** - Validation partners for proof-of-concept (CRITICAL FOR SUCCESS)
3. **Target Pet Owners** - User research participants, UAT testers (DEMAND VALIDATION)

---

## 2. POWER/INTEREST MATRIX

### 2.1 Visual Representation

```
                    POWER/INTEREST MATRIX
                   HomePet Pro - SE358 Project

           LOW INTEREST              HIGH INTEREST
         ────────────────────────────────────────────
    H  │                        │                    │
    I  │   KEEP SATISFIED       │  MANAGE CLOSELY    │
    G  │                        │                    │
    H  │  • App Store/Google    │  • Instructor      │
       │    Play (4/5, 1/5)     │    (Sponsor)       │
    P  │                        │    (5/5, 5/5)      │
    O  │  • Ministry of Agri.   │                    │
    W  │    (5/5, 1/5)          │  • Service         │
    E  │                        │    Providers       │
    R  │  • VCs (Phase 2)       │    (4/5, 5/5)      │
       │    (5/5, 2/5)          │                    │
    R  ├────────────────────────┼────────────────────┤
       │                        │                    │
    L  │      MONITOR           │  KEEP INFORMED     │
    O  │                        │                    │
    W  │  • Payment Partners    │  • Pet Owners      │
       │    (3/5, 1/5)          │    (2/5, 5/5)      │
       │                        │                    │
       │  • Pet Owners Assoc.   │  • QA/Comms Lead   │
       │    (2/5, 2/5)          │    (3/5, 5/5)      │
       │                        │                    │
       │                        │  • Cost Analyst    │
       │                        │    (3/5, 5/5)      │
         ────────────────────────────────────────────

Legend:
• (X/5, Y/5) = (Power Score, Interest Score)
• Power: Ability to impact project success (funding, approval, blocking)
• Interest: Level of concern about project outcomes
```

### 2.2 Scoring Methodology

**Power Scale (1-5):**
- **5/5:** Can unilaterally kill project (instructor fails team, app store rejects app)
- **4/5:** Can make project extremely difficult (clinics refuse participation)
- **3/5:** Significant influence but not decisive (team members can escalate issues)
- **2/5:** Can provide feedback but limited authority (pet owners suggest features)
- **1/5:** Aware but no direct impact (media, general public)

**Interest Scale (1-5):**
- **5/5:** Daily focus, project directly affects their goals
- **4/5:** Weekly focus, strong but not exclusive interest
- **3/5:** Monthly focus, one of many priorities
- **2/5:** Quarterly focus, background awareness
- **1/5:** Annual focus, minimal attention

---

## 3. STAKEHOLDER PROFILES

### 3.1 MANAGE CLOSELY Quadrant

#### **STAKEHOLDER #1: Course Instructor (Project Sponsor)**

**Role:** SE358 instructor serving dual function: (1) Academic evaluator grading team's PM competency, (2) Simulated project sponsor approving scope, budget, and milestones.

**Power/Interest:** 5/5, 5/5  
**Rationale:** Controls project grade (pass/fail), approves all major decisions, can mandate scope changes. Evaluates PM methodology application through 6 milestone reviews (Weeks 2, 4, 7, 10, 12, 14).

**Engagement Strategy:**
- **Communication:** Weekly formal emails for artifact submissions, bi-weekly office hours for requirements clarification, 6 milestone presentations
- **Key Messages:** Demonstrate PM process (not just deliverables), document all decision rationale, validate assumptions through research, distinguish real data from estimates
- **Critical Success Factor:** Zero scope surprises—establish change control process Week 1, get "Definition of Done" sign-off Week 2

**Primary Risk:** Instructor suggests mid-project scope change that derails timeline. **Mitigation:** Proactive change control process, document Phase 2 backlog for out-of-scope suggestions.

---

#### **STAKEHOLDER #2: Service Provider Representatives (Veterinary Clinics & Grooming Spas)**

**Role:** HCMC veterinary clinics and grooming spas who adopt platform as distribution channel for home visit services. Phase 1 targets: 3-5 pilot clinics for UAT (Week 12), 20 total clinics by Week 14 launch.

**Power/Interest:** 4/5, 5/5  
**Rationale:** Control proof-of-concept validation—no clinics = no UAT data, project becomes theoretical exercise. High interest because platform impacts revenue (booking distribution) and operations (scheduling).

**Engagement Strategy:**
- **Communication:** Week 3-5 initial outreach (phone/email), Week 6 onboarding workshop, weekly check-ins Week 7-13 (address concerns, track activation progress), Week 12 UAT coordination
- **Value Proposition:** "Earn revenue during idle hours (2-5pm weekdays), no cost to participate, 100% service fees in Phase 1"
- **Critical Success Factor:** Recruit 20 clinics by Week 5—target mid-tier clinics (not premium brands), offer Featured Provider badge incentive

**Primary Risk:** Clinics ghost after signing up (low activation rate). **Mitigation:** Onboarding workshop reduces friction, bi-weekly check-ins identify blockers, gamification for first bookings.

---

### 3.2 KEEP SATISFIED Quadrant

#### **STAKEHOLDER #3: App Store / Google Play (Platform Gatekeepers)**

**Role:** Distribution platforms controlling mobile app access. Phase 1 uses PWA to bypass approval delays; Phase 2 native apps require 2-7 day review.

**Power/Interest:** 4/5, 1/5  
**Rationale:** High power—can block distribution, demand changes, ban app post-launch. Low interest—review thousands of apps weekly, pet services are low-risk category.

**Engagement Strategy:**
- **Communication:** Week 1 policy review (one-time), Phase 2 standard submission process if needed
- **Compliance Focus:** Study guidelines (Sections 3.1 Business, 4.3 Design, 5.1 Data Collection), include safety disclaimers, implement review moderation
- **Critical Success Factor:** Phase 1 PWA avoids approval friction entirely; Phase 2 architecture allows PWA→Native migration

---

#### **STAKEHOLDER #4: Ministry of Agriculture & Rural Development (Regulatory Authority)**

**Role:** Vietnamese government ministry regulating veterinary licensing and animal health standards (Circular No. 02/2018/TT-BNNPTNT). No digital infrastructure; manual license registry.

**Power/Interest:** 5/5, 1/5  
**Rationale:** Ultimate power—can ban home vet services via regulation. Extremely low interest—focused on disease outbreaks, unaware of startup activity. Reactive regulation (only after problems emerge).

**Engagement Strategy:**
- **Communication:** Quarterly passive monitoring (website for new circulars, Vietnam Veterinary Association updates), no direct engagement Phase 1
- **Compliance Focus:** Strict provider verification (manual license checks with Ministry phone confirmation), proactive safety guidelines ("routine care only, no surgery")
- **Critical Success Factor:** Stay under radar Phase 1, prove safety record, approach as credible partner Phase 2 if seeking API access

---

#### **STAKEHOLDER #5: Venture Capitalists (Phase 2 Series A Investors)**

**Role:** Early-stage investors (Sequoia Southeast Asia, 500 Startups Vietnam, Monk's Hill Ventures) funding Series A rounds (₫50-200B) for marketplace startups after proof-of-concept.

**Power/Interest:** 5/5, 2/5  
**Rationale:** Ultimate power Phase 2 (no funding = can't scale), but minimal interest Phase 1 (passively track marketplace sector, don't engage pre-revenue startups). VCs only care about "investor-ready metrics": ≥₫500M monthly GMV, 20%+ MoM growth, defensible unit economics.

**Engagement Strategy:**
- **Communication:** Quarterly passive research (portfolio company analysis), no active pitching Phase 1, trigger-based engagement if Phase 1 hits ≥200 monthly bookings
- **Preparation:** Design analytics dashboard to track VC-relevant KPIs (bookings, retention, unit economics), document Phase 1 decisions anticipating VC scrutiny
- **Critical Success Factor:** Don't contact prematurely—damages fundraising reputation. Wait until investor-ready metrics proven.

---

### 3.3 KEEP INFORMED Quadrant

#### **STAKEHOLDER #6: Target Pet Owners (User Research Participants & UAT Testers)**

**Role:** Premium pet owners in HCMC representing target customer segment. Phase 1 targets: 10-15 for user interviews (Week 4-5), 20-30 for UAT (Week 12).

**Power/Interest:** 2/5, 5/5  
**Rationale:** Low individual power (if 5 reject UX, iterate with 5 more), but collectively validate demand. High interest—actively searching for convenient pet care solutions (current pain: 2.7 hours wasted per clinic visit).

**Engagement Strategy:**
- **Communication:** Week 3-4 recruitment (Facebook groups, ₫200k interview incentive), Week 4-5 user interviews, Week 11 UAT invitation, Week 12 UAT session
- **Key Hypotheses to Validate:** H1 - Cash payment acceptance (≥60% success rate), H3 - Premium pricing tolerance (≥70%), H5 - Booking workflow usability (90% completion, 4.0+ SUS score)
- **Critical Success Factor:** Over-recruit to account for no-shows (book 20 interviews expecting 15 attendance)

**Primary Risk:** Interview bias—only early adopters respond. **Mitigation:** Recruit diverse mix (50% Facebook groups, 30% clinic waiting rooms, 20% referrals).

---

#### **STAKEHOLDER #7: QA / Communications Lead (Lê Hùng Chính)**

**Role:** Team member responsible for quality assurance (UAT planning, bug tracking) and stakeholder communications (clinic recruitment, pet owner outreach). 3-person team combines roles for efficiency.

**Power/Interest:** 3/5, 5/5  
**Rationale:** Medium power—controls quality gates (can delay launch if critical bugs), manages external stakeholder relationships. High interest—performance evaluated via stakeholder engagement success (did we recruit 20 clinics? UAT on time?).

**Engagement Strategy:**
- **Communication:** Daily standups (Weeks 6-13), weekly 1-on-1 with PM, Phase B artifact co-authorship (Quality Plan, Communications Plan)
- **Collaboration Boundaries:** QA Lead owns day-to-day outreach and UAT execution; PM owns strategic decisions and final artifact approval
- **Critical Success Factor:** Clear escalation protocol—flag blockers within 24 hours, PM takes over clinic recruitment if overload Week 3-5

**Primary Risk:** Burnout due to combined QA + Communications workload. **Mitigation:** Weekly workload balance check-ins with PM.

---

#### **STAKEHOLDER #8: Cost / Resource Analyst (Nguyễn Quốc Hải)**

**Role:** Team member responsible for budget estimation (bottom-up cost analysis), resource planning (RACI matrix, workload allocation), and financial validation (ensure estimates defensible with market data).

**Power/Interest:** 3/5, 5/5  
**Rationale:** Medium power—controls budget credibility (weak estimates = failed Charter defense), influences resource allocation. High interest—Budget and Resource Plan artifacts graded separately, personal stake in accuracy.

**Engagement Strategy:**
- **Communication:** Daily standups (Weeks 6-13), weekly 1-on-1 with PM, Phase B artifact co-authorship (Budget, Resource Plan), Week 9 budget defense prep
- **Collaboration Boundaries:** Cost Analyst owns detailed calculations and vendor research; PM owns budget approval and trade-off decisions (cut feature X to save ₫50M?)
- **Critical Success Factor:** Cross-check Charter cost claims with real vendor pricing—escalate immediately if estimate is 50%+ off

---

### 3.4 MONITOR Quadrant

#### **STAKEHOLDER #9: Payment Gateway Partners (VNPay / Momo)**

**Role:** Vietnamese fintech companies providing payment infrastructure. VNPay (45% market share), Momo (30% market share). Phase 1 cash-only; Phase 2 integration costs ₫120M.

**Power/Interest:** 3/5, 1/5  
**Rationale:** Medium power Phase 2 (payment integration critical for revenue), but competitive alternatives exist. Low interest—we're 1 of 10,000+ merchant applicants per year, commodity relationship.

**Engagement Strategy:**
- **Communication:** Week 1 merchant documentation review (one-time), Phase 2 outreach only if Phase 1 succeeds, no direct contact Phase 1
- **Contingency:** If Week 4-5 user interviews show <50% cash acceptance, reprioritize payment integration to Phase 1 (add ₫120M budget, 3-4 week timeline extension)
- **Critical Success Factor:** Desktop research only Phase 1—confirm transaction fees (VNPay 1.65-3.3%, Momo 1.5-2.5%) for Budget artifact credibility

---

#### **STAKEHOLDER #10: Vietnamese Pet Owners Association (Industry Advocacy Group)**

**Role:** Non-profit advocating for pet welfare and industry standards. Publishes annual pet ownership surveys, hosts conferences, advises government on pet regulations.

**Power/Interest:** 2/5, 2/5  
**Rationale:** Low power—advisory not regulatory, but can influence public opinion via conference presentations or newsletters. Low interest—home visit services touch pet safety concerns, but we're 1 of 100+ pet businesses (not their primary focus).

**Engagement Strategy:**
- **Communication:** Quarterly public research monitoring (check for new surveys, safety recommendations), Phase 2 outreach if successful (request endorsement or conference speaking slot), no direct engagement Phase 1
- **Resource Utilization:** Cite their market research (pet ownership growth rates), align verification process with their safety best practices
- **Critical Success Factor:** Passive monitoring only—maintain neutral stance, potential endorsement Phase 2 is nice-to-have not critical

---

## 4. ENGAGEMENT APPROACH BY QUADRANT

### 4.1 MANAGE CLOSELY (High Power + High Interest)
**Stakeholders:** Course Instructor, Service Provider Representatives

**Engagement Tactics:**
- Weekly+ communication (status updates, proactive risk escalation)
- Face-to-face for complex topics (scope changes, UAT planning)
- Never surprise them with bad news—inform immediately when issues arise
- Seek input on major decisions (collaborative, not directive)

**Communication Tone:** Collaborative, transparent, solutions-oriented

---

### 4.2 KEEP SATISFIED (High Power + Low Interest)
**Stakeholders:** App Store/Google Play, Ministry of Agriculture, VCs (Phase 2 Investors)

**Engagement Tactics:**
- Quarterly check-ins (brief updates only when relevant, respect their time)
- Proactive policy compliance (follow rules to avoid surprises)
- Executive summaries if communication required (1-page, no 20-slide decks)
- Reactive support (respond quickly when they request info, but don't initiate frequent contact)

**Communication Tone:** Respectful, formal, concise

**VCs Special Case:** Minimal Phase 1 engagement (quarterly research, LinkedIn connection, KPI tracking). Trigger-based escalation to "Manage Closely" if Phase 1 achieves ≥200 monthly bookings.

---

### 4.3 KEEP INFORMED (Low Power + High Interest)
**Stakeholders:** Target Pet Owners, QA/Comms Lead, Cost/Resource Analyst

**Engagement Tactics:**
- **For Team Members (QA Lead, Cost Analyst):** Daily standups, weekly 1-on-1s, continuous collaboration (high frequency due to project execution needs)
- **For External Stakeholders (Pet Owners):** Monthly email updates or progress reports (not weekly—too frequent for external participants)
- Structured feedback loops (user interviews, UAT sessions, artifact reviews)
- Self-service information (shared documentation, progress tracking)
- Responsive communication (answer questions within 24 hours)

**Communication Tone:** Inclusive, appreciative, accessible

**Note:** Team members require higher engagement frequency than external stakeholders despite same Power/Interest quadrant—they're executing work daily, not just providing input.

---

### 4.4 MONITOR (Low Power + Low Interest)
**Stakeholders:** Payment Partners, Pet Owners Association

**Engagement Tactics:**
- Passive monitoring (newsletters, Google Alerts, quarterly website checks)
- Network maintenance (LinkedIn connections for low-effort relationship warmth)
- Trigger-based engagement (only reach out when specific event occurs)
- Documented strategy ("When will we engage?" written down for future reference)

**Communication Tone:** Professional but infrequent

---

## 5. STAKEHOLDER-RELATED RISKS

### Top 5 Stakeholder Relationship Risks

| Risk ID | Risk Event | Stakeholder | Probability | Impact | Mitigation Strategy |
|---------|-----------|-------------|-------------|--------|---------------------|
| **SR-01** | Instructor feels "out of the loop" due to insufficient communication | Course Instructor | 40% (Medium) | High (4/5) | Proactive weekly email updates. Bi-weekly office hours. Never surprise with bad news. |
| **SR-02** | Clinics recruited but don't activate (sign up but never accept bookings) | Service Providers | 50% (Medium) | High (4/5) | Week 6 onboarding workshop. Weekly check-ins identify blockers. Gamification for first bookings. |
| **SR-03** | Pet owner interview participants no-show (attendance <50%) | Target Pet Owners | 50% (Medium) | Medium (3/5) | Confirm 24 hours before via WhatsApp. Pay ₫200k cash immediately. Over-recruit by 30%. |
| **SR-04** | Team member burnout due to combined QA + Communications workload | QA/Comms Lead | 30% (Low-Med) | High (4/5) | Weekly 1-on-1 workload checks. PM takes over clinic recruitment if overloaded. Clear escalation protocol. |
| **SR-05** | VCs contacted prematurely (before investor-ready metrics), damages reputation | VCs | 20% (Low) | Medium (3/5) | Document trigger: "Only reach out IF ≥200 monthly bookings." Quarterly research only. No cold pitching Phase 1. |

**Note:** These risks focus on **stakeholder relationship failures** (communication gaps, engagement issues, workload conflicts). Technical/schedule/budget risks belong in the comprehensive Risk Register artifact (Phase B).

---

## 6. CROSS-REFERENCES

**Related Phase A Artifacts:**
- **Charter (Section 7):** High-level stakeholder identification (feeds into this detailed register)
- **WBS:** Stakeholder engagement activities mapped to work packages (clinic recruitment, user interviews, UAT coordination)
- **Gantt Chart:** Timeline for stakeholder engagement milestones (Week 2 instructor approval, Week 5 clinic recruitment complete, Week 12 UAT)

**Related Phase B Artifacts (to be developed):**
- **Communications Plan:** Detailed communication matrix (who receives what, when, how, why—expands Section 4 engagement tactics)
- **Risk Register:** Comprehensive project risks including stakeholder-related risks (expands Section 5)
- **RACI Matrix:** Responsibility assignment linking stakeholders to WBS tasks (who's Responsible/Accountable/Consulted/Informed)

---

## 7. APPROVAL & SIGN-OFF

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **Project Manager** | Đặng Ngọc Trường Giang | _________________ | _______ |
| **QA/Communications Lead** | Lê Hùng Chính | _________________ | _______ |
| **Cost/Resource Analyst** | Nguyễn Quốc Hải | _________________ | _______ |
| **Course Instructor (Sponsor)** | [Instructor Name] | _________________ | _______ |

---

**END OF STAKEHOLDER REGISTER**

# DOCUMENT SET ESSENCE & "AHA POINTS"
## SE358 HomePet Pro - Quick Reference Guide

**Purpose:** Distill each document to its core insight ("Aha moment") for presentation Q&A and instructor evaluation.

---

## PHASE A DOCUMENTS (Foundation)

### 1. PROJECT CHARTER
**📄 Location:** `docs/phase-a/Charter_SE358_Edition.md`

**Essence (1 sentence):**  
Formally authorizes HomePet Pro to build a verified pet care marketplace in HCMC with ₫449.7M budget over 14 weeks.

**Aha Point:**  
> "We pivoted from gig economy to **Professional Services Only** forever—no unverified freelancers ever. This positions us as 'Grab for Veterinarians' with 100% certified providers."

**Key Numbers:**
- 5 SMART Objectives (O1-O5)
- ₫449.7M budget
- 14 weeks, M1-M5 milestones
- 20 clinics target

---

### 2. STAKEHOLDER REGISTER
**📄 Location:** `docs/phase-a/Stakeholder_Register.md`

**Essence (1 sentence):**  
Maps 5 stakeholder groups by power/interest to determine communication strategy.

**Aha Point:**  
> "High Power + High Interest stakeholders (Instructor, Clinic Partners) get **weekly updates**. Low Power stakeholders (Competitors) get **monitored only**—no wasted communication effort."

**Key Insight:** Power/Interest Matrix prevents over-communicating to wrong people.

---

### 3. WORK BREAKDOWN STRUCTURE (WBS)
**📄 Location:** `docs/phase-a/Work_Breakdown_Structure.md`

**Essence (1 sentence):**  
Decomposes project into 23 work packages across 7 deliverables using 100% Rule.

**Aha Point:**  
> "**100% Rule**: WBS includes ALL work in scope and ONLY that work. If it's not in WBS, we don't do it. If we do it, it must be in WBS."

**Key Numbers:**
- 3 levels (Project → Deliverables → Work Packages)
- 7 Level-2 deliverables
- 23 Level-3 work packages
- 3,020 hours total effort

---

### 4. GANTT CHART
**📄 Location:** `docs/phase-a/Gantt_Chart.md`

**Essence (1 sentence):**  
Schedules 23 work packages over 13.5 weeks with 15 critical path tasks and 5 milestone gates.

**Aha Point:**  
> "**Critical Path = Zero Slack.** If any of 15 critical tasks delays 1 day, M5 Launch delays 1 day. Non-critical tasks have float—we can deprioritize them safely."

**Key Numbers:**
- 13.5 weeks duration
- 15 critical path tasks (zero slack)
- M1-M5 milestone gates
- 3,020 hours capacity

**Critical Path:** Business Analysis → System Design → Customer App Dev → Testing → Deployment

---

## PHASE B DOCUMENTS (Detailed Planning)

### 5. BUDGET
**📄 Location:** `docs/phase-b/Budget_Phase_B.md`

**Essence (1 sentence):**  
Bottom-up estimation totals ₫449.7M with 66.6% labor, 13.9% software, 6.5% marketing, 13.1% contingency.

**Aha Point:**  
> "**Labor = 2/3 of budget** (₫299.2M). This is typical for software—people cost more than tools. We kept infrastructure lean (13.9%) using free tiers and MVP-appropriate tools."

**Key Numbers:**
| Category | Amount | % |
|----------|--------|---|
| Labor | ₫299.2M | 66.6% |
| Software | ₫62.5M | 13.9% |
| Marketing | ₫29M | 6.5% |
| Contingency | ₫59M | 13.1% |
| **Total** | **₫449.7M** | 100% |

**Variance:** -₫27.3M vs Charter estimate (5.7% under budget = disciplined estimation)

---

### 6. QUALITY MANAGEMENT PLAN
**📄 Location:** `docs/phase-b/Quality_Management_Plan.md`

**Essence (1 sentence):**  
Defines quality gates at M2-M5 milestones with measurable criteria (UAT ≥90%, Lighthouse ≥90).

**Aha Point:**  
> "**Quality gates prevent bad work from progressing.** M2 Design Approval must pass before coding starts. M4 UAT must pass before launch. No exceptions."

**Key Metrics:**
- UAT success rate: ≥90%
- PWA Lighthouse: ≥90
- Unit test coverage: ≥80%
- Response time: <2 seconds

---

### 7. RISK REGISTER
**📄 Location:** `docs/phase-b/Risk_Register.md`

**Essence (1 sentence):**  
Identifies 5 top risks with probability × impact scoring and PMBOK response strategies (Avoid/Mitigate/Transfer/Accept).

**Aha Point:**  
> "**RSK-001 (QA unavailable Week 11):** 12% probability but HIGH impact. We chose MITIGATE (cross-train Chính) over AVOID (hire backup QA upfront). Why? ₫0 now vs ₫10M upfront for 12% risk is smart money."

**Top 5 Risks:**
| ID | Risk | Response |
|----|------|----------|
| RSK-001 | QA unavailable | MITIGATE (cross-train) |
| RSK-002 | Clinic recruitment <20 | MITIGATE (early outreach) |
| RSK-003 | Google Maps quota | TRANSFER (paid tier) |
| RSK-004 | UAT <90% | ACCEPT (Phase 2 iteration) |
| RSK-005 | WebSocket limitation | ACCEPT (HTTP polling) |

---

### 8. RESOURCE MANAGEMENT PLAN
**📄 Location:** `docs/phase-b/Resource_Management_Plan.md`

**Essence (1 sentence):**  
Allocates 7 simulated roles via RACI matrix ensuring single accountability per task.

**Aha Point:**  
> "**One 'A' per row.** Every task has exactly ONE Accountable person. Multiple Responsible people can do work, but only one person is on the hook if it fails."

**RACI Key:**
- **R**esponsible = Does the work
- **A**ccountable = Signs off (only 1 per task)
- **C**onsulted = Provides input
- **I**nformed = Needs to know

---

### 9. COMMUNICATION PLAN
**📄 Location:** `docs/phase-b/Communication_Plan.md`

**Essence (1 sentence):**  
Defines who gets what information, how often, through which channel.

**Aha Point:**  
> "**Right information to right people at right time.** Instructor gets weekly written reports. Team gets daily standups. Clinics get monthly updates. Over-communication wastes time; under-communication causes surprises."

**Key Channels:**
| Stakeholder | Frequency | Channel |
|-------------|-----------|---------|
| Instructor | Weekly | Written report |
| Team | Daily | Standup/Slack |
| Clinics | Monthly | Email update |

---

## PHASE C DOCUMENTS (Agile Simulation)

### 10. SPRINT BACKLOG
**📄 Location:** `docs/phase-c/Sprint_Backlog.md`

**Essence (1 sentence):**  
7 PBIs totaling 37 story points for 1-week Sprint with clear acceptance criteria.

**Aha Point:**  
> "**Sprint Goal > Individual PBIs.** We committed to 'core booking flow + provider job acceptance.' When PBI-05 (tracking) was blocked, Product Owner descoped it to protect Sprint Goal—not crunch to deliver everything."

**Sprint Result:** 34/37 points delivered (92%)

---

### 11. AGILE VS WATERFALL COMPARISON
**📄 Location:** `docs/phase-c/Agile_vs_Waterfall_Comparison.md`

**Essence (1 sentence):**  
Compares Schedule Management across 8 dimensions, recommending Hybrid approach.

**Aha Point:**  
> "**Waterfall for dates, Agile for features.** Clinics need M5 Week 14 commitment (Waterfall predictability). But when WebSocket broke Day 3, we needed same-day descoping (Agile adaptation). Hybrid gives both."

**Key Comparison:**
| Dimension | Waterfall | Agile |
|-----------|-----------|-------|
| Planning | 13.5 weeks upfront | 1 week at a time |
| Flexibility | Low (baseline frozen) | High (daily reprioritize) |
| Date Predictability | High | Low |
| Feature Predictability | Low | High |

---

## PHASE D DOCUMENTS (Closure)

### 12. FINAL RESEARCH REPORT
**📄 Location:** `docs/phase-d/Final_Research_Report.md`

**Essence (1 sentence):**  
12-page synthesis of PM documentation, Sprint simulation, Agile vs Waterfall analysis, and lessons learned.

**Aha Point:**  
> "**3 key lessons:** (1) Document for audience—academic needs concepts, not 650-line PMBOK manuals. (2) Daily standups 5x faster blocker detection than weekly reports. (3) Hybrid methodology balances stakeholder commitments with technical flexibility."

---

### 13. PROJECT CLOSURE REPORT
**📄 Location:** `docs/phase-d/Project_Closure_Report.md`

**Essence (1 sentence):**  
Formal project conclusion with objectives status, lessons learned, and next development direction.

**Aha Point:**  
> "**PROJECT SUCCESSFUL.** Schedule: ✅ On-time. Budget: ✅ No variance. Scope: ✅ 100% documented. Sprint: ⚠️ 92% (PBI-05 incomplete but Sprint Goal met). Key lesson: Honest retrospectives drive improvement—we openly critiqued Phase B over-engineering."

---

### 14. PRESENTATION SLIDES
**📄 Location:** `docs/phase-d/Presentation_Slides.md`

**Essence (1 sentence):**  
17 slides for 15-minute presentation with speaker allocation and Q&A preparation.

**Aha Point:**  
> "**Visual, concise, key points only.** Each slide has ONE main message. Q&A prep covers 5 critical questions: (1) Why Hybrid? (2) PBI-05 incomplete? (3) Biggest mistake? (4) Team balance? (5) AI usage?"

---

## QUICK REFERENCE: GRADING ALIGNMENT

| Grading Component | Weight | Our Documents |
|-------------------|--------|---------------|
| **Final Research Report + Document Set** | 35% | Charter, Stakeholder, WBS, Gantt, Budget, Quality, Risk, Resource, Communication + Final Report |
| **Presentation + Q&A** | 10% | Presentation Slides, Q&A prep in slides |
| **Retrospective + Closure** | 5% | Retrospectives A-D, Project Closure Report |
| **Process (Phases A-D)** | 40% | All phase submissions on-time |
| **Personal Reports + Reflection** | 10% | Week 1 reports, Week 14 reflections |

---

## ONE-PAGE CHEAT SHEET FOR Q&A

**If instructor asks about...**

| Topic | Quick Answer |
|-------|--------------|
| **Budget** | ₫449.7M bottom-up, 66.6% labor, 5.7% under Charter estimate |
| **Schedule** | 13.5 weeks, 15 critical path tasks, M1-M5 gates |
| **Scope** | 23 WBS work packages, 100% Rule applied |
| **Risk** | RSK-001 QA backup mitigated via cross-training Chính |
| **Quality** | UAT ≥90%, Lighthouse ≥90 targets, M2-M5 quality gates |
| **Sprint Result** | 34/37 points (92%), PBI-05 incomplete (WebSocket) |
| **Waterfall vs Agile** | Hybrid recommended—dates from Waterfall, features from Agile |
| **Biggest Lesson** | Phase B over-engineering (650 lines) → Phase C concise (200-300 words) |
| **AI Usage** | 70% structure / 30% human context, prompts documented |
| **Team Balance** | 34%/33%/33% across all phases, no free-riders |

---

**End of Document Set Essence**

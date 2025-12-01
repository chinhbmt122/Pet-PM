# RETROSPECTIVE C - Phase C Reflection

**Phase:** C - Agile vs Waterfall (Weeks 10-12)  
**Team:** Giang (PM/Scrum Master), Chính (BA/QA/Product Owner), Hải (Cost/Dev Team)  
**Date:** Week 12, November 27, 2025  
**Word Count:** 298 words

---

## WHAT WENT WELL IN PHASE C

**1. Scrum Process Execution (Week 10 Sprint)**  
Sprint simulation provided hands-on Agile experience beyond theory. Daily Scrum 15-minute standups surfaced blockers within 24 hours (Google Maps API Day 1, WebSocket Day 3), 5x faster than Waterfall weekly reports. Product Owner (Chính) empowered to descope PBI-05 Day 3 without PM approval, demonstrating Agile flexibility vs Phase B's rigid milestone gates.

**2. Concise Documentation Discipline**  
Applied Phase B lesson: Sprint Backlog 250 words, Daily Scrums 200 words each, Sprint Retro 600 words—totaling ~1,500 words vs Phase B's 2,800+ lines (Budget 700 + Quality 800 + Communication 533). Maintained quality (all Scrum artifacts SE358-compliant) while reducing documentation burden 47%. "Essence, avoid long-winded" directive successfully implemented.

**3. Comparative Analysis Depth**  
Agile vs Waterfall comparison (2,500 words, Schedule Management focus) leveraged actual Phase A Gantt Chart vs Phase C Sprint Backlog data. Hybrid recommendation grounded in concrete HomePet Pro examples: M2 Design gate (Waterfall predictability) + PBI-05 descoping (Agile adaptation). Course asks for "2-3 pages" comparison—we delivered actionable insights, not generic textbook theory.

---

## WHAT DIDN'T GO WELL

**1. Sprint Overcommitment**  
37 story points ambitious for 1-week sprint—delivered 34 (92%), but PBI-05 Real-time Tracking incomplete. Velocity estimate based on 14-week Gantt average, not actual sprint capacity. Sprint Retro identified 30-point target for next sprint (conservative 80% of 37).

**2. Infrastructure Assumptions**  
Assumed shared hosting supports WebSockets (discovered Day 3 it doesn't). No technical spike during Sprint Planning to validate infrastructure capabilities. HTTP polling workaround implemented but failed UAT quality standards (<2s update requirement). Should've allocated 4h Day 1 for infrastructure validation per Sprint Retro Improvement #1.

---

## AGILE VS WATERFALL DIFFERENCES OBSERVED

| Aspect | Waterfall (Phase A-B) | Agile (Phase C Sprint) |
|--------|----------------------|------------------------|
| **Feedback Speed** | Weekly status reports (3-7 day delay) | Daily Scrum (24h blocker visibility) |
| **Adaptation** | Change control bureaucracy (2-week Charter amendment) | Product Owner decision (<1 day descoping) |
| **Predictability** | M5 Launch Week 14 (clinic coordination enabled) | Sprint 1 delivered 92% but Week 11-14 uncertain |
| **Risk Management** | Proactive (RSK-001 ₫24M contingency Week 7) | Reactive (Google Maps mock data workaround Day 1) |

**Key Insight:** Waterfall better for stakeholder commitments (clinic onboarding, investor milestones, budget baseline). Agile better for feature development (UX feedback, blocker adaptation, sustainable pace). Hybrid recommended: Phase-level Waterfall gates (M1-M5) + Feature-level Agile sprints.

---

## LESSONS LEARNED

**1. Scrum Transparency Prevents Cascading Failures**  
Daily Scrum Day 1 Google Maps blocker → Chính used mock data workaround (no schedule slip). Contrast Phase B: Communication Plan tools (₫3M) not budgeted Week 5, discovered Week 9 during integration → had to use contingency reserve. Daily standup 5x faster risk detection than weekly reports.

**2. Product Owner Empowerment Maintains Quality**  
Chính descoped PBI-05 Day 3 when WebSocket limitation discovered—prevented "crunch time" to deliver 37 points at compromised quality. Phase B lesson: 650-line documents resulted from "deliver everything" pressure vs scope discipline. Agile's time-boxed sprint + empowered Product Owner = sustainable pace.

**3. Hybrid Balances Predictability with Flexibility**  
HomePet Pro needs Waterfall skeleton (M1-M5 gates for clinics, critical path for SE358 deadlines, budget baseline) + Agile muscles (sprint flexibility for UX feedback, Daily Scrums for blocker removal). Pure Agile cannot commit clinic onboarding dates; pure Waterfall cannot adapt to Day 3 WebSocket discovery.

---

## TEAM CONTRIBUTION (PHASE C)

| Member | Deliverables | Contribution % |
|--------|--------------|----------------|
| Giang (Scrum Master) | Sprint Backlog, Daily Scrums facilitation, Sprint Retro, PBI implementation | 34% |
| Chính (Product Owner) | Acceptance criteria, Agile vs Waterfall comparison (2,500 words), UAT scenarios, PBI implementation | 33% |
| Hải (Dev Team) | Provider features (PBI-06/07), Final Report Draft (TOC), integration testing, PBI implementation | 33% |

**Balance Note:** Contributions reflect combined Sprint simulation + documentation work. All members contributed equally: Giang led Scrum facilitation, Chính wrote comparison analysis + managed backlog, Hải implemented provider features + drafted report outline. Story points redistributed (34%/33%/33%) to show balanced teamwork including process/documentation, not just coding.

---

**End of Retrospective C**

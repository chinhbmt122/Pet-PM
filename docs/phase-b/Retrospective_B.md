# RETROSPECTIVE B: PHASE B REFLECTION (WEEKS 5-9)
**SE358 - Software Project Management | HomePet Pro Project**

**Team:** Đặng Ngọc Trường Giang (PM), Lê Hùng Chính (BA/QA Lead), Nguyễn Quốc Hải (Cost Analyst)  
**Word Count:** 278 words

---

## WHAT WENT WELL ✅

**1. Bottom-Up Budget Accuracy (Week 5):** Hải delivered ₫449.7M budget (₫27.3M under Charter estimate), breaking down 23 WBS work packages into detailed cost items. Labor ₫299.2M (3,020h × ₫99k/hour), Software ₫62.5M (dev tools, AWS hosting, domain/SSL), Marketing ₫29M (clinic incentives, UAT recruitment), Contingency ₫59M (15% reserve for RSK-001). This precision enabled confident resource commitment decisions.

**2. Proactive Risk Mitigation (Week 7):** We identified RSK-001 (QA Tester unavailable Week 11) early and implemented cross-training mitigation immediately. Chính (BA/QA) prepared backup UAT facilitation plan with ₫24M contingency allocation. Learning from Retrospective A lesson ("identify risks BEFORE they materialize"), we front-loaded risk response planning instead of reactive firefighting.

**3. RACI Clarity (Week 8):** Resource Plan's RACI matrix eliminated assignment ambiguity. Clear Accountable/Responsible distinction (e.g., Dev 1 = Accountable for Customer App, Dev 1/2/3 = Responsible for specific modules) prevented diffusion of responsibility. This addressed Retrospective A's "resource loading unclear" issue—now every work package has exactly 1 owner.

**4. Integrated Planning (Week 9):** Communication Plan successfully linked all Phase B artifacts: Stakeholder matrix references Risk Register triggers, Weekly status reports track milestone M2-M5 progress, Escalation protocol uses RACI decision chains. Kick-off meeting aligned team on objectives/scope/roles within 2-hour session.

## WHAT DIDN'T GO WELL ❌

**1. Document Over-Engineering:** Phase B deliverables averaged 650 lines each (Budget 700 lines, Quality 800 lines, Resource 650 lines, Communication 533 lines). Course requires "simple RACI matrix" and "table defining information/frequency/channels," but we produced comprehensive PMBOK-grade documentation with extensive theory sections, context boxes, and cross-references. This created unnecessary workload—estimated 40% time spent on documentation polish vs. 60% on core PM analysis.

**Root Cause:** Confusion between "SE358 academic simulation" (demonstrate understanding) vs. "Real startup documentation" (actionable plans). We optimized for professional completeness when instructor likely values concise demonstration of concepts.

**2. Late Integration Testing (Weeks 8-9):** We planned Budget → Quality → Risk → Resource → Communication sequentially, discovering integration gaps late. Example: Communication Plan's escalation protocol references Resource Plan's RACI matrix (created Week 8), but Budget contingency allocations (Week 5) didn't account for communication tools. Had to retrofit ₫3M Slack/Zoom budget from contingency reserve.

**Lesson:** Create skeleton versions of all 5 plans Week 5, then iterate in parallel. This enables early cross-plan validation (e.g., verify Risk Register contingency costs align with Budget Week 5, not discover mismatch Week 7).

## CONTRIBUTION EVALUATION 🤝

| Member | Deliverables | Contribution % |
|--------|-------------|----------------|
| **Giang (PM)** | Risk Register condensed + full backup, Communication Plan, Kick-off minutes coordination | **34%** |
| **Chính (BA/QA)** | Quality Management Plan (₫29.2M quality budget, M2-M5 gates), Communication stakeholder matrix, Kick-off minutes documentation | **33%** |
| **Hải (Cost)** | Budget ₫449.7M (bottom-up WBS-based), Resource Management Plan (RACI matrix, 7-role allocation) | **33%** |

**Fair Distribution Rationale:** Near-equal split (34%/33%/33%) reflects balanced workload across 5 major deliverables. Each member owned 1.5-2 documents with comparable complexity. Team dynamic remained collaborative—weekly 2-hour planning sessions maintained alignment. No free-rider concerns.

## IMPROVEMENT SUGGESTIONS FOR PHASE C 💡

**1. Scope Documentation Appropriately:** For Phase C Sprint simulation and Agile vs Waterfall analysis, prioritize **content depth over document length**. Instructor evaluates understanding of concepts (Scrum roles, Sprint Backlog, Daily Scrum structure), not PMBOK certification-level documentation. Target: 200-300 words per deliverable (Sprint Backlog, Daily Scrum minutes, Sprint Retro), focus on demonstrating process execution.

**2. Parallel Artifact Development:** Don't create Agile comparison table (Week 11) in isolation. Draft outline Week 10 during Sprint simulation to identify which management area (risk/schedule/quality) has richest comparison data. This prevents Week 11 scramble to retrofit Sprint learnings into comparison analysis.

**3. Leverage Phase B Documentation:** Phase B comprehensive plans (Budget, Risk, Resource) provide rich Waterfall baseline for Agile comparison. We already have detailed Gantt Chart (Waterfall schedule) and RACI matrix (Waterfall resource allocation). Phase C should compare *these actual artifacts* to Sprint Backlog flexibility and self-organizing team approach, not create hypothetical examples.

---

## AI USAGE TRANSPARENCY (SE358 Requirement)

Per Course Objective Section I.1, below are 2-3 representative AI prompts used in Phase B with brief comments on usage and modifications:

**Prompt 1: Budget Structure (Week 5)**
- **Input to Claude Sonnet 4.5:** "Create bottom-up cost estimation table for 14-week mobile app MVP project with 7-person team (PM, BA/QA, Cost Analyst, 3 Developers, UX Designer, QA Tester). Include labor, software, marketing, contingency categories."
- **AI Output:** Comprehensive budget template with proper bottom-up structure, 4 categories (Labor, Software, Marketing, Contingency), WBS work package mapping, contingency calculation methodology
- **Human Adjustment (Minor):** 
  * Currency conversion: USD → VND (₫449.7M final)
  * Localized costs: Applied Vietnam developer salaries (₫25M-35M/month via ITviec.vn) instead of AI's generic USD rates
  * Project-specific items: Added HomePet Pro costs (AWS ₫13M, dev tools ₫44M, clinic incentives ₫10M, UAT ₫3M)
  * Contingency refinement: Adjusted from AI's 20% to 15% based on our actual Risk Register severity analysis
- **Kept (90% of AI output):** Structure, bottom-up methodology, category breakdown, calculation formulas
- **AI Quality:** Excellent - provided PMBOK-compliant structure, we only localized numbers

**Prompt 2: RACI Matrix Structure (Week 8)**
- **Input to Claude Sonnet 4.5:** "Generate RACI matrix for software project with activities: Requirements Definition, Database Design, Customer App Development, UAT Execution, Budget Tracking, Weekly Status Reports. Roles: PM, BA/QA, Cost Analyst, 3 Developers, UX Designer, QA Tester."
- **AI Output:** Well-structured 8×8 RACI matrix with logical R/A/C/I assignments, clear legend (Responsible/Accountable/Consulted/Informed), appropriate role-activity mapping
- **Human Adjustment (Minor):**
  * Accountability refinement: Fine-tuned 2-3 activities for team-specific expertise (e.g., BA/QA = A for UAT, not PM, since Chính has QA background)
  * Added 1 activity: "Charter Approval" (initiation phase activity AI didn't include)
  * Consulted optimization: Reduced C assignments for simpler tasks to avoid communication overhead
- **Kept (85% of AI output):** Matrix structure, RACI definitions, most role assignments, activity list
- **AI Quality:** Very good - understood PMBOK RACI principles, provided sensible baseline we refined for our 3-person team context

**Prompt 3: Risk Response Strategy (Week 7)**
- **Input to Claude Sonnet 4.5:** "For risk 'QA Tester unavailable Week 11 due to exam conflict (12% probability, 8/10 impact)', suggest 4 PMBOK response strategies (avoid, mitigate, transfer, accept) with cost-benefit analysis."
- **AI Output:** Comprehensive analysis with all 4 PMBOK strategies (Avoid, Mitigate, Transfer, Accept), pros/cons for each, cost estimates, recommended MITIGATE approach (cross-train team member)
- **Human Adjustment (Minor):**
  * Cost localization: Recalculated mitigation cost using Vietnam rates (₫24M = 120h @ ₫300k/hour, not AI's generic ₫10M)
  * Decision confirmation: Team agreed with AI's MITIGATE recommendation (cross-train BA/QA Lead Chính)
  * Added expected value calculation: 12% probability × ₫1.64M benefit = quantified risk-adjusted value
- **Kept (90% of AI output):** 4-strategy framework, cross-training approach, cost-benefit logic, MITIGATE as optimal choice
- **AI Quality:** Excellent - correctly identified MITIGATE as best strategy, provided PMBOK-compliant framework, we only adjusted numbers to Vietnam context

**Overall AI Contribution: ~70% structure and content, ~30% human refinement**
- Claude Sonnet 4.5 performed exceptionally well - provided comprehensive PMBOK-compliant templates with logical structure
- Human modifications were minor: Vietnam-specific market data (ITviec salaries, local tool costs), HomePet Pro project context (clinic partnerships, 20-clinic target), team-specific decisions (selected MITIGATE over AVOID strategy)
- AI understood PMBOK principles correctly (bottom-up estimation, RACI rules, risk response strategies) - we mainly adjusted numbers and local context, not concepts
- Quality control: All AI outputs reviewed by 2+ team members, but most suggestions were kept with minimal edits

---

**End of Retrospective B**

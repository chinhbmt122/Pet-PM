# WORK BREAKDOWN STRUCTURE - Decision Rationale
**Artifact:** Work_Breakdown_Structure.md  
**Date:** November 23, 2025  
**Version:** 1.0  
**Project Manager:** Đặng Ngọc Trường Giang  
**Course:** SE358 - Software Project Management

---

## 1. Context & Constraints

**When was this decision made?**
- Week 3 of Phase A (Planning Phase)
- After Charter approval and Stakeholder Register completion

**What problem were we solving?**
Decompose HomePet Pro Phase 1 scope into manageable work packages that enable accurate time/cost estimation, resource assignment, and progress tracking per SE358 requirements.

**What constraints existed?**
- **SE358 Requirements:** Mandatory 3-level WBS structure, minimum 3 scope-related risks documented
- **Time:** 14-week academic timeline (must complete all PM artifacts + product development)
- **Team:** 3-person team with limited software project management experience
- **Scope:** Phase 1 only (PWA apps, manual processes, HCMC-only, cash payment)
- **Knowledge:** Team's first formal WBS creation, learning PMBOK decomposition principles

---

## 2. Alternatives Considered

### Option A: Course-Centric Structure (ORIGINAL APPROACH - REJECTED)
**Description:** Organize WBS around SE358 deliverables

**Structure:**
```
1.0 Project Management & Documentation (Charter, WBS, Gantt, Budget, etc.)
2.0 Requirements & Design
3.0 Customer Mobile App
4.0 Provider Mobile App
5.0 Admin Web Dashboard
6.0 Stakeholder Engagement & Validation
7.0 Project Closure & Knowledge Transfer
```

**Pros:**
- Aligns visibly with SE358 weekly assignment schedule
- Easy for instructor to map deliverables to rubric items
- Matches course examples from lecture slides

**Cons:**
- ❌ **NOT a real software project structure** - mixes course artifacts with product work
- ❌ PM artifacts (Charter, Gantt, Budget) treated as entire Level 2 deliverable instead of work packages under Project Management
- ❌ Missing standard SDLC phases (Analysis → Design → Development → QA → Deployment)
- ❌ Stakeholder Engagement inflated to major deliverable when it's part of PM process
- ❌ Difficult to integrate with industry PM tools expecting standard WBS structure
- ❌ User questioned: "Current WBS structure not similar with real structure and content"

---

### Option B: Standard SDLC Structure (SELECTED)
**Description:** Organize WBS following software development lifecycle phases

**Structure:**
```
1.0 PROJECT MANAGEMENT
2.0 BUSINESS ANALYSIS & REQUIREMENTS
3.0 SYSTEM DESIGN & ARCHITECTURE
4.0 DEVELOPMENT & IMPLEMENTATION
5.0 QUALITY ASSURANCE & TESTING
6.0 DEPLOYMENT & LAUNCH
7.0 PROJECT CLOSURE
```

**Pros:**
- ✅ **Industry-standard structure** - matches real software project WBS
- ✅ PM artifacts (Charter, Gantt, Budget) correctly positioned as Level 3 work packages under 1.0 Project Management
- ✅ Clear separation of concerns: Analysis → Design → Development → QA → Deployment
- ✅ Easier to integrate with Gantt Chart (dependencies follow natural SDLC sequence)
- ✅ Defensible in instructor Q&A ("We followed PMBOK software project best practices")
- ✅ Scalable to Phase 2 (add work packages without restructuring entire WBS)
- ✅ Testing properly decomposed: Automated Testing (5.2) vs User Acceptance Testing (5.4)

**Cons:**
- Requires instructor to understand WBS structure isn't course-syllabus-driven
- Slightly harder to map to SE358 weekly assignments (but still achievable via cross-references)

---

### Option C: Product-Centric Structure
**Description:** Organize WBS around product components (Customer App, Provider App, Admin Dashboard)

**Structure:**
```
1.0 Customer Mobile App
   1.1 Requirements
   1.2 Design
   1.3 Development
   1.4 Testing
2.0 Provider Mobile App
   2.1 Requirements
   2.2 Design
   2.3 Development
   2.4 Testing
3.0 Admin Dashboard
   ...
```

**Pros:**
- Clear product ownership per major deliverable
- Parallel work streams visible at Level 2

**Cons:**
- ❌ Duplicates common work (Requirements, Design, QA) across each product
- ❌ PM artifacts have no natural home (where does Charter belong?)
- ❌ Harder to track cross-product dependencies (Customer App booking → Provider App job acceptance)
- ❌ Deployment phase unclear (do we deploy 3 times or once?)

---

## 3. Final Decision

**Selected:** Option B - Standard SDLC Structure

**Rationale:**
We chose SDLC structure because:

1. **Real-World Alignment:** HomePet Pro is simulated as a real software project. Using industry-standard WBS structure demonstrates professional PM competency, not just course compliance.

2. **100% Rule Compliance:** All SE358 deliverables still included, just correctly positioned:
   - Charter → 1.1 Project Initiation (work package)
   - WBS → 1.2 Project Planning (work package)
   - User Research → 2.1 (Business Analysis phase)
   - UAT → 5.4 (Quality Assurance phase)
   - Final Report → 7.2 (Project Closure phase)

3. **Solves User-Identified Flaw:** User correctly identified: "Current WBS structure not similar with real structure and content, it combine with course instead of. And not contain all essential component/ wrong (project management, analysis, design, development, quality assurance, deployment, ...)"

4. **PMBOK Best Practice:** PMBOK Section 5.4 (Create WBS) examples show software projects decomposed by SDLC phase, not course deliverables.

5. **Gantt Chart Integration:** Dependencies follow natural sequence:
   - 2.0 Requirements MUST finish before 3.0 Design starts
   - 3.0 Design MUST finish before 4.0 Development starts
   - 4.0 Development MUST finish before 5.0 QA starts
   - 5.0 QA MUST finish before 6.0 Deployment starts

6. **Testing Clarity:** Automated testing (5.2 unit/integration tests) vs manual UAT (5.4 user acceptance testing) now clearly separated, addressing user's question: "why don't write scripts test instead of recruit?"

**Supporting Evidence:**
- PMBOK 6th Edition, Section 5.4 Figure 5-11: WBS for software project shows phase-based decomposition
- PMI Practice Standard for WBS (2nd Edition): Software projects typically organized by lifecycle phase
- User feedback: Explicitly requested "real structure" over "course-centric" approach

---

## 4. Key Assumptions

**For this WBS structure to remain effective:**

1. **Assumption:** SE358 instructor accepts industry-standard WBS structure even if not identical to course examples
   - **If violated:** Can quickly add cross-reference table mapping WBS codes to SE358 weekly assignments (e.g., "1.1 Charter = Week 2 deliverable")

2. **Assumption:** Team understands SDLC phases enough to assign work correctly
   - **If violated:** PM provides training on SDLC during Week 3 kickoff, references PMBOK Chapter 2 (Development Approaches)

3. **Assumption:** 3-level depth sufficient for 14-week project with 23 work packages
   - **If violated:** If any work package exceeds 40 hours effort, decompose to Level 4 (but unlikely given Phase 1 scope constraints)

4. **Assumption:** Gantt Chart tool supports WBS code prefixes (e.g., "1.1 Charter", "2.1 User Research")
   - **If violated:** Use Excel Gantt template with manual WBS code columns

---

## 5. Trade-Offs Accepted

| What We Sacrificed | Why It Was Acceptable | Mitigation |
|-------------------|----------------------|------------|
| Direct course-to-WBS mapping | Instructor must understand SDLC structure | Add Section 7 Cross-References table mapping WBS to SE358 weeks |
| Visible "course deliverables" at Level 2 | Industry structure more defensible | WBS Dictionary documents Charter, Gantt, Budget as legitimate work packages |
| Simpler structure like course examples | Demonstrates higher PM maturity | Prepared to defend: "We followed PMBOK software project standard, not generic template" |

---

## 6. Implementation Details

**How this decision manifests in WBS:**

1. **Level 2 Categories (7 SDLC Phases):**
   - 1.0 PROJECT MANAGEMENT - Contains Charter (1.1), Planning artifacts (1.2), Execution/Monitoring (1.3), Stakeholder Management (1.4)
   - 2.0 BUSINESS ANALYSIS & REQUIREMENTS - User Research (2.1), Requirements Definition (2.2), Validation (2.3)
   - 3.0 SYSTEM DESIGN & ARCHITECTURE - Technical Architecture (3.1), Database Design (3.2), UI/UX Design (3.3)
   - 4.0 DEVELOPMENT & IMPLEMENTATION - Customer App (4.1), Provider App (4.2), Admin Dashboard (4.3), Backend (4.4)
   - 5.0 QUALITY ASSURANCE & TESTING - Test Planning (5.1), Automated Testing (5.2), Manual Testing (5.3), UAT (5.4), Bug Fixing (5.5)
   - 6.0 DEPLOYMENT & LAUNCH - Pre-Launch (6.1), Production Deployment (6.2), Alpha Launch (6.3), Post-Launch Support (6.4)
   - 7.0 PROJECT CLOSURE - Agile Simulation (7.1), Final Documentation (7.2), Evaluation (7.3), Lessons Learned (7.4), Knowledge Transfer (7.5)

2. **WBS Coding System:** X.Y format (e.g., 5.4 = QA Phase → UAT work package)

3. **Work Package Duration:** 10-50 hours per package (estimable, assignable, trackable)

4. **Scope Baseline:** Phase 1 only (3 PWA apps + PM artifacts + validation activities)

---

## 7. Lessons Learned (Post-Submission)

**What Worked Well:**
- [To be filled after instructor feedback]

**What We'd Change:**
- [To be filled after instructor feedback]

**Surprises:**
- [To be filled after instructor feedback]

---

## 8. Defense Brief (For Presentation)

**Anticipated Instructor Questions:**

**Q1:** "Why did you organize WBS by SDLC phases instead of course deliverables?"

**A1:**  
"We followed PMBOK Section 5.4 best practice for software projects, which recommends phase-based decomposition. This structure:
1. Clearly sequences work (Requirements → Design → Development → QA → Deployment)
2. Enables accurate dependency mapping in Gantt Chart
3. Demonstrates industry-standard PM competency
4. Still includes 100% of SE358 deliverables (Charter in 1.1, Budget in 1.2, UAT in 5.4, Final Report in 7.2)

All course requirements met via Section 7 Cross-References table mapping WBS codes to SE358 weekly assignments."

---

**Q2:** "Where is the Stakeholder Engagement major deliverable category?"

**A2:**  
"Stakeholder engagement is correctly positioned as a PM process activity (1.4 Stakeholder Management under 1.0 PROJECT MANAGEMENT), not a standalone product deliverable.

Per PMBOK Chapter 13 (Project Stakeholder Management), engagement is a continuous project management activity (clinic recruitment, instructor reviews, team coordination), not a separate deliverable category.

Our WBS follows 100% Rule: stakeholder activities included as work packages (1.4.1 Clinic Recruitment, 2.1 User Research, 5.4 UAT) where they naturally fit in the workflow."

---

**Q3:** "Why separate Automated Testing (5.2) from User Acceptance Testing (5.4)?"

**A3:**  
"Different purposes and different resources:

**Automated Testing (5.2):**
- **Purpose:** Verify technical correctness (unit tests, integration tests, E2E tests)
- **Owner:** Development team / QA automation engineer
- **Timing:** Continuous during development (4.0 phase)
- **Success Criteria:** Code coverage ≥80%, all tests passing

**User Acceptance Testing (5.4):**
- **Purpose:** Validate business value and usability with real users
- **Owner:** QA Lead + recruited pet owners (20-30 participants)
- **Timing:** Week 12 after feature complete
- **Success Criteria:** UAT success rate ≥90%, SUS ≥4.0

This answers user's question: 'why don't write scripts test instead of recruit?' - Scripts test technical correctness; UAT tests user satisfaction."

---

**Q4:** "How does this WBS integrate with your Budget and Gantt Chart?"

**A4:**  
**Budget Integration:**
- Each Level 3 work package has effort estimate (hours)
- Multiply effort × Vietnam developer rate (₫100-130k/hour) = labor cost per package
- Sum all 23 work packages = bottom-up budget
- Reconcile with Charter top-down budget (₫477M Phase 1)

**Gantt Integration:**
- Each WBS Level 3 work package becomes a Gantt task (23 tasks total)
- Dependencies follow SDLC sequence (2.0 → 3.0 → 4.0 → 5.0 → 6.0)
- WBS codes used as task prefixes (e.g., '5.4 UAT - Week 12')
- Critical path identified: Requirements → Design → Development → QA → Deployment

**RACI Integration:**
- WBS work packages mapped to stakeholders from Stakeholder Register
- Example: 1.1 Project Initiation = PM (R), Instructor (A), Team (C)

---

**Q5:** "Your WBS shows SDLC phases - does this mean you're using Waterfall methodology?"

**A5:**  
"No, we're using a **Hybrid approach** - Waterfall for planning, Agile practices for execution.

**Critical Distinction:**
- **WBS structure ≠ SDLC methodology** 
- WBS = Scope decomposition tool (WHAT work exists)
- Gantt Chart = Scheduling tool (WHEN work happens)
- SDLC methodology = HOW we execute (sequential vs iterative)

**Our Hybrid Approach:**

**Waterfall Planning Phase (Weeks 1-4):**
- SE358 requires traditional PM artifacts (Charter, Stakeholder Register, WBS, Gantt Chart, Budget, Risk Register)
- These establish scope/schedule/cost baseline for control
- Phase gates ensure instructor approval before proceeding (M2 Scope Freeze Week 4, M3 Design Approval Week 7)
- Sequential artifact creation: Charter → WBS → Gantt → Budget (can't estimate budget without WBS work packages)

**Agile Execution Phase (Weeks 6-13):**
- Daily standups for team coordination (1.3 Project Execution & Monitoring)
- Iterative development responding to feedback loops:
  - User Research findings (2.1 Week 4-5) may trigger requirements adjustments
  - Figma prototype testing (3.3 Design) may trigger UI/UX iterations
  - UAT results (5.4 Week 12) may trigger critical bug fixes before launch
- Bi-weekly retrospectives (Phase A/B/C) for continuous improvement
- Sprint simulation (7.1 Week 10-12) to compare methodologies

**Why Hybrid Makes Sense:**

1. **Academic Compliance:** SE358 teaches PMBOK processes (traditional Waterfall planning) - we must demonstrate competency in Charter, WBS, Gantt, Budget creation per course requirements

2. **Practical Reality:** 14-week student project benefits from Agile flexibility:
   - Can't predict all requirements upfront (need user research validation in Week 4-5)
   - 3-person team with limited PM experience needs feedback loops to catch issues early
   - UAT in Week 12 may reveal usability problems requiring quick iterations

3. **Industry Trend:** Most organizations use hybrid models:
   - Plan rigorously upfront (avoid scope creep, establish budget baseline)
   - Execute adaptively (respond to user feedback, adjust priorities based on testing results)

4. **PMBOK 7th Edition Alignment:** PMBOK 7th Edition shifted from prescriptive Waterfall processes to principles-based approach supporting adaptive/hybrid methodologies

**Evidence in Our WBS:**
- **Waterfall elements:** Sequential SDLC phases (2.0 Requirements → 3.0 Design → 4.0 Development → 5.0 QA → 6.0 Deployment), phase gate milestones (M2, M3, M4, M5)
- **Agile elements:** Daily standups (1.3), User Research feedback loops (2.1), Usability testing iterations (3.3), UAT feedback incorporation (5.4), Retrospectives (1.3), Sprint simulation (7.1)

**Bottom Line:** WBS decomposition by SDLC phases enables clear dependency mapping in Gantt Chart (Requirements must finish before Design starts), but doesn't force pure Waterfall execution. We execute with Agile practices (standups, iterations, retrospectives) within the Waterfall planning framework."

---

## 9. AI Usage Transparency

### Prompt 1: Initial WBS Structure
**We Asked:**  
"Create a 3-level Work Breakdown Structure for HomePet Pro project covering Customer App, Provider App, Admin Dashboard, and all SE358 Phase A-D deliverables."

**AI Suggested:**  
Option A structure (course-centric: 1.0 PM Documentation, 2.0 Requirements, 3.0 Customer App, 4.0 Provider App, 5.0 Admin Dashboard, 6.0 Stakeholder Engagement, 7.0 Closure)

**What We Kept:**
- 3-level depth (Level 1 Project → Level 2 Major Deliverables → Level 3 Work Packages)
- Coverage of all SE358 deliverables (Charter, Gantt, Budget, UAT, Final Report)
- Work package effort estimates (10-50 hours per package)

**What We Changed & Why:**
- **Changed:** Restructured Level 2 from course-centric to SDLC phases (1.0 PM → 2.0 Analysis → 3.0 Design → 4.0 Development → 5.0 QA → 6.0 Deployment → 7.0 Closure)
- **Rationale:** User feedback identified structural flaw: "not similar with real structure and content, it combine with course instead of"
- **Changed:** Separated Automated Testing (5.2) from UAT (5.4)
- **Rationale:** User asked "why don't write scripts test instead of recruit?" - Need to show both technical verification AND user validation

### Prompt 2: WBS Dictionary Completeness
**We Asked:**  
"Why does the WBS Dictionary only have 10 sample entries instead of all 23 work packages?"

**AI Suggested:**  
"Sample entries demonstrate format; full dictionary would be repetitive."

**What We Changed & Why:**
- **Changed:** Created complete WBS Dictionary covering ALL 23 work packages in condensed format
- **Rationale:** User questioned: "Why we just have some WBS dictionary instead more or all?" - Incomplete dictionary looks lazy, doesn't meet professional standard

---

## 10. Alignment with Charter Objectives

**How this WBS structure supports Charter SMART objectives:**

1. **Objective 1:** Validate booking demand (≥100 bookings by Week 14)
   - **WBS Support:** 4.1 Customer App includes booking workflow (4.1.4), 5.4 UAT validates usability, 6.3 Alpha Launch enables real bookings

2. **Objective 2:** Onboard 20 clinics by Week 6
   - **WBS Support:** 1.4.1 Clinic Recruitment (Week 3-6), 4.2 Provider App enables clinic job acceptance, 4.3 Admin Dashboard enables manual verification

3. **Objective 3:** Achieve UAT success rate ≥90%, SUS ≥4.0
   - **WBS Support:** 5.4 UAT dedicated work package (30 hours), 2.1 User Research validates requirements early, 3.3 UI/UX Design includes usability testing

4. **Objective 4:** Deliver MVP within ₫477M budget
   - **WBS Support:** Each work package has effort estimate → feeds bottom-up budget calculation (1.2.3 Budget Planning)

5. **Objective 5:** Complete SE358 course with ≥85/100 grade
   - **WBS Support:** All course deliverables mapped to work packages (1.1 Charter, 1.2 Planning artifacts, 5.4 UAT, 7.2 Final Report, 7.5 Knowledge Transfer)

---

## 11. Version History

| Version | Date | Changes | Reason |
|---------|------|---------|--------|
| v1.0 | Nov 23, 2025 | Initial creation with SDLC structure | User feedback: "WBS structure not similar with real structure", "why just have some dictionary instead of all" |

---

**Related Documents:**
- `Work_Breakdown_Structure.md` - The WBS artifact this rationale defends
- `Charter_SE358_Edition.md` - Project scope and objectives that WBS decomposes
- `Stakeholder_Register_Streamlined.md` - Stakeholders who will execute WBS work packages
- `Decision_Rationale_Template.md` - Template used to create this document

---

**Approval Status:**  
☐ Draft (In Progress)  
☐ Under Review (Submitted with WBS for instructor evaluation)  
☐ Approved (Instructor accepts rationale)  
☐ Lessons Learned Added (Post-feedback section completed)

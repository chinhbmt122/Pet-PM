# PERSONAL REFLECTION
## Lê Hùng Chính - BA/QA Lead

**Course:** SE358 - Software Project Management  
**Project:** HomePet Pro  
**Date:** Week 14, December 2025

---

## 1. KNOWLEDGE AND SKILLS LEARNED

### Business Analysis Competencies

**Requirements Validation** was my primary learning. Creating the Stakeholder Register forced me to think beyond "what features to build" to "who needs what information and why." The power/interest matrix revealed that clinic partners (high power, high interest) require different communication than end-user pet owners (low power, high interest).

**SMART Objectives** definition in the Charter taught me precision. "Improve user experience" became "Achieve ≥90% UAT success rate by Week 12"—measurable, time-bound, and verifiable. This clarity guided all subsequent planning.

### Quality Assurance Skills

**Quality Planning** in Phase B connected standards to activities. Defining UAT ≥90%, PWA Lighthouse ≥90, and Unit Test ≥80% coverage created concrete gates. M2-M5 milestone checkpoints ensured quality wasn't an afterthought.

**Testing Strategy** design taught me sequencing: Unit tests (Week 8-10) → Integration tests (Week 10-11) → UAT (Week 12). Each phase catches different defect types.

### Product Owner Role (Phase C)

**Backlog Prioritization** was challenging. With 37 story points and 7 PBIs, I had to sequence dependencies (PBI-04 Booking required PBI-01 Authentication). The MoSCoW method helped—real-time tracking (PBI-05) became "Should have" vs "Must have" booking flow.

**Descoping Decision** Day 3 was my most significant PO action. When WebSocket limitation emerged, I had authority to descope without PM approval. This Agile empowerment contrasted sharply with Waterfall change control bureaucracy.

---

## 2. GROUP WORK EXPERIENCE

### Strengths
- **Cross-functional learning:** Working with Giang (PM) on schedule and Hải (Cost) on budget gave me holistic project view
- **Respectful challenge:** When Giang proposed aggressive 37-point Sprint, I raised concern but deferred to team consensus—then documented lesson in retrospective
- **Quality advocacy:** Pushed for "Deployed to staging + UAT tested" in Definition of Done after PBI-05 incident

### Limitations
- **Over-documentation tendency:** Contributed to Phase B 650+ line documents. My QA instinct for thoroughness conflicted with "simple" requirement
- **Late API request:** Should have flagged Google Maps dependency Week 8, not Week 9

### Conflict Handling
Day 3 WebSocket decision created tension—Hải wanted to attempt HTTP polling workaround; I preferred clean descoping. We compromised: descope real-time tracking but attempt polling for demo purposes. Both perspectives had merit; solution honored both.

---

## 3. AI USAGE METHOD

### What AI Supported
- **Quality Plan structure:** AI provided testing checklist template aligned with PMBOK quality management
- **Risk response strategies:** Avoid/Mitigate/Transfer/Accept framework with examples
- **User story format:** "As a [user], I want [feature], so that [benefit]" consistency

### Limitations Encountered
- **No domain knowledge:** AI didn't understand Vietnam pet care market—I added HCMC clinic data, ₫VND pricing
- **Generic acceptance criteria:** AI's "user can login" became "user authenticates via phone OTP within 30 seconds, receives 6-digit code via Firebase"
- **Over-complexity:** AI suggested enterprise-grade QA processes; I scaled to 3-person academic team reality

### Adjustment Process
For Sprint Backlog, AI generated generic PBI format. I added:
- HomePet-specific acceptance criteria (clinic verification, provider license check)
- Story point estimates based on team capacity discussion
- Dependencies discovered during Sprint Planning (PBI-04 → PBI-01)

---

## 4. PERSONAL DEVELOPMENT PLAN

### Short-term (Next 6 months)
1. **ISTQB Foundation:** Formalize QA knowledge with certification
2. **User research skills:** Learn interview techniques for O1 (10-15 user interviews) if HomePet Pro continues
3. **Agile BA:** Study Product Owner certification (CSPO) requirements

### Long-term (1-2 years)
1. **BA/QA hybrid role:** Position myself at requirements-quality intersection in industry
2. **Domain expertise:** Deep dive into healthcare/pet care vertical for specialized BA work
3. **Automation awareness:** Understand test automation enough to specify requirements for QA engineers

### Specific Actions
- Complete "Business Analysis Fundamentals" on LinkedIn Learning
- Practice user story writing with side projects
- Join QA community meetups in HCMC

---

## 5. KEY TAKEAWAY

*"Quality is not a phase—it's a mindset that permeates every decision."*

Phase B taught me that quality planning isn't just "testing at the end." Defining UAT criteria Week 6 shaped how we wrote user stories Week 10. When I descoped PBI-05, quality standards (real-time <2s update) informed the decision—HTTP polling's 5s delay failed the standard.

The No Man's Sky case study (my Week 1 personal report) warned against shipping without validation. HomePet Pro's 92% Sprint velocity with quality gates honored is better than 100% with technical debt.

---

**Word Count:** ~750 words  
**Prepared By:** Lê Hùng Chính  
**Student ID:** [Student ID]  
**Date:** Week 14, December 2025

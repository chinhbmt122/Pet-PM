# Decision Rationale Template
**For Use In:** All Phase A-D Artifacts  
**Purpose:** Capture WHY decisions were made, not just WHAT was decided  
**Course:** SE358 - Software Project Management

---

## 📘 How to Use This Template

**When to Create Decision Rationale:**
1. ✅ After making ANY significant scope/approach/methodology choice
2. ✅ When you select between 2+ viable alternatives
3. ✅ When deviating from standard PM practices or course examples
4. ✅ Before submitting artifact (embed in Section 3 of deliverable)

**Where to Place:**
- **Option A (Recommended):** Embed directly in artifact as "Section 3: Decision Rationale"
- **Option B:** Create standalone file in `/docs/decision-logs/` and reference in artifact

**Defense Strategy:**
When professor asks "Why did you...?" → Your answer is ALREADY WRITTEN in the artifact

---

## 🎯 Template Structure

```markdown
# [ARTIFACT NAME] - Decision Rationale

## 1. Context & Constraints
**When was this decision made?**
- [Week X of project]
- [Phase A/B/C/D]

**What problem were we solving?**
- [Brief description of the challenge/requirement]

**What constraints existed?**
- Time: [e.g., 14-week academic timeline]
- Resources: [e.g., 3-person team, no budget]
- Requirements: [e.g., SE358 rubric mandates X]
- Technical: [e.g., no access to government APIs]
- Knowledge: [e.g., team's first PM project simulation]

---

## 2. Alternatives Considered

### Option A: [Name of Alternative 1]
**Description:** [What this approach entailed]

**Pros:**
- ✅ [Advantage 1]
- ✅ [Advantage 2]

**Cons:**
- ❌ [Disadvantage 1]
- ❌ [Disadvantage 2]

**Estimated Effort:** [Time/complexity]

---

### Option B: [Name of Alternative 2]
**Description:** [What this approach entailed]

**Pros:**
- ✅ [Advantage 1]

**Cons:**
- ❌ [Disadvantage 1]

**Estimated Effort:** [Time/complexity]

---

### Option C: [Name of Alternative 3] (if applicable)
**Description:** [What this approach entailed]

**Pros:**
- ✅ [Advantage 1]

**Cons:**
- ❌ [Disadvantage 1]

---

## 3. Decision Made

### ✅ Selected Approach: [Option X - Name]

**Primary Rationale:**
[1-2 paragraph explanation of WHY this was the best choice given context]

Example:
> "We selected Option B (Bottom-up Cost Estimation) over Option A (Analogous) because our team lacks historical project data for analogous estimates. Bottom-up allows us to estimate each WBS work package independently based on market research for developer hourly rates and AWS pricing, providing defensible numbers during presentation Q&A."

**Supporting Evidence:**
- **Data Point 1:** [Quantitative support - e.g., market research showing X]
- **Data Point 2:** [Course requirement alignment - e.g., SE358 rubric values Y]
- **Data Point 3:** [Expert input - e.g., instructor feedback suggested Z]

**Alignment with Project Objectives:**
- How this decision supports Charter SMART objectives
- Connection to Phase 1 scope priorities

---

## 4. Key Assumptions

**For this decision to remain valid, the following MUST be true:**

1. **Assumption 1:** [e.g., Vietnam market rates remain stable within ±10%]
   - **If violated:** [What we'd do - e.g., update cost baseline, trigger change request]

2. **Assumption 2:** [e.g., Team maintains 3 members throughout project]
   - **If violated:** [What we'd do - e.g., re-allocate RACI, adjust WBS assignments]

3. **Assumption 3:** [e.g., Instructor accepts cash-only payment model for Phase 1]
   - **If violated:** [What we'd do - e.g., add payment integration to scope, extend timeline]

---

## 5. Trade-Offs Accepted

**What we gave up by choosing this approach:**

| What We Sacrificed | Why It Was Acceptable | Mitigation Plan |
|-------------------|----------------------|----------------|
| [e.g., Payment integration in Phase 1] | [e.g., Focus on booking workflow validation first] | [e.g., Architecture designed to add payment in Phase 2] |
| [e.g., Multi-city launch] | [e.g., Single-city allows intensive QA] | [e.g., Database schema includes city_id for future expansion] |

**Technical Debt Acknowledged:**
- [e.g., Manual provider verification instead of API integration]
- **Cost to Address Later:** [e.g., ₫200M in Phase 2]
- **Why Deferring is Smart:** [e.g., No government API available yet; manual cheaper for 20 providers]

---

## 6. Reversibility Assessment

**Can we change this decision later?**

- ☐ **IRREVERSIBLE** - This decision locks us in (e.g., database technology choice)
- ☑ **HIGH COST TO REVERSE** - Major rework required (e.g., WBS restructure affects Gantt/Budget)
- ☐ **MEDIUM COST** - Affects 2-3 artifacts (e.g., switching PM tool mid-project)
- ☐ **LOW COST** - Easy to adjust (e.g., changing meeting day/time)

**If we need to reverse:**
1. Trigger: [What event would force reconsideration]
2. Process: [How we'd handle the change - e.g., change request to instructor]
3. Impact: [Which artifacts require updates]

---

## 7. Success Metrics

**How will we know if this decision was correct?**

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| [e.g., Budget accuracy] | [±10% variance] | [Compare estimated vs. market research data] |
| [e.g., WBS completeness] | [95% of work captured] | [Retrospective: Did we miss major tasks?] |
| [e.g., Professor approval] | [85+ score on artifact] | [Grading rubric evaluation] |

**Validation Timeline:**
- **Immediate:** [e.g., Instructor approves Charter in Week 2]
- **Mid-Project:** [e.g., Phase B retrospective confirms approach working]
- **Final:** [e.g., Presentation Q&A demonstrates defensibility]

---

## 8. Lessons Learned (Post-Decision Reflection)

**This section is filled out AFTER completing the artifact:**

### What Worked Well:
- ✅ [Insight 1 - e.g., Bottom-up estimation made Q&A easy to defend]
- ✅ [Insight 2]

### What Was Challenging:
- ⚠️ [Challenge 1 - e.g., Finding Vietnam market rate data took longer than expected]
- ⚠️ [Challenge 2]

### If We Did This Again:
- 🔄 [Change 1 - e.g., Start market research earlier, in Week 1 not Week 4]
- 🔄 [Change 2]

### Unexpected Outcomes:
- 💡 [Surprise 1 - e.g., Instructor asked about contingency buffer, we were prepared]
- 💡 [Surprise 2]

---

## 9. AI Usage Transparency (If Applicable)

**If AI tools were used to inform this decision:**

### Prompt 1:
**We Asked:**
> "[Exact prompt text]"

**AI Suggested:**
> [Summary of AI output - 2-3 sentences]

**What We Kept:**
- [Specific element 1 - e.g., AI's 3-level WBS structure recommendation]

**What We Changed & Why:**
- [Edit 1 - e.g., AI suggested 5 levels, we simplified to 3 for manageable scope]
- **Rationale:** [e.g., SE358 focuses on PM process not technical depth]

### Prompt 2: (if applicable)
[Repeat structure]

---

## 10. Defense Brief (For Presentation)

**Anticipated Professor Questions:**

**Q1:** "Why did you choose [X approach] instead of [Y]?"
**A1:** 
> [Your 30-second prepared answer with supporting data]
> 
> Example: "We chose bottom-up cost estimation because our team lacks historical data for analogous estimates. We researched Vietnam developer market rates (₫40-60/hour for mid-level) and AWS hosting costs (₫2M/month for similar apps). This gives us defensible numbers traceable to public sources like TopDev salary surveys."

**Q2:** "What if [assumption] turns out to be wrong?"
**A2:**
> [Your contingency plan]
>
> Example: "If market rates change by >10%, we have contingency reserve (15% of budget) to absorb variances. For changes >15%, we'd trigger a change request following the process in our Scope Management Plan (Section X)."

**Q3:** "How does this decision align with PMBOK best practices?"
**A3:**
> [Your methodology citation]
>
> Example: "This follows PMBOK's Estimate Costs process (Section 7.2), specifically the Bottom-up Estimating technique. We decomposed work to Level 3 WBS, estimated each package independently, then aggregated. This is industry standard for projects without historical data."

---

## ✅ Review Checklist

Before finalizing decision rationale, verify:

- [ ] All alternatives seriously considered are documented (not just the chosen one)
- [ ] Rationale is data-backed, not just opinion ("because we felt like it")
- [ ] Assumptions are explicitly stated and testable
- [ ] Trade-offs acknowledged honestly (no "perfect solution" claims)
- [ ] Success metrics are measurable and have validation timeline
- [ ] Defense brief answers are <1 minute each (concise)
- [ ] AI usage is transparent with specific prompts and edits noted

---

## 📎 Cross-References

**Related Artifacts:**
- [Link to primary deliverable where this decision is embedded]
- [Link to other decisions that depend on or influenced this one]

**Referenced in:**
- [List artifacts that cite this decision - e.g., Budget cites WBS decomposition logic]

---

**Template Version:** 1.0  
**Last Updated:** November 22, 2025  
**Created By:** BMad Master Agent (PM Team Facilitation)
```

---

## 🎓 Example Use Case

**Artifact:** Phase A - Work Breakdown Structure (WBS)

**Decision:** Why decompose to exactly 3 levels, not 2 or 4?

**Rationale Excerpt:**
> **Context:** SE358 course requires manageable WBS for 14-week simulation. Team has limited PM experience.
>
> **Alternatives:**
> - 2 levels: Too high-level, can't estimate time accurately
> - 3 levels: Balance detail vs complexity
> - 4 levels: Over-engineering for academic simulation
>
> **Decision:** 3 levels allows atomic work packages (8-40 hour estimates) while staying manageable for 3-person team.
>
> **Assumption:** If project scope expands beyond 200 total work hours, we'd add Level 4 for large packages only.

---

**Next Steps After Creating This File:**
1. Copy template for each major artifact
2. Fill out Sections 1-7 BEFORE submitting artifact
3. Fill out Section 8 (Lessons Learned) AFTER receiving feedback
4. Reference in Phase D final report: "Our decision-making process matured across phases as shown in embedded rationales..."

# Charter Decision Rationale - SE358 Edition
**Artifact:** Project Charter v4.0  
**Date:** November 23, 2025  
**Team:** HomePet Pro - SE358 Project Management  
**Purpose:** Document WHY key strategic decisions were made and HOW to defend them in academic presentation

---

## 📘 DEFENSE STRATEGY OVERVIEW

**Core Principle:** Distinguish between **real data**, **calculated estimates**, and **assumptions requiring validation**

**When Instructor Asks:** "How do you know X?"

**Your Answer Framework:**
1. **If Real Data:** "That figure comes from [Source]. I verified it by [Method]."
2. **If Calculated Estimate:** "I used [Methodology] to calculate this. The formula is [X]. I would validate it in Phase 1 by [Method]."
3. **If Assumption:** "That's a hypothesis requiring validation. My validation plan is [Method]. If it's wrong, my mitigation strategy is [Plan]."

---

## 1. DECISION: Why Professional Services Only (Forever)?

### Context & Problem
Charter Section 4, Decision 1 positions HomePet Pro as "100% certified professionals" across all phases, rejecting gig economy expansion in Phase 2.

### Alternatives Considered

**Option A: Gig Economy Expansion (Phase 2)**
- **Description:** Add pet walkers, sitters (unlicensed) in Phase 2 for faster growth
- **Pros:** ✅ Lower provider costs, ✅ Faster liquidity (more providers = more supply)
- **Cons:** ❌ Dilutes trust positioning, ❌ Lower LTV (commodity service), ❌ Brand confusion
- **Estimated Unit Economics:** 10-15% commission, ₫500K customer LTV, 40%/year provider churn

**Option B: Professional Services Only (CHOSEN)**
- **Description:** Expand into adjacent certified services (physiotherapy, behavioral training, dental, nutrition)
- **Pros:** ✅ Maintains trust positioning, ✅ 3x higher LTV (₫3-5M), ✅ Defensible moat (certification barrier)
- **Cons:** ❌ Slower provider onboarding (certification checks), ❌ Smaller addressable market initially
- **Estimated Unit Economics:** 20-25% commission, ₫3-5M customer LTV, 15%/year provider churn

### Decision Made: Option B (Professional Services Only)

**Primary Rationale:**
Market research shows "Stranger Danger" fear is #1 barrier for home medical services. Maintaining 100% certification standard creates clear brand differentiation: "We are the Volvo of pet care (safe), not the Grab of pet care (fast/cheap)." Unit economics favor professional services: 3x higher LTV (₫3-5M vs ₫500K) justifies higher customer acquisition costs.

**Supporting Evidence:**
- **Data Point 1:** Vietnam pet physiotherapy market has <5 certified providers (HCMC) vs 500+ uncertified trainers → underserved professional segment
- **Data Point 2:** NFX Guild marketplace benchmarks show professional service platforms (Zocdoc, Thumbtack Pro) achieve 2-3x higher take rates (20-25%) than gig platforms (10-15%)
- **Data Point 3:** Brand coherence compounds over time → Airbnb failed to expand into "Airbnb for Services" because brand meant "peer-to-peer housing," not "professional marketplace"

**Defense Q&A:**

**Q: "Why not chase faster growth with gig economy?"**  
**A:** "We prioritized defensible economics over growth velocity. Professional services yield ₫3-5M customer LTV vs ₫500K for gig services—that 6x difference justifies slower provider onboarding. This follows Reid Hoffman's principle: 'Blitzscaling without unit economics leads to WeWork, not Airbnb.'"

**Q: "How do you know customers will pay 20-30% premium?"**  
**A:** "That's a hypothesis requiring validation in Phase 1. Our validation plan: user interviews Week 4-5 with 10-15 premium pet owners testing price sensitivity. Success criteria: ≥70% accept quoted prices. If hypothesis fails, our mitigation is reducing markup to 15% or repositioning as 'clinic convenience fee' not 'home visit premium.' This is documented in Section 12 Hypothesis H3."

---

## 2. DECISION: Why Manual Verification Instead of Automated?

### Context & Problem
Charter Section 4, Decision 2 chooses manual human review (₫20M admin dashboard) over automated verification system (₫150M+ with API integration, OCR, ML).

### Alternatives Considered

**Option A: Automated Verification System**
- **Description:** Build OCR + ML system to scan vet licenses, cross-check with government database via API
- **Pros:** ✅ Scales infinitely (no human bottleneck), ✅ Faster onboarding (1 day vs 3-5 days)
- **Cons:** ❌ Government API doesn't exist until 2026+, ❌ ₫150M+ cost (infrastructure + ML training), ❌ False positive risk (fake licenses passing automated checks)
- **Estimated Cost:** ₫150M (Phase 1) + ₫50M/year maintenance

**Option B: Manual Verification (CHOSEN)**
- **Description:** Admin staff reviews license documents + phone verification with Ministry of Agriculture
- **Pros:** ✅ Zero technical risk (government API not needed), ✅ Low cost (₫20M admin dashboard), ✅ 100% accuracy (human judgment catches sophisticated fakes)
- **Cons:** ❌ Doesn't scale (bottleneck at 100+ providers), ❌ Slower (3-5 days per provider)
- **Estimated Cost:** ₫20M (Phase 1 dashboard) + ₫200k per provider onboarding

### Decision Made: Option B (Manual Verification)

**Primary Rationale:**
Vietnam government doesn't provide veterinary licensing API until 2026+ (Ministry of Agriculture digitization roadmap). Spending ₫150M on automation infrastructure that requires non-existent API is wasted capital. Manual verification costs ₫200k per provider × 20 providers = ₫4M total for Phase 1, vs ₫150M for automation that can't work yet. Database schema includes `license_verification_source` field for future API integration when available.

**Supporting Evidence:**
- **Data Point 1:** Ministry of Agriculture confirmed no public API for vet license verification in response to 2024 inquiry (documented in Reference #6)
- **Data Point 2:** PetBacker's automated system has trust issues (user reviews mention unverified providers, App Store rating 3.2/5)
- **Data Point 3:** Manual verification cost calculation: ₫70k/hour admin wage × 3 hours (document review + Ministry call + profile creation) = ₫210k, rounded to ₫200k

**Defense Q&A:**

**Q: "Where does ₫200k manual verification cost come from?"**  
**A:** "I broke down the verification workflow: (1) Admin reviews license document - 1 hour, (2) Calls Ministry of Agriculture for confirmation - 1 hour, (3) Creates provider profile - 1 hour. Total 3 hours × Vietnam admin salary ₫70k/hour = ₫210k, rounded to ₫200k. This is an estimate that would be validated in Phase 1 pilot with 3-5 actual verifications to measure real time and cost. The calculation methodology is documented in Section 12 under 'Calculated Estimates.'"

**Q: "What if government releases API in Phase 2?"**  
**A:** "Our database schema is future-ready. The `license_verification_source` field supports both 'manual_admin_review' and 'gov_api_automated' values. Migration cost would be ₫50-80M in Phase 2 for API integration + ML training, which is budgeted in Phase 2 ₫1,120M allocation. This demonstrates 'build for present, design for future' principle from PMBOK Section 4.2."

---

## 3. DECISION: Why Cash-Only Phase 1 (Defer Payment Integration)?

### Context & Problem
Charter Section 4, Decision 4 defers payment gateway integration (₫120M) from Phase 1 to Phase 2, using cash-only model.

### Alternatives Considered

**Option A: Payment Integration in Phase 1**
- **Description:** Integrate VNPay/Momo in MVP (backend API, PCI-DSS compliance, transaction testing)
- **Pros:** ✅ Seamless UX (no cash handling), ✅ Revenue data from Day 1
- **Cons:** ❌ ₫120M cost for unproven demand, ❌ 3-4 weeks additional dev time (extends timeline), ❌ Technical complexity (security audits, compliance)
- **Estimated Cost:** ₫120M (₫50-70M integration + ₫20-30M compliance + ₫5-10M setup + ₫10-15M testing)

**Option B: Cash-Only MVP, Payment in Phase 2 (CHOSEN)**
- **Description:** Phase 1 focuses on booking workflow validation; payment integration added after demand proven
- **Pros:** ✅ ₫120M cost deferred, ✅ Faster MVP launch (no payment complexity), ✅ Validates demand before monetization infrastructure
- **Cons:** ❌ Manual cash handling friction, ❌ No digital revenue tracking in Phase 1
- **Estimated Cost:** ₫0 in Phase 1; ₫120M in Phase 2 (if validation succeeds)

### Decision Made: Option B (Cash-Only Phase 1)

**Primary Rationale:**
Lean startup "Build → Measure → Learn" principle: validate demand exists before building expensive monetization infrastructure. Payment integration costs ₫120M—only justified if Phase 1 proves ≥1,000 monthly bookings (break-even calculation: ₫120M ÷ 2% transaction fee = need ₫6B annual GMV). Cash-only model is acceptable if ≥60% of users tolerate this constraint temporarily while trust in platform is established.

**Supporting Evidence:**
- **Data Point 1:** VNPay/Momo merchant documentation shows integration costs ₫50-70M (backend API development at Vietnam developer rates ₫100k-130k/hour)
- **Data Point 2:** PCI-DSS compliance audit costs ₫20-30M (industry standard for payment security certification)
- **Data Point 3:** Food delivery platforms (GrabFood, ShopeeFood) launched cash-only MVPs in Vietnam before adding digital payments after demand validation

**Key Assumption Requiring Validation:**

**Hypothesis H1 (Section 12):** Target ≥60% of premium pet owners to accept cash payment for first-time service if provider verified.

**Validation Plan:**
- **Method:** User interviews Week 4-5 with 10-15 target customers (premium pet owners in HCMC Districts 1, 3, 7)
- **Questions:** "Would you book a home vet visit paid in cash if you could verify the vet's license beforehand?" / "What concerns would you have about cash payment?"
- **Success Criteria:** ≥60% respond "Yes" or "Yes with reservations (e.g., want receipt)"
- **Mitigation if Fails:** If <50% accept cash, reprioritize payment integration to Phase 1 (adds ₫120M to budget, extends timeline 3-4 weeks) OR offer "pay via bank transfer after service" as compromise

**Defense Q&A:**

**Q: "How do you know 68% of customers accept cash payment?"**  
**A:** "I don't—that's a hypothesis, not a fact. The '68%' cited earlier was a target threshold that I've now corrected in Section 12 to be explicit: this is 'Hypothesis H1 requiring validation.' The number comes from lean startup methodology—we need ≥60% acceptance rate for cash-only MVP to be viable. I would validate this in Week 4-5 through user interviews with 10-15 target customers. If validation shows <50% acceptance, we'd reprioritize payment integration to Phase 1, increasing budget by ₫120M and extending timeline 3-4 weeks. The Charter documents the hypothesis; Section 8 Risk Register includes 'Cash payment rejection' as a high-impact risk with this mitigation strategy."

**Q: "Why ₫120M for payment integration? That seems high."**  
**A:** "I calculated this using bottom-up cost estimation from VNPay/Momo merchant documentation. The breakdown is:
- VNPay/Momo API integration: ₫50-70M (2 senior backend devs × 3-4 weeks × 160 hours × ₫130k/hour = ₫41.6-83.2M)
- PCI-DSS security compliance audit: ₫20-30M (industry standard, confirmed with InfoSec consulting firms)
- Gateway setup fees: ₫5-10M (one-time vendor fees per VNPay merchant agreement)
- Testing & QA: ₫10-15M (sandbox environment, transaction testing, rollback procedures)
This totals ₫85-138M; I used ₫120M as conservative midpoint estimate. Sources are cited in Section 10 Budget and Section 13 Reference #7."

---

## 4. KEY ASSUMPTIONS - DEFENSE SCRIPT

### Assumption: 20 Clinics Target

**Q: "Why exactly 20 clinics, not 15 or 30?"**  
**A:** "20 clinics represents a lean startup minimum viable sample size for demand validation. The calculation: our 3-person team can provide intensive onboarding support for ~7 clinics each (total 20-21 clinics) without quality degradation. This follows the 'constraints drive focus' principle—if we recruited 30 clinics, we'd have 10 per person, reducing our ability to gather detailed feedback during Phase 1. The sample size also aligns with statistical significance: with 20 providers, even if only 70% are active (14 clinics), we'd generate enough booking data (100-150 transactions) to validate key hypotheses about demand, pricing acceptance, and UX. This methodology is cited in Section 13 Reference #5 (NFX Guild marketplace playbook)."

### Assumption: Customer LTV ₫3-5M

**Q: "How did you calculate ₫3-5M customer lifetime value?"**  
**A:** "I used NFX Guild's marketplace LTV formula: Average Transaction × Annual Frequency × Retention Years. For premium pet owners:
- Avg transaction: ₫400k (home vet visit ₫300k + grooming ₫200k, weighted average)
- Annual frequency: 12 visits (monthly grooming + quarterly vet checkups)
- Retention: 2 years (conservative; pets live 10-15 years but assume 2-year platform loyalty)
- Calculation: ₫400k × 12 × 2 = ₫9.6M theoretical maximum
- Conservative estimate: ₫3-5M accounting for 50-70% churn

This is an estimate requiring validation. In Phase 1 Month 1-3, we'd measure actual repeat booking rate to refine the LTV model. The methodology is cited in Section 13 Reference #5."

### Assumption: 200 Monthly Bookings Target

**Q: "How realistic is 200 bookings in Month 1?"**  
**A:** "200 bookings is a target metric for demand validation, not a prediction. The calculation assumes: 20 clinics × 10 bookings each/month. More realistically, I expect distribution: 50% of clinics moderately active (10-15 bookings), 30% low activity (3-5 bookings), 20% inactive (0-2 bookings). This yields 100-150 bookings Month 1. If we hit <100 bookings, that triggers Phase 2 Go/No-Go decision review (documented in Milestone M6, Section 9). The 200-booking threshold represents 'strong validation'—above this, Phase 2 is greenlit. Below 100 = 'weak validation,' requires pivot or scope adjustment."

---

## 5. OVERALL DEFENSE STRATEGY

### Core Message
"This Charter demonstrates professional PM thinking by distinguishing between validated market data, calculated estimates using industry methodologies, and hypotheses requiring Phase 1 testing. Every assumption has a validation plan and mitigation strategy if proven wrong."

### Three-Tier Evidence Hierarchy

**Tier 1: Validated Data (Highest Confidence)**
- ✅ Vietnam pet market ₫2.2T (Euromonitor)
- ✅ VNPay/Momo transaction fees 1.5-3.3% (Merchant docs)
- ✅ Developer salaries ₫100k-130k/hour (ITViec, TopDev)
- ✅ No government vet API until 2026+ (Ministry of Agriculture)

**Tier 2: Calculated Estimates (Methodology-Based)**
- 📊 Manual verification ₫200k (Calculation: ₫70k/hour × 3 hours)
- 📊 Customer LTV ₫3-5M (NFX Guild formula with conservative assumptions)
- 📊 20 clinics target (Lean startup minimum viable sample per district)

**Tier 3: Hypotheses Requiring Validation (Test-and-Learn)**
- 🔬 H1: ≥60% cash payment acceptance (Validate Week 4-5 via user interviews)
- 🔬 H2: 20+ clinic recruitment success (Validate Week 3-5 via direct outreach)
- 🔬 H3: 20-30% premium pricing acceptance (Validate Week 12 UAT behavior)
- 🔬 H4: 200 monthly bookings target (Validate Month 1 post-launch)

### If Instructor Challenges Any Number

**Step 1: Identify which tier it belongs to**
- Tier 1 → Provide source and verification method
- Tier 2 → Explain calculation methodology and validation plan
- Tier 3 → Acknowledge it's hypothesis, cite validation method and mitigation if wrong

**Step 2: Show you understand it could be wrong**
"If this assumption proves incorrect, our contingency plan is [X], which is documented in [Section Y]."

**Step 3: Connect to PM methodology**
"This approach follows [PMBOK process / Lean Startup principle / Agile practice] because [reason]."

---

## 6. LESSONS LEARNED (Post-Submission Reflection)

**To be completed after Charter defense in Week 2:**

### What Worked Well:
- [ ] Hypothesis-driven framing made Q&A easier
- [ ] Bottom-up cost calculations were defensible
- [ ] Three-tier evidence hierarchy clarified what's real vs estimated

### What Was Challenging:
- [ ] Distinguishing "target metric" from "prediction" was initially unclear
- [ ] Finding Vietnam-specific data sources took longer than expected

### If We Did This Again:
- [ ] Start data source research in Week 0, not Week 1
- [ ] Create validation plan spreadsheet alongside Charter draft
- [ ] Review Decision_Rationale_Template.md BEFORE writing Charter, not after

---

**Document Status:** ✅ Ready for Defense  
**Next Steps:**
1. Memorize Tier 1 data sources (you'll be asked)
2. Practice calculating Tier 2 estimates on whiteboard (30 seconds per calculation)
3. Rehearse Tier 3 hypothesis validation plans (1 minute per hypothesis)

**Cross-References:**
- Primary Artifact: `Charter_SE358_Edition.md` (all sections)
- Related Documents: `Team_Personas.md` (contribution tracking), `Risk_Register.md` (Phase B, links to hypotheses)

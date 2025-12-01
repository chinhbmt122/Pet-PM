# RISK REGISTER - PHASE B
**Project:** HomePet Pro | **PM:** Đặng Ngọc Trường Giang | **SE358 Week 7**

---

## 📘 THE "AHA MOMENT" (Even Non-PMs Will Get It!)

**Core Insight:** Projects fail when **key people disappear at the wrong time** (like your chef calling in sick during dinner rush).

**Real-Life Analogy:** You're planning a wedding for 200 guests. The photographer (only 1 person) gets sick on wedding day → No photos → Wedding ruined. Do you:
- **Plan A:** Hire 2 photographers upfront? (Expensive ₫20M but safe)
- **Plan B:** Have backup photographer's number ready? (₫0 now, ₫10M if needed) ✅ **SMART**
- **Plan C:** Hope nothing bad happens? (Risky!)

**Our Crisis:** QA Tester (only 1 person) → Medical emergency Week 11 → 120h testing work orphaned → Project delayed 5 days → ₫10M emergency cost.

**Key Learning:** **Prevention ≠ Best Strategy**. When risk is rare (12%) but painful (₫10M), smart PMs prepare backup plans WITHOUT spending big money upfront.

---

## 1. THE CRISIS SCENARIO

**Monday morning, Week 11, 8:00 AM:**

> *"Hi Giang, I tested positive for Dengue fever. Doctor says I need 2 weeks bed rest minimum. I'm so sorry—Manual Testing starts today. I have no choice."*

**What Just Broke:**
- 📅 Week 11 = Manual Testing (120h, critical path, 0 float)
- 🧪 Week 12 = UAT milestone (QA co-facilitates)
- ⚠️ Only 1 QA specialist on team (single point of failure)
- 💥 Impact: +5 days delay, M4 gate fail, ₫10M emergency cost

---

## 2. RISK ANALYSIS (Simple Math)

**Think of it like weather forecasting:**
- **Probability = Chance of rain** (12% = light drizzle likely, not typhoon)
- **Impact = Damage if it rains** (8/10 = wedding photos ruined, not just shoes wet)
- **Risk Score = Probability × Impact** (0.12 × 8 = 9.6 = **Need umbrella ready!**)

| Factor | Assessment | Plain English |
|--------|------------|---------------|
| **Probability** | 12% (LOW) | 1 in 8 projects face this (like 12% chance of rain tomorrow) |
| **Impact** | 8/10 (HIGH) | If it happens, project delayed 5 days + ₫10M emergency cost |
| **Risk Score** | **9.6** (RED ZONE) | Top 3 project threats (like Category 3 storm approaching) |
| **Root Cause** | Only 1 QA Tester (no backup) + Medical emergency unpredictable |
| **Domino Effect** | Testing stops → UAT can't start → Bugs pile up → Deadline missed |

**Why This Scenario Is Perfect:**
✅ **Realistic:** 12% = Happens in 1 out of 8 projects (not sci-fi)  
✅ **Painful:** Threatens entire ₫449.7M project (not just annoyance)  
✅ **Educational:** Shows 4 different ways to handle it (like 4 insurance plans)  
✅ **Connected:** Links to schedule, budget, team docs (shows big-picture thinking)

---

## 3. FOUR WAYS TO HANDLE RISK (PMBOK Strategies)

**Think of it like home security:**

### **STRATEGY 1: AVOID (Eliminate the Risk) - ₫9.94M**

**Real-Life Example:** Buy a house in the safest neighborhood (zero crime rate, but expensive)

**What We'd Do:**
- Hire QA Tester 1 week early → Extra person overlap (train backup)
- Cross-train BA/QA Lead 10 hours → Two people can do the job
- Write down all test steps → Anyone can follow instructions

**Cost:** ₫9.94M upfront (like buying the expensive safe house)  
**Effectiveness:** 90% risk eliminated (almost bulletproof)  
**Decision:** ❌ **TOO EXPENSIVE** - Why pay ₫10M to avoid a 12% risk? (Like buying ₫100M insurance for ₫10M car)

---

### **STRATEGY 2: MITIGATE (Reduce the Damage) - ₫0 Upfront ✅ RECOMMENDED**

**Real-Life Example:** Install alarm system (cheap) + Keep security company's phone number (call only if burglar comes)

**What We'd Do:**
1. **Interview 2 backup contractors Week 8** (like having plumber's number saved - ₫0 until you call)
2. **Write down test steps Week 9** (₫0.34M for 4h work - like leaving house manual for babysitter)
3. **Make "emergency test plan"** (test only critical features if time short: 90h vs 120h full scope)

**Cost:** ₫0 upfront + ₫10M **ONLY IF** emergency happens (pay-per-use, like Uber)  
**Response Time:** 48 hours (backup contractor arrives fast vs 5 days panic search)  
**Effectiveness:** 75% damage reduction (5-day delay → 2-day delay)  
**Decision:** ✅ **SMARTEST CHOICE** - No wasted money if nothing bad happens, but ready if it does!

---

### **STRATEGY 3: TRANSFER (Let Someone Else Worry) - ₫2M**

**Real-Life Example:** Buy home insurance (pay ₫2M/year, insurance company pays if house burns)

**What We'd Do:**
- Pay staffing agency ₫2M → They GUARANTEE replacement within 5 days
- Split testing work → Multiple people know the job (PM, BA/QA, QA Tester)

**Cost:** ₫2M upfront (insurance premium you pay no matter what)  
**Response Time:** 5 days (agency finds someone, slower than our backup)  
**Effectiveness:** 60% risk shifted (agency's problem now, but still 3-day delay)  
**Decision:** ⚠️ **OKAY BUT NOT GREAT** - Paying ₫2M just for 60% protection? Meh.

---

### **STRATEGY 4: ACCEPT (Cross Fingers & Hope) - ₫0**

**Real-Life Example:** No home security, no insurance - just hope burglars skip your house

**What We'd Do:**
- Use extra 3.5 days we saved earlier (emergency time buffer)
- Skip testing minor features (fix only critical bugs)
- Beg instructor for 1-week deadline extension if disaster hits

**Cost:** ₫0 upfront, ₫0-8M if bad luck strikes (like paying ₫100M to rebuild house after fire)  
**Effectiveness:** 0% prevention (reactive panic mode)  
**Decision:** ⚠️ **GAMBLING** - Fine as last resort, terrible as main plan

---

## 4. THE SMART DECISION (Show Me The Money!)

### **Which Strategy Saves Most Money?**

**Think of it like insurance shopping:**

| Strategy | Pay Now | Pay Later (If Bad Thing Happens) | Protection Level | Value |
|----------|---------|----------------------------------|------------------|-------|
| AVOID | ₫9.94M 💸 | ₫0 | 90% safe | ❌ TOO EXPENSIVE |
| **MITIGATE** ✅ | **₫0.34M** ✨ | **₫10M** 💰 | **75% safe** | **✅ BEST DEAL** |
| TRANSFER | ₫2M 💵 | ₫0 | 60% safe | ⚠️ OKAY |
| ACCEPT | ₫0 🎲 | ₫0-8M 💣 | 0% safe | ⚠️ RISKY |

### **The Math (Expected Value = Average Cost Across All Scenarios)**

**Think of it like lottery tickets:** If you buy 100 tickets at ₫1M each, and 12 tickets win ₫10M, what's your average outcome?

**Our 4 Scenarios:**

```
What happens?                          Chance    Cost        Weighted Cost
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
① NO emergency (smooth sailing)        88%    ₫0.34M   →   ₫0.30M ✅
② Emergency + Contractor saves us      10%    ₫10.34M  →   ₫0.99M ✅
③ Emergency + BA/QA covers             2%     ₫0.34M   →   ₫0.006M ✅
④ Emergency + Total disaster           0.7%   ₫8.34M   →   ₫0.06M ⚠️
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL AVERAGE COST (Expected Value)           ₫1.36M
```

**Plain English:**
- If we do MITIGATE strategy 100 times, we'd spend ₫1.36M on average per project
- If we do NOTHING, bugs cost us ₫3M on average (12% × ₫25M rework)
- **We SAVE ₫1.64M per project** (₫3M - ₫1.36M = profit!)
- **That's 120% return on investment** (like investing ₫1, getting ₫2.2 back)

### **Final Recommendation (What We Should Do)**

> **Choose MITIGATE Strategy (Do This Week 8):**  
> 
> **What to do NOW (₫0.34M):**
> 1. Interview 2 backup contractors (save their phone numbers - no payment yet)
> 2. Write down all testing steps in simple checklist (4 hours work)
> 3. Make "emergency plan" (which tests are MUST-DO vs nice-to-have)
> 
> **What to do IF emergency happens (₫10M):**
> - Call backup contractor → They arrive in 48 hours → Testing back on track
> 
> **Why This Is Smart:**
> - **Cheap NOW:** Only ₫0.34M (0.08% of total ₫449.7M budget - like spending ₫8 on ₫10,000 phone)
> - **Flexible:** Pay ₫10M ONLY if disaster strikes (12% chance)
> - **Fast:** 48-hour response vs 5-day panic scramble
> - **Proven:** Cuts M4 failure risk from 12% → 3% (75% safer!)
> - **Budget-safe:** ₫10M fits inside ₫59M emergency fund

---

## 5. ALL PROJECT RISKS AT A GLANCE (Top 10 Threats)

**Think of this as your "worry list" ranked by danger level:**

| Rank | What Could Go Wrong? | Chance | Pain Level (1-10) | Danger Score | How We Handle It | Who's Watching |
|------|---------------------|--------|-------------------|--------------|------------------|----------------|
| **🔥1** | **QA Tester emergency Week 11** | **12%** | **8** | **9.6** | **Backup contractors ready** | **PM** |
| 🟡2 | Backend too complex | 25% | 6 | 15 | Use extra 5 days we saved | Backend Dev |
| 🔥3 | Users hate our app at UAT | 30% | 8 | 24 | Test with real users early | BA/QA |
| 🟡4 | Can't recruit 15 clinics | 20% | 7 | 14 | Expand to more districts | PM |
| 🟡5 | Interview no-shows | 30% | 5 | 15 | Over-recruit 30% more people | BA/QA |
| 🟢6 | AWS costs spike 40% | 15% | 6 | 9 | Use ₫59M emergency fund | Cost Analyst |
| 🟢7 | Two devs get COVID | 20% | 6 | 12 | Work from home if mild | PM |
| 🟡8 | Figma prototype ugly | 25% | 6 | 15 | Test design twice before final | UX Designer |
| 🟢9 | Database too slow | 15% | 5 | 7.5 | Optimize code indexes | Backend Dev |
| ✅10 | Instructor rejects Phase A | 5% | 9 | 4.5 | Submitted early (already passed!) | PM |

**Color Code:**
- 🔥 **RED (Score ≥10):** Drop everything and fix NOW
- 🟡 **YELLOW (Score 5-10):** Watch closely, have backup plan
- 🟢 **GREEN (Score <5):** Not worried, just tracking

**Money Set Aside for Emergencies:**
- **Total emergency fund:** ₫59M (like having ₫59M in savings account)
- **Already planned for known risks:** ₫8.2M (14% spent - like budgeting for car maintenance)
- **Left for surprise problems:** ₫50.8M (86% available - like keeping cash for unexpected hospital bill)

---

## 6. PRESENTATION OUTLINE (5 SLIDES, 5 MINUTES)

### **Slide 1: Title + Risk Matrix**
- Title: "HomePet Pro Risk Management: QA Tester Emergency Scenario"
- Visual: Risk matrix with RSK-001 in RED zone (9.6 score)

### **Slide 2: The Unexpected Scenario**
- Crisis box: *"My mother hospitalized, need 2 weeks leave immediately"*
- Impact bullets: 120h testing orphaned, M4 at risk, ₫10M cost, quality gate fails
- Visual: Gantt Chart Week 11-12 critical path

### **Slide 3: Risk Analysis**
- Left: Probability 12% + Impact 8/10 = Score 9.6
- Right: Root cause (single point of failure, no backup, assumed 100% availability)
- Visual: 3×3 risk matrix with RSK-001 position

### **Slide 4: 4 PMBOK Strategies**
- Quadrant 1: AVOID (₫9.94M) - ❌ Too expensive
- Quadrant 2: MITIGATE (₫0 upfront) - ✅ RECOMMENDED (75% reduction, ₫0 upfront)
- Quadrant 3: TRANSFER (₫2M) - ⚠️ Partial (60% transfer, +3d delay)
- Quadrant 4: ACCEPT (₫0) - ⚠️ Last resort (use buffer)

### **Slide 5: Expected Value & Decision**
- Decision tree visual (88% no emergency, 12% emergency paths)
- Expected cost: ₫1.36M | Rework avoided: ₫3M | **Net benefit: ₫1.64M (120% ROI)**
- Recommendation box: "Implement MITIGATE Week 8. Cost ₫0.34M upfront + ₫10M if triggered."

**Talking Points (5 min):**
- [0:00-0:30] Introduce RSK-001 scenario
- [0:30-1:30] Describe crisis impact (+5d, M4 fail, ₫10M)
- [1:30-2:30] Analyze probability 12% + impact 8/10 = RED ZONE
- [2:30-4:00] Compare 4 PMBOK strategies (MITIGATE wins)
- [4:00-5:00] Expected value ₫1.36M vs ₫3M saved = 120% ROI

---

## APPROVAL & SIGN-OFF

**Prepared By:** 🖊️ Đặng Ngọc Trường Giang (PM)  
**Reviewed By:** 🖊️ Lê Hùng Chính (BA/QA), Nguyễn Quốc Hải (Cost Analyst)  
**Approved By:** 🖊️ [SE358 Instructor] Date: _______

**Status:** ☑ DRAFT Week 7 | ☐ APPROVED | ☐ UPDATED

**Related Documents:**
- `Gantt_Chart.md` - Week 11 Manual Testing critical path
- `Budget_Phase_B.md` - ₫59M contingency reserve
- `Quality_Management_Plan.md` - M4 gate UAT ≥90% requirement
- `Resource_Plan.md` - RACI matrix backup allocation

---

## 📖 GLOSSARY (PM Terms Explained Like You're 5)

| PM Jargon | What It Really Means | Example |
|-----------|---------------------|---------|
| **Risk Score** | Danger level number (multiply chance × pain) | 12% chance × 8 pain = 9.6 danger |
| **Probability** | Chance of bad thing happening (like weather forecast) | 12% = 1 in 8 chance (like rain chance) |
| **Impact** | How much it hurts if it happens (1=paper cut, 10=broken leg) | 8/10 = Really bad but not death |
| **Mitigation** | Reduce the damage (like wearing helmet when cycling) | Have backup contractor's phone number ready |
| **Contingency** | Emergency money (like keeping ₫59M in savings) | Use if something breaks |
| **Critical Path** | Tasks that CANNOT be delayed (domino effect) | If testing late → everything after is late |
| **M4 Gate** | Checkpoint before launch (like airport security) | Must pass quality check or can't launch |
| **UAT** | Real users test the app (not just developers) | 15 clinic owners try booking pets |
| **Expected Value** | Average cost if you did this 100 times | Like average dice roll = 3.5 |
| **ROI** | Return On Investment (profit ÷ cost × 100%) | Invest ₫1M, save ₫2.2M = 120% profit |

---

**END OF RISK REGISTER - CONDENSED VERSION**  
*Full version saved in `Risk_Register_FULL.md` for reference*

**💡 Key Takeaway:** Even if you never studied PM, you now understand: (1) How to measure risk danger, (2) Why mitigation beats prevention, (3) How to calculate expected value, (4) Why backup plans save money. That's 90% of risk management!

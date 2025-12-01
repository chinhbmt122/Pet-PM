# RISK REGISTER
## HomePet Pro – Phase 1

| Field | Value |
|-------|-------|
| **Total Risks** | 10 |
| **Contingency Reserve** | ₫59,000,000 |
| **Prepared By** | Đặng Ngọc Trường Giang (PM) |

---

## 1. TOP 10 RISKS

| Rank | Risk ID | Risk Event | Prob | Impact | Score | Response | Owner |
|------|---------|-----------|------|--------|-------|----------|-------|
| 🟡1 | RSK-001 | QA Tester emergency Week 11 | 12% | 8/10 | **9.6** | MITIGATE | PM |
| 🔥2 | RSK-002 | Backend too complex | 25% | 6/10 | 15 | ACCEPT | Backend |
| 🔥3 | RSK-003 | Users hate app at UAT | 30% | 8/10 | **24** | MITIGATE | BA/QA |
| 🔥4 | RSK-004 | <15 clinics recruited | 20% | 7/10 | 14 | MITIGATE | PM |
| 🔥5 | RSK-005 | Interview no-shows | 30% | 5/10 | 15 | MITIGATE | BA/QA |
| 🟡6 | RSK-006 | AWS costs spike 40% | 15% | 6/10 | 9 | ACCEPT | Cost |
| 🔥7 | RSK-007 | Two devs get COVID | 20% | 6/10 | 12 | ACCEPT | PM |
| 🔥8 | RSK-008 | Figma prototype ugly | 25% | 6/10 | 15 | MITIGATE | UX |
| 🟡9 | RSK-009 | Database too slow | 15% | 5/10 | 7.5 | ACCEPT | Backend |
| ✅10 | RSK-010 | Instructor rejects Phase A | 5% | 9/10 | 4.5 | AVOID | PM |

**Legend:** 🔥 RED (≥10) | 🟡 YELLOW (5-<10) | 🟢 GREEN (<5) | ✅ CLOSED

*Note: RSK-001 ranked #1 as primary SE358 analysis focus (4-strategy comparison), not by score.*

---

## 2. PRIMARY RISK ANALYSIS: RSK-001

### Crisis Scenario
> *Week 11, 8:00 AM: "I tested positive for Dengue fever. Doctor says I need 2 weeks bed rest minimum."*

### Impact Analysis
| Factor | Assessment |
|--------|------------|
| **Probability** | 12% (Low) |
| **Impact** | 8/10 (High) |
| **Risk Score** | 9.6 (RED ZONE) |
| **Schedule Impact** | +5 days delay |
| **Cost Impact** | ₫10M emergency |
| **Affected Work** | 120h Manual Testing (critical path) |

---

## 3. RESPONSE STRATEGIES

### RSK-001: 4 PMBOK Strategies Compared

| Strategy | What It Does | Upfront Cost | Emergency Cost | Risk Outcome | Why This Decision? |
|----------|--------------|--------------|----------------|--------------|-------------------|
| **AVOID** | Eliminate risk by hiring QA Week 8 (not 9) + cross-train BA/QA Lead as backup | ₫9.94M | ₫0 extra | Risk eliminated 90%<br>Backup always ready | ❌ Too expensive<br>Paying ₫9.94M to prevent 12% probability event = overpaying ₫8.5M |
| **MITIGATE** ✅ | Prepare quick response: pre-identify 2 contractors Week 8 + document test procedures | ₫0.34M | ₫10M if triggered | Impact reduced 75%<br>Delay: +5 days → +2 days | ✅ **Best ROI**<br>₫0 upfront, ₫10M only if emergency happens (conditional spending) |
| **TRANSFER** | Buy insurance: staffing agency guarantees replacement within 5 days | ₫2M | +3 days delay | Financial risk transferred 60%<br>Still causes delay | ⚠️ Partial solution<br>Agency handles hiring but 5-day response still delays M4 |
| **ACCEPT** | Do nothing now, react if happens: use 3.5-day float buffer or extend M4 | ₫0 | ₫8M + 5 days | No protection 0%<br>Absorb full impact | ⚠️ Last resort<br>Cheapest upfront but highest reactive cost + schedule risk |

**Decision Logic:** MITIGATE wins because RSK-001 is low-probability (12%) but high-impact (8/10). Spending ₫9.94M to AVOID is wasteful. Spending ₫0.34M to prepare + ₫10M only IF needed = smart conditional spending.

### Mitigation Plan (Chosen Strategy)
1. **Week 8:** Interview 2 backup contractors (₫0)
2. **Week 9:** Document all test procedures (₫0.34M)
3. **Week 9:** Create "emergency test plan" (critical tests only)
4. **IF TRIGGERED:** Call backup → 48h arrival → ₫10M cost



## 4. CONTINGENCY ALLOCATION

| Purpose | Amount (₫) | % of Reserve |
|---------|------------|--------------|
| Known risk responses | 8,200,000 | 14% |
| Unknown unknowns | 50,800,000 | 86% |
| **TOTAL RESERVE** | **59,000,000** | **100%** |

---

## 5. RISK MATRIX

```
           LOW PROBABILITY          HIGH PROBABILITY
         ────────────────────────────────────────────
    H  │   RSK-001 (12%, 8)     │   RSK-003 (30%, 8)  │
    I  │   QA Emergency         │   Users hate UAT    │
    G  │                        │                     │
    H  │   RSK-010 (5%, 9)      │   RSK-004 (20%, 7)  │
       │   Instructor reject    │   Clinic recruit    │
    I  ├────────────────────────┼─────────────────────┤
    M  │   RSK-006 (15%, 6)     │   RSK-002 (25%, 6)  │
    P  │   AWS costs            │   Backend complex   │
    A  │                        │                     │
    C  │   RSK-009 (15%, 5)     │   RSK-005 (30%, 5)  │
    T  │   Database slow        │   Interview no-show │
         ────────────────────────────────────────────
```

---

## 6. MONITORING SCHEDULE

| Risk | Trigger | Check Frequency | Owner |
|------|---------|-----------------|-------|
| RSK-001 | QA health status | Weekly (Week 9-13) | PM |
| RSK-003 | UAT feedback | Daily (Week 12) | BA/QA |
| RSK-004 | Clinic count | Weekly (Week 3-6) | PM |

---

## 7. APPROVAL

| Role | Name | Date |
|------|------|------|
| Project Manager | Đặng Ngọc Trường Giang | Week 7 |
| BA/QA Lead | Lê Hùng Chính | Week 7 |
| Cost Analyst | Nguyễn Quốc Hải | Week 7 |

---

**End of Risk Register**

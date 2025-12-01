# QUALITY MANAGEMENT PLAN
## HomePet Pro – Phase 1

| Field | Value |
|-------|-------|
| **Prepared By** | Lê Hùng Chính (BA/QA Lead) |
| **Quality Budget** | ₫29,200,000 (6.5% of ₫449.7M) |

---

## 1. QUALITY STANDARDS

### 1.1 Technical Quality

| Metric | Target | Tool |
|--------|--------|------|
| **Booking Confirmation Response** | <2s | Lighthouse |
| **Search Available Slots** | <3s | API logs |
| **Overall Error Rate** | <1% | CloudWatch |
| **Lighthouse Performance** | ≥90 | Lighthouse CI |
| **Lighthouse Accessibility** | ≥95 | axe DevTools |
| **Code Coverage** | ≥80% | Jest |

### 1.2 User Experience Quality

| Metric | Target | Measurement |
|--------|--------|-------------|
| **SUS Score** | ≥68/100 | 10-question survey |
| **NPS** | ≥30 | Single question (0-10) |
| **UAT Success Rate** | ≥90% | 5 tasks × 15 users |
| **Time-on-Task (Booking)** | ≤3min | Screen recording |

### 1.3 Business Quality

| Metric | Target | Timeline |
|--------|--------|----------|
| Clinic Signup Rate | ≥60% (24/40) | Week 6 |
| Rebooking Rate | ≥40% within 30 days | Post-launch |
| Active Clinic Usage | ≥75% weekly login | Week 16 |

---

## 2. TESTING STRATEGY

### Testing Pyramid

```      .
        / \
       /   \     UAT (15 users) - 10%
      /     \     
     /  E2E  \  System Tests (5 scenarios) - 10%
    /         \
   /Integration\ API Contracts - 15%
  /             \
 /  Unit Tests   \ 70 test cases - 65%
/_________________\
```

### Testing Layers

| Layer | Coverage | Hours | Owner |
|-------|----------|-------|-------|
| Unit Tests | 70 test cases, 80% coverage | 150h | Backend Dev |
| Integration Tests | API contracts, DB transactions | (in unit) | Backend Dev |
| E2E/System Tests | 5 critical scenarios | 120h | QA Tester |
| UAT | 15 participants, 5 tasks | 30h | BA/QA + QA |

---

## 3. CRITICAL UAT TASKS

| # | Task | Target Time |
|---|------|-------------|
| 1 | Register + add pet profile | <5min |
| 2 | Search grooming near District 1 | <2min |
| 3 | **Complete booking** | <3min |
| 4 | Check confirmation in "My Bookings" | <1min |
| 5 | Cancel and rebook different time | <2min |

**Success Definition:** ≥90% of participants complete all 5 tasks (≥14 of 15 users)

---

## 4. QUALITY GATES

| Gate | Week | Pass Criteria |
|------|------|---------------|
| M2 Scope Freeze | 4 | WBS 100% traced to requirements |
| M3 Design Approval | 7 | Figma SUS ≥65 (5 users) |
| M4 Feature Complete | 12 | UAT ≥90%, SUS ≥68, Lighthouse ≥90 |
| M5 Alpha Launch | 14 | 20 clinics active, critical bugs = 0 |

---

## 5. BUG SEVERITY CLASSIFICATION

| Severity | Definition | Response | Example |
|----------|------------|----------|---------|
| **Critical** | Blocks booking flow | Fix <4h | Cannot confirm booking |
| **High** | Major feature broken | Fix <24h | Search returns wrong results |
| **Medium** | Feature works with workaround | Fix before launch | Filter doesn't save |
| **Low** | Cosmetic issue | Phase 2 | Alignment off by 2px |

---

## 6. QUALITY BUDGET

| Activity | Hours | Rate (₫) | Cost (₫) | % |
|----------|-------|----------|----------|---|
| Unit Tests (Backend Dev) | 150h | 100,000/h | 15,000,000 | 51.4% |
| Manual E2E Tests (QA Tester) | 120h | 85,000/h | 10,200,000 | 34.9% |
| UAT Incentives (15 users) | 30h | 200,000/user | 3,000,000 | 10.3% |
| SUS Pre-Test Week 8 (5 users) | 5h | 200,000/user | 1,000,000 | 3.4% |
| **TOTAL** | **305h** | | **29,200,000** | **100%** |

*Note: Quality budget = 6.5% of total project budget (₫449.7M).*

---

## 7. APPROVAL

| Role | Name | Date |
|------|------|------|
| BA/QA Lead | Lê Hùng Chính | Week 6 |
| Project Manager | Đặng Ngọc Trường Giang | Week 6 |

---

**End of Quality Management Plan**

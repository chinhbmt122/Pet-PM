# SPRINT BACKLOG - Phase C Week 10

**Project:** HomePet Pro Phase 1 MVP  
**Sprint Duration:** 1 week (Week 10 simulation)  
**Sprint Goal:** Deliver core booking flow (authentication → search → booking → tracking) for Customer App + job acceptance for Provider App  
**Team Velocity:** 40 story points (estimated based on 3,020h capacity ÷ 14 weeks ≈ 215h/week)

---

## SCRUM ROLES

| Role | Name | Responsibility |
|------|------|----------------|
| **Product Owner** | Chính (BA/QA) | Prioritize backlog, define acceptance criteria, approve Sprint deliverables |
| **Scrum Master** | Giang (PM) | Facilitate Daily Scrums, remove blockers, coach team on Scrum practices |
| **Development Team** | Hải (Cost) + Simulated Devs | Self-organize to deliver Sprint Goal, estimate story points, implement features |

---

## PRODUCT BACKLOG ITEMS (PBI) - Selected from WBS 4.0

| PBI ID | User Story | WBS Code | Story Points | Priority | Status |
|--------|------------|----------|--------------|----------|--------|
| **PBI-01** | As a **customer**, I want to **authenticate via phone OTP** so that I can **securely access my account** | 4.1 (Customer App - Authentication) | 5 | High | ✅ Sprint |
| **PBI-02** | As a **customer**, I want to **search providers by location and service** so that I can **find suitable pet care near me** | 4.1 (Customer App - Service Discovery) | 8 | High | ✅ Sprint |
| **PBI-03** | As a **customer**, I want to **view provider profiles with ratings** so that I can **choose trusted providers** | 4.1 (Customer App - Provider Selection) | 3 | High | ✅ Sprint |
| **PBI-04** | As a **customer**, I want to **book service with date/time/address** so that I can **schedule home pet care** | 4.1 (Customer App - Booking Workflow) | 8 | High | ✅ Sprint |
| **PBI-05** | As a **customer**, I want to **track provider location in real-time** so that I can **know when they arrive** | 4.1 (Customer App - Real-time Tracking) | 5 | Medium | ✅ Sprint |
| **PBI-06** | As a **provider**, I want to **see incoming booking requests** so that I can **accept jobs that fit my schedule** | 4.2 (Provider App - Job Dashboard) | 5 | High | ✅ Sprint |
| **PBI-07** | As a **provider**, I want to **auto-decline requests after 10 minutes** so that **customers get quick responses** | 4.2 (Provider App - Job Dashboard) | 3 | Medium | ✅ Sprint |
| **PBI-08** | As an **admin**, I want to **verify provider licenses manually** so that I can **ensure platform quality** | 4.3 (Admin Dashboard - Verification) | 3 | Low | 🔄 Backlog |

**Total Sprint Commitment:** 37 story points (PBI-01 through PBI-07)

---

## ACCEPTANCE CRITERIA (Definition of Done)

Each PBI must meet:

✅ **Functional:**
- All user stories implemented per acceptance criteria
- Unit tests passing (≥80% coverage)
- Integration tests passing for API calls

✅ **Technical:**
- PWA Lighthouse score ≥85 (Phase C may be lower than final ≥90 target)
- Response time <2s for search queries
- Mobile-responsive (iOS Safari, Android Chrome)

✅ **Process:**
- Code reviewed by 1+ team member
- Deployed to staging environment
- Product Owner approval in Sprint Review

---

## SPRINT NOTES

**Why These Features?**  
Selected core booking flow (PBI-01 → PBI-02 → PBI-03 → PBI-04 → PBI-05) as critical path per Phase A Gantt Chart. Added provider job acceptance (PBI-06, PBI-07) to demonstrate two-sided marketplace. Deferred admin verification (PBI-08) to focus on user-facing features for Sprint demo.

**Dependencies:**  
- PBI-04 (Booking) requires PBI-01 (Authentication) + PBI-02 (Search) + PBI-03 (Provider Profile)
- PBI-05 (Tracking) requires PBI-04 (Booking) to have booking ID
- PBI-06/07 (Provider) can run in parallel with Customer App features

**Risk:**  
Google Maps API integration (PBI-02, PBI-05) may exceed 2-day estimate if API key approval delayed → Mitigation: Use mock location data for Sprint demo, integrate real API post-Sprint.

---

**End of Sprint Backlog**

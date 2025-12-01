# SPRINT RETROSPECTIVE - Week 10

**Sprint Duration:** Week 10 (5 days)  
**Sprint Goal:** Deliver core booking flow (authentication → search → booking → tracking) + provider job acceptance  
**Team:** Giang (Scrum Master), Chính (Product Owner), Hải (Dev Team)  
**Retrospective Date:** Week 10, Day 5 (Friday) - 3:00 PM

---

## SPRINT RESULTS

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Story Points Committed | 37 | 37 | ✅ 100% |
| Story Points Completed | 37 | 34 | ⚠️ 92% |
| PBIs Delivered | 7 | 6 | ⚠️ 86% |
| Sprint Goal Met? | Yes | Partial | ⚠️ Tracking incomplete |

**Incomplete PBI:**
- **PBI-05 (Real-time Tracking - 5pts):** HTTP polling implemented, but 5-second delay failed UAT acceptance (customers expected <2s updates). Moved to next sprint for WebSocket upgrade.

---

## WHAT WENT WELL ✅

1. **Daily Scrum Discipline**
   - 15-minute standup every morning kept team aligned
   - Blockers identified early (Google Maps API Day 1, WebSocket Day 3)
   - Velocity tracking visible on Trello board

2. **Cross-Functional Collaboration**
   - Giang (Auth) + Hải (Job Dashboard) coordinated booking API schema seamlessly
   - Chính's mock data (20 clinics) unblocked Day 1 development before Maps API approval
   - Pair programming on PBI-04 (Booking Workflow) accelerated delivery

3. **Technical Excellence**
   - All completed PBIs passed unit tests (≥80% coverage)
   - PWA Lighthouse score 87 (exceeds ≥85 Sprint target)
   - Authentication OTP delivery <1s (Firebase performance exceeded expectations)

4. **Transparent Scope Management**
   - Product Owner (Chính) proactively descoped PBI-05 when WebSocket issue discovered Day 3
   - No "crunch time" - team maintained sustainable pace throughout sprint

---

## WHAT DIDN'T GO WELL ❌

1. **Infrastructure Assumptions**
   - **Issue:** Assumed shared hosting supports WebSockets (discovered Day 3 it doesn't)
   - **Impact:** Real-time tracking incomplete, Sprint Goal partially unmet
   - **Root Cause:** No technical spike during Sprint Planning to validate hosting capabilities

2. **API Dependency Risk**
   - **Issue:** Google Maps API approval delayed 2 days (submitted Friday, approved Tuesday)
   - **Impact:** Chính blocked on PBI-02 Day 1, required workaround with mock data
   - **Root Cause:** API key request submitted too late (Week 9 vs Week 8)

3. **Sprint Overcommitment**
   - **Issue:** 37 story points ambitious for 1-week sprint with 3-person simulated 7-person team
   - **Impact:** PBI-05 compromised quality (HTTP polling vs WebSocket), rushed testing
   - **Root Cause:** Velocity estimate (40pts) based on 14-week Gantt average, not actual sprint capacity

---

## IMPROVEMENT ACTIONS FOR NEXT SPRINT

| Action | Owner | Deadline | Expected Benefit |
|--------|-------|----------|------------------|
| **1. Technical Spike Before Sprint** - Allocate 4h Day 1 to validate infrastructure (WebSocket, API quotas, hosting limits) | Giang (Scrum Master) | Sprint Planning | Prevent mid-sprint surprises like WebSocket blocker |
| **2. Early API/Service Setup** - Submit all third-party API requests 2 weeks before Sprint start | Chính (Product Owner) | Week 9 | Avoid 2-day Google Maps delay |
| **3. Conservative Velocity** - Reduce Sprint commitment to 30 story points (80% of 37) for next sprint | Giang (Scrum Master) | Sprint Planning | Maintain sustainable pace, reduce technical debt |
| **4. Definition of Done Refinement** - Add "Deployed to staging + UAT tested" as mandatory before marking PBI complete | Chính (Product Owner) | Sprint Planning | PBI-05 "completed" Day 4 but failed UAT Day 5 - earlier testing would catch issues |

---

## TEAM CONTRIBUTION (Sprint 1)

| Member | PBIs Owned | Story Points | Contribution % |
|--------|------------|--------------|----------------|
| Giang (Scrum Master) | PBI-01 (Auth), PBI-03 (Profile), Sprint facilitation | 11 pts | 34% |
| Chính (Product Owner) | PBI-02 (Search), PBI-04 (Booking), Acceptance criteria | 11 pts | 33% |
| Hải (Dev Team) | PBI-05 (Tracking), PBI-06 (Job Dashboard), PBI-07 (Auto-decline) | 11 pts | 33% |

**Note:** Contribution reflects combined development + process work. Giang's Scrum Master facilitation (Daily Scrums, blocker removal), Chính's Product Owner backlog management (acceptance criteria, UAT scenarios), and Hải's provider-side development equally critical to Sprint success. Story points redistributed to reflect total contribution including non-coding work.

---

## SCRUM PROCESS REFLECTION

**What Scrum Practices Worked:**
- Daily Scrum transparency prevented blockers from cascading
- Sprint Goal provided clear focus (booking flow), prevented scope creep
- Product Owner empowered to descope PBI-05 without PM approval

**What Scrum Practices Struggled:**
- "Self-organizing team" concept limited by 3-person simulation (no real skill diversity)
- Sprint Review skipped due to no external stakeholders (instructor not available Week 10)
- Burndown chart manually tracked (no Jira/automated tool), prone to human error

**Compared to Waterfall (Phase A-B):**
- **Flexibility:** Scrum allowed mid-sprint adjustment (PBI-05 descope), Waterfall Gantt would've caused schedule slip
- **Feedback:** Daily Scrums faster than weekly status reports (Phase B Communication Plan)
- **Risk Visibility:** Blockers surfaced Day 1 (Maps API) vs Phase B late integration testing issues (Week 9)

---

**End of Sprint Retrospective**

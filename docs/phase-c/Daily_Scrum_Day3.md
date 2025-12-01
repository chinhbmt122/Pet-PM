# DAILY SCRUM MINUTES - Day 3

**Date:** Week 10, Day 3 (Wednesday)  
**Time:** 9:00 AM - 9:15 AM  
**Location:** Microsoft Teams Meeting
**Scrum Master:** Giang (PM)  
**Attendees:** Giang (Scrum Master), Chính (Product Owner), Hải (Dev Team)

---

## DAILY SCRUM FORMAT (3 Questions)

### **1. What did I do yesterday?**

**Giang (Scrum Master):**
- ✅ Completed PBI-01 (Customer Authentication) - phone OTP working
- Deployed authentication to staging environment
- Started PBI-03 (Provider Profile View) - integrated rating display from database

**Chính (Product Owner):**
- ✅ Completed PBI-02 (Search & Filter) - geolocation search functional
- Google Maps API approved Day 2 - replaced mock data with real geocoding
- Tested search with 20 clinic addresses from Phase B Resource Plan

**Hải (Dev Team):**
- ✅ Completed PBI-06 (Provider Job Dashboard) - incoming requests display working
- ✅ Completed PBI-07 (Auto-decline Timer) - 10-minute countdown functional
- Integrated job dashboard with booking API (created by Giang yesterday)

---

### **2. What will I do today?**

**Giang (Scrum Master):**
- Finish PBI-03 (Provider Profile View) - add verified badge, reviews section
- Start PBI-04 (Booking Workflow) - build date/time picker UI
- Coordinate with Hải on booking API schema (service_id, datetime, address fields)

**Chính (Product Owner):**
- Start PBI-05 (Real-time Tracking) - integrate Google Maps live tracking
- Test tracking with simulated provider location updates (use Postman to mock GPS)
- Prepare Sprint Review demo script (show PBI-01 → PBI-05 flow)

**Hải (Dev Team):**
- Support Giang on PBI-04 (Booking API) - validate address format, check clinic availability
- Write integration tests for provider job acceptance flow
- Fix bug: Auto-decline not sending notification to customer (discovered during testing)

---

### **3. What blockers do I have?**

**Giang:** None today. Booking workflow on track.

**Chính:** **BLOCKER** - Real-time tracking requires WebSocket setup, but our current hosting (shared server) doesn't support WebSockets. **Workaround:** Will use HTTP polling (refresh every 5 seconds) for Sprint demo, upgrade to WebSocket in Phase 2.

**Hải:** None after fixing auto-decline bug (was Firebase notification token issue, resolved).

---

## ACTION ITEMS

| Action | Owner | Deadline |
|--------|-------|----------|
| Complete PBI-04 (Booking Workflow) | Giang | Day 4 |
| Implement HTTP polling for tracking | Chính | Day 4 |
| Integration tests for job acceptance | Hải | Day 4 |
| Sprint Review preparation (demo script) | Chính | Day 5 |

---

## SPRINT BURNDOWN (Day 3)

- **Total Story Points:** 37
- **Completed:** 16 (PBI-01: 5pts, PBI-02: 8pts, PBI-06: 5pts, PBI-07: 3pts)
- **Remaining:** 21 (PBI-03: 3pts, PBI-04: 8pts, PBI-05: 5pts)
- **On Track:** ✅ Yes (43% complete, target 60% by Day 3)

---

## TEAM NOTES

**Velocity Insight:** Team completing ~8 story points/day (Day 1: 0, Day 2: 13, Day 3: 16 cumulative). If trend continues, Sprint will finish Day 5 with buffer for Sprint Review/Retro preparation.

**Technical Debt:** WebSocket limitation noted for Phase 2. HTTP polling acceptable for MVP but adds 5-second tracking delay (UAT feedback needed).

---

**End of Daily Scrum - Day 3**

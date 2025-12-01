# DAILY SCRUM MINUTES - Day 1

**Date:** Week 10, Day 1 (Monday)  
**Time:** 9:00 AM - 9:15 AM  
**Location:** Microsoft Teams Meeting  
**Scrum Master:** Giang (PM)  
**Attendees:** Giang (Scrum Master), Chính (Product Owner), Hải (Dev Team)

---

## DAILY SCRUM FORMAT (3 Questions)

### **1. What did I do yesterday?**

**Giang (Scrum Master):**
- Sprint Planning meeting completed
- Sprint Backlog finalized with 7 PBIs (37 story points)
- Created Sprint board on Trello with columns: To Do → In Progress → Review → Done

**Chính (Product Owner):**
- Wrote acceptance criteria for all 7 PBIs
- Prioritized booking flow (PBI-01 → PBI-04) as Sprint Goal
- Prepared UAT test scenarios for Sprint Review

**Hải (Dev Team):**
- Set up development environment (Node.js, React, PostgreSQL)
- Reviewed WBS 4.1/4.2 technical requirements
- Estimated story points with team (Fibonacci scale)

---

### **2. What will I do today?**

**Giang (Scrum Master):**
- Start PBI-01 (Customer Authentication) - implement phone OTP
- Set up Firebase Auth for OTP delivery
- Write unit tests for authentication flow

**Chính (Product Owner):**
- Start PBI-02 (Search & Filter) - design search API
- Integrate Google Maps geocoding for location search
- Create mock provider data (20 clinics from Phase B)

**Hải (Dev Team):**
- Start PBI-06 (Provider Job Dashboard) - build job list UI
- Implement auto-decline timer logic (10-minute countdown)
- Connect to booking API (depends on PBI-04)

---

### **3. What blockers do I have?**

**Giang:** None today. Firebase OTP setup is straightforward.

**Chính:** **BLOCKER** - Google Maps API key not approved yet. Waiting for API quota increase request (submitted Friday). **Workaround:** Will use hardcoded District 1-3 HCMC coordinates for Day 1 development, integrate real API Day 3.

**Hải:** None today. Job dashboard UI can be built independently.

---

## ACTION ITEMS

| Action | Owner | Deadline |
|--------|-------|----------|
| Follow up on Google Maps API approval | Chính | Day 2 |
| Complete PBI-01 (Authentication) | Giang | Day 2 |
| Mock location data for search (20 clinics) | Chính | Day 1 |

---

## SPRINT BURNDOWN (Day 1)

- **Total Story Points:** 37
- **Completed:** 0
- **Remaining:** 37
- **On Track:** ✅ Yes (Day 1 setup expected)

---

**End of Daily Scrum - Day 1**

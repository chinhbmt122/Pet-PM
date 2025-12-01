# GANTT CHART - SCHEDULE MANAGEMENT
## HomePet Pro – 14-Week Timeline

| Field | Value |
|-------|-------|
| **Total Duration** | 14 weeks (98 days) |
| **Start Date** | September 8, 2025 |
| **End Date** | December 15, 2025 |
| **Team Capacity** | 3,020 hours |

---

## 1. TIMELINE OVERVIEW

```
WEEK:        1    2    3    4    5    6    7    8    9   10   11   12   13   14
PHASE:    [--PLANNING--][---DESIGN---][---DEVELOPMENT---][--QA--][DEPLOY][CLOSE]
             
1.1 Initiation  ███████                                                          
1.2 Planning           ████████                                                  
2.1 User Research      ███████                                                   
2.2 Requirements Def          ███                                                
2.3 Requirements Val             ███                                             
3.1 Architecture                    █████                                        
3.2 Database Design                     ████                                     
3.3 UI/UX Design                    ████████                                     
1.4 Clinic Recruitment      ███████████████████                                  
4.1 Customer App                              ███████                            
4.2 Provider App                              █████                              
4.3 Admin Dashboard                           █████                              
4.4 Backend Infrastructure                    ██████████                          
5.3 Manual Testing                                   █████                       
5.4 UAT (Week 12)                                         ████                   
5.5 Bug Fixing                                               ███                 
6.2-6.3 Deployment                                              ████             
7.2 Final Documentation                                              ████        

MILESTONES:
M1 (Week 1):  Project Kick-off
M2 (Week 4):  Scope Freeze (WBS/Gantt approved)
M3 (Week 7):  Design Approval (Figma ready)
M4 (Week 12): Feature Complete (UAT ≥90%)
M5 (Week 14): Alpha Launch (20 clinics, 100+ bookings)
```

---

## 2. WORK PACKAGE DURATIONS

| WBS | Work Package | Duration | Start | End | Resources |
|-----|--------------|----------|-------|-----|-----------|
| 1.1 | Project Initiation | 1.8 weeks | Week 1 | Week 2 | PM |
| 1.2 | Project Planning | 1.6 weeks | Week 2 | Week 4 | Core Team |
| 2.1 | User Research | 2.8 weeks | Week 2 | Week 4 | BA/QA Lead |
| 2.2 | Requirements Definition | 1.8 weeks | Week 4 | Week 5 | PM + BA/QA |
| 2.3 | Requirements Validation | 2 weeks | Week 4 | Week 6 | BA/QA |
| 3.1 | Technical Architecture | 1.4 weeks | Week 5 | Week 6 | PM + Backend |
| 3.2 | Database Design | 4 weeks | Week 5 | Week 8 | Backend Dev |
| 3.3 | UI/UX Design | 4 weeks | Week 5 | Week 8 | UX Designer |
| 4.1 | Customer Mobile App | 4 weeks | Week 7 | Week 10 | Frontend Dev |
| 4.2 | Provider Mobile App | 4 weeks | Week 7 | Week 10 | Full-Stack Dev |
| 4.3 | Admin Dashboard | 4.8 weeks | Week 7 | Week 11 | Frontend + Full-Stack |
| 4.4 | Backend Infrastructure | 5 weeks | Week 6 | Week 10 | Backend Dev |
| 5.3 | Manual Testing | 4 weeks | Week 10 | Week 13 | QA Tester |
| 5.4 | UAT | 2.4 weeks | Week 12 | Week 13 | QA + BA/QA |
| 5.5 | Bug Fixing | 1.2 weeks | Week 13 | Week 13 | Developers |
| 6.1-6.3 | Deployment | 2 weeks | Week 13 | Week 14 | Backend + PM |
| 7.2 | Final Documentation | 1.4 weeks | Week 13 | Week 14 | Core Team |

---

## 3. CRITICAL PATH

**Path:** 1.1 → 1.2 → 2.1 → 2.2 → 2.3 → 3.3 → 4.1 → 5.3 → 5.4 → 5.5 → 6.1 → 6.2 → 6.3 → 7.2 → 7.5

| Characteristic | Value |
|----------------|-------|
| **Total Tasks** | 15 tasks |
| **Duration** | 13.5 weeks |
| **Float** | 0 days (zero slack) |
| **Key Risk** | Any delay on critical path delays project |

---

## 4. MILESTONES

| ID | Milestone | Week | Deliverables | Success Criteria |
|----|-----------|------|--------------|------------------|
| M1 | Project Kick-off | 1 | Signed Charter | Team formed, topic approved |
| M2 | Scope Freeze | 4 | WBS, Gantt, Requirements | Instructor sign-off |
| M3 | Design Approval | 7 | Figma prototypes | SUS ≥65 (5 users) |
| M4 | Feature Complete | 12 | UAT results | Success rate ≥90%, SUS ≥68 |
| M5 | Alpha Launch | 14 | Live app | 20 clinics, 100+ bookings |

---

## 5. WEEKLY RESOURCE LOADING

| Week | PM | BA/QA | Cost | Devs (3) | UX | QA | Total | Utilization |
|------|-----|-------|------|----------|-----|-----|-------|--------------|
| 1 | 30h | 10h | 12h | - | - | - | 52h | 43% |
| 2 | 30h | 30h | 25h | - | - | - | 85h | 71% |
| 3 | 30h | 30h | 28h | - | - | - | 88h | 73% |
| 4 | 30h | 30h | 30h | - | - | - | 90h | 75% |
| 5 | 28h | 28h | 24h | 30h | 40h | - | 150h | 100% |
| 6 | 28h | 28h | 22h | 105h | 40h | - | 223h | 100% |
| 7 | 28h | 28h | 20h | 120h | 40h | - | 236h | 100% |
| 8 | 30h | 30h | 18h | 120h | 40h | - | 238h | 100% |
| 9 | 28h | 30h | 20h | 120h | 40h | 40h | 278h | 100% |
| 10 | 26h | 32h | 22h | 105h | - | 40h | 225h | 100% |
| 11 | 24h | 32h | 24h | 80h | - | 40h | 200h | 100% |
| 12 | 28h | 35h | 24h | 70h | - | 40h | 197h | 100% |
| 13 | 32h | 35h | 26h | 90h | 40h | 40h | 263h | 100% |
| 14 | 28h | 30h | 28h | 65h | - | 40h | 191h | 100% |
| **Total** | **400h** | **420h** | **320h** | **1,080h** | **360h** | **240h** | **3,020h** | - |

**Average Utilization:** 85% (within 70-85% healthy range)

*Note: Devs = Frontend + Backend + Full-Stack (Weeks 5-14). UX Designer (Weeks 5-9, 13 for final polish). QA Tester (Weeks 9-14).*

---

## 6. SCHEDULE RISKS

| Risk | Impact | Mitigation |
|------|--------|------------|
| Critical path delay | +1-2 weeks | Float protection on non-critical tasks |
| QA Tester unavailable Week 11 | +5 days | Backup contractors pre-identified |
| Backend complexity | +3 days | Start 1 week early (Week 5 vs 6) |
| Clinic recruitment slow | M5 failure | Expand to more districts |

---

**End of Gantt Chart**

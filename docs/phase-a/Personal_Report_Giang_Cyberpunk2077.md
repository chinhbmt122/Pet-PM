# PERSONAL REPORT: CYBERPUNK 2077 PROJECT ANALYSIS
**SE358 - Software Project Management | Phase A - Week 1**

**Student:** Đặng Ngọc Trường Giang | **Role:** Project Manager (HomePet Pro) | **Date:** November 25, 2025

---

## 1. PROJECT OVERVIEW

Cyberpunk 2077, developed by CD Projekt Red (CDPR), represents one of gaming's most dramatic project management failures turned redemption stories. Announced in 2012 and actively developed 2016-2020, the game promised revolutionary open-world RPG mechanics set in Night City. After 8 years and three delays, it launched December 10, 2020, with 8 million pre-orders.

The launch was catastrophic: console versions ran at 15-20 FPS (vs. promised 30+ FPS), 5,000+ bugs shipped, and Sony delisted the game for six months. CDPR faced $1.85B in lawsuits and issued $51.2M in refunds. However, through 3 years of updates, the 2.0 patch (2023) restored quality, achieving "Very Positive" Steam reviews and 25M total sales by 2024.

I studied this project through Bloomberg investigations, developer interviews, investor reports, and gaming postmortems. It exemplifies how schedule pressure without quality gates destroys value despite world-class talent and $316M budget.

---

## 2. PMBOK ANALYSIS: SUCCESS & FAILURE FACTORS

**Scope Management - Failure:** CDPR promised 1,000+ reactive NPCs, branching narratives, and revolutionary AI in 2018 E3 demos. At launch, advanced NPC systems, wall-running, metro transit, and police AI were missing or broken. Root cause: No formal scope baseline or change control. Marketing promoted features developers had cut. Post-launch, the 2.0 update (2023) restored scope discipline—focusing on core systems (police AI, skill trees) rather than chasing new features enabled redemption.

**Schedule Management - Critical Failure:** Timeline suffered three delays (2019 → April 2020 → Sept 2020 → Dec 2020). Console optimization wasn't prioritized until 2020, creating 6-month critical path bottleneck. Facing investor pressure, CEO declared "December 10 is final" in October 2020, forcing 100-hour work weeks and "ship broken, patch later" mentality. **Lesson:** Schedule pressure without quality gates destroys value. CDPR should have identified console optimization as critical path task in 2019, not 2020, and established hard quality gates (e.g., "30+ FPS on consoles required for launch").

**Cost Management - Masked by Revenue:** Industry estimates: $316M development + $120M marketing + $50M post-launch fixes = **$486M total cost**. Refunds ($51.2M) and lawsuits ($1.85B settlement) compounded costs. Revenue reached $780M (25M copies by 2024), achieving profitability but only 60% ROI vs. projected 200%+. Each delay added $30-40M in labor (400+ developers × 3-6 months). CDPR's financial reserves from Witcher 3 provided survival buffer most studios lack.

**Quality Management - Defining Failure:** Promised 30+ FPS and <100 critical bugs; shipped 15-25 FPS and 5,000+ bugs. Only 50 QA testers for 100+ hours of content with hundreds of branching paths = inadequate coverage. No console QA until 2020, no public beta testing (secrecy over quality), and management dismissed bug reports as "acceptable for day-one patch." Launch Metacritic: 57 (console), 86 (PC). Patch 2.0 (2023) overhauled systems, achieving 80% positive Steam reviews. **Lesson:** Quality cannot be patched in—it must be built in through UAT, platform-parity testing from day one, and quality gates at milestones.

**Resource Management - Talent ≠ Process:** 500+ developers (including veterans from BioWare, Bethesda, Rockstar) couldn't compensate for process failures. Marketing budget ($120M) exceeded QA budget (~$30M), signaling misaligned priorities. Lead programmer departure (2019) created AI knowledge gaps never recovered. Contractor crunch exploitation led to high turnover.

**Risk Management - Identified but Ignored:** Five critical risks materialized: (R1) Console performance <30 FPS → Sony delisting, (R2) Scope exceeds timeline → Late messy cuts, (R3) Investor pressure → Launched broken, (R4) Crunch burnout → Mandatory 100-hour weeks, (R5) Overhype → Unrealistic expectations. Developers warned management about console issues in 2019, but management chose "ACCEPT" strategy, gambling marketing would overcome quality problems. No risk triggers defined (e.g., "If FPS <25 at M4, delay 6 months"). Post-launch, 2.0 update delayed 4 months for quality—showing learned discipline.

---

## 3. LESSONS LEARNED & APPLICATION TO HOMEPET PRO

**What I Would Have Done Differently as PM:**

1. **Establish Quality Gates at Milestones** - M1 Scope Freeze (no new features after vertical slice), M2 Alpha (if console FPS <30, auto-delay 6 months), M3 Beta (public testing with 10,000+ players), M4 Gold (objective go/no-go, not investor pressure).

2. **Apply Critical Path Method Early** - Identify console optimization as critical path in 2018 (not 2020), allocate 30% engineering to platform parity from day one, schedule 6-month optimization buffer.

3. **Implement Scope Change Control** - Formal SCR process after M1, marketing cannot promise unapproved features, every addition requires schedule/cost/quality impact analysis.

4. **Align Marketing with Reality** - Marketing attends milestone reviews, promotional materials require engineering sign-off, transparent development updates manage stakeholder expectations.

5. **Proactive Risk Mitigation** - Define risk triggers (e.g., "If >50% QA reports 'unacceptable' console performance at M3, auto-delay 3 months"), PM authority to delay if quality gates fail, budget 20% time buffer for polish.

**Application to HomePet Pro:**

**Schedule Management (My Responsibility):** Our Gantt Chart has M1-M5 with quality gates (M4 requires UAT ≥90%). I've identified critical path (Business Analysis → Customer App Dev → System Testing = 13.5 weeks), monitoring weekly. If Week 11 UAT <90%, I'll advocate 1-week delay to fix issues—no "ship it broken" mentality.

**Scope Management:** Charter/WBS define Phase 1 (3 PWAs, 20 clinics, cash only). Payment gateway, native apps, multi-city = OUT OF SCOPE. If clinics request mid-project features, we follow SCR process: document → assess impact → defer to Phase 2. M2 Scope Freeze (Week 4): no new features after.

**Quality Management:** Pilot UAT Week 11 (5 users), full UAT Week 13 (20-30 participants). Standards: UAT ≥90%, SUS ≥4.0, Lighthouse ≥90 = go/no-go criteria, not aspirations.

**Risk Management:** Creating Risk Register Week 5 BEFORE risks materialize (scope creep, UAT failure, resource constraints). Response plans ready (e.g., SCH-03 UAT <90% → Pilot UAT Week 11 catches issues early).

**Resource Management:** Simulating 7-person team (3,020h) while acknowledging 3-student reality. Realistic 14-week timeline with buffers—no unsustainable crunch for academic project.

**Key PM Principle Learned:**

**"Schedule pressure without quality gates destroys more value than delays."**

Cyberpunk lost $1.85B lawsuits + $51M refunds + 6 months PlayStation revenue by launching 3-6 months early. A 3-month delay ($40M labor cost) would have saved $1.9B+ in damage control. ROI of quality is overwhelmingly positive.

As HomePet Pro PM: **Better to delay and deliver quality than rush and destroy value.** M4 quality gate non-negotiable. If UAT Week 11 reveals critical issues, I'll advocate fixing before M5 launch—even if SE358 submission delayed 1 week. PM process integrity > arbitrary deadline.

---

**End of Personal Report - Đặng Ngọc Trường Giang**

# PERSONAL REPORT: NO MAN'S SKY PROJECT ANALYSIS
**SE358 - Software Project Management | Phase A - Week 1**

**Student:** Lê Hùng Chính | **Role:** BA/QA Lead (HomePet Pro) | **Date:** November 25, 2025

---

## 1. PROJECT OVERVIEW

No Man's Sky, developed by Hello Games (UK indie studio), represents gaming's most dramatic redemption arc driven by transparent communication and quality perseverance. Founded by Sean Murray (ex-EA/Criterion), the 15-person team announced this ambitious space exploration game in 2013 with a revolutionary promise: a procedurally generated universe of 18 quintillion planets, each with unique ecosystems, wildlife, and resources—all explorable in multiplayer.

The August 9, 2016 launch was catastrophic. Despite 212,000 concurrent Steam players on Day 1 and $78M revenue in the first month, the game delivered only 30-40% of promised features. Multiplayer was absent (despite explicit promises), planets were repetitive (not uniquely diverse), and core systems (base building, freighters, story) were missing. Steam reviews plummeted to 30% positive ("Mostly Negative"), Reddit r/NoMansSkyTheGame erupted in fury, and Sean Murray faced death threats. The Advertising Standards Authority (UK) investigated false advertising claims.

However, Hello Games responded with unprecedented commitment: 7+ years of free updates (30+ major patches) adding multiplayer, base building, VR support, settlements, freighters, expeditions, and complete visual overhauls. By 2023, Steam reviews recovered to 70% positive ("Mostly Positive"), the game sold 10M+ copies, and Sean Murray earned industry respect for "fixing a broken promise." No Man's Sky won "Comeback of the Year" awards and became a case study in redemption through quality iteration.

I studied this project as a BA/QA professional analyzing requirements management failures and quality recovery strategies. I followed launch reviews, developer update logs (Hello Games' patch notes are meticulously detailed), Internet Historian's documentary "The Engoodening of No Man's Sky," and postmortem articles. This project exemplifies how requirements validation failures destroy launch success, but transparent communication and iterative quality improvement can restore stakeholder trust—critical lessons for my BA/QA role in HomePet Pro.

---

## 2. PMBOK ANALYSIS: SUCCESS & FAILURE FACTORS

**Scope Management - Requirements Overpromise:** Sean Murray's 2014-2016 interviews promised: multiplayer encounters ("You can meet other players, though universe is so vast it's rare"), diverse ecosystems ("Every planet has unique physics, creatures, plants"), faction warfare, planetary rotation affecting climate, complex trading systems, and deep crafting. At launch, multiplayer was **completely absent** (two players at same coordinates saw different instances), planets used ~10 biome templates (repetitive, not unique), and promised systems were placeholder-level quality. Root cause: Murray conflated "vision" (what game could become) with "MVP" (what would ship). No formal requirements traceability matrix linked promises to deliverable scope. Post-launch, updates systematically delivered missing features: NEXT update (2018) added multiplayer, Origins (2020) diversified biomes, Frontiers (2021) added settlements. **Lesson:** Distinguish aspirational vision from committed scope baseline.

**Schedule Management - Rushed by Publisher:** Originally Sony exclusive announced at 2013 VGX Awards, the game entered 4-year development (2013-2016). Sony's marketing push created immense hype (E3 2014, 2015 stage presentations), but development suffered two setbacks: (1) 2013 office flood destroyed servers and work, (2) Sean Murray received death threats after delays. Facing Sony's marketing commitments and Hello Games' financial constraints (self-funded studio burning cash), Murray committed to August 2016 launch despite knowing multiplayer wasn't ready. Timeline: 2013-2014 prototyping, 2014-2016 production, June→August 2016 two-month delay (too short to complete missing features). **Lesson:** Schedule pressure from publishers/investors requires PM to enforce scope cuts transparently. Should have launched as "Early Access" with clear roadmap (like Hades did successfully).

**Cost Management - Indie Budget Constraints:** Hello Games self-funded development (~$10M estimated, vs AAA $50-100M budgets). Small team (15 developers) meant low burn rate but limited capacity. Sony provided marketing support (estimated $5-10M promotional budget for E3 appearances, trailers) but not development funding. Launch revenue ($78M first month) exceeded costs by 600%+, providing financial runway for 7 years of free updates. However, reputation cost was immeasurable—refund requests, legal threats, and "Sean Murray liar" memes damaged trust. Post-launch support costs (~$2-3M annually for 15-person team × 7 years = $14-21M) were funded by ongoing sales. **Lesson:** Financial success doesn't equal project success if stakeholder trust is destroyed. Budget should allocate contingency for post-launch quality fixes if launching incomplete.

**Quality Management - BA/QA Failures:** This is where Hello Games catastrophically failed. **Requirements Validation:** Sean Murray's interviews weren't reviewed by BA for feasibility—he promised systems not yet designed. **Acceptance Criteria:** No documented AC for "multiplayer encounters"—if it existed, it would have revealed client-side instancing prevented player visibility. **Testing Strategy:** 15-person team had ~2-3 QA testers (13% capacity, vs industry 20-30%). No public beta despite procedural generation's unpredictability (players would have discovered repetitive biomes pre-launch). **Defect Management:** Launch shipped with critical bugs (infinite money exploit, corrupted saves, crashes every 30-90 min on PS4). Quality standards undefined—no SUS survey, no UAT with real players. Post-launch, Hello Games implemented rigorous QA: Foundation update (Nov 2016) fixed 1,000+ bugs, subsequent updates had extensive internal testing + public experimental branches (PC). By 2023, crash rates dropped to <1% (from ~15% at launch). **Lesson:** Quality gates prevent launch disasters. BA must validate requirements feasibility before PM commitment, QA must enforce UAT before gold master.

**Resource Management - Small Team Heroics:** 15 developers (3 programmers, 4 artists, 2 designers, 2 QA, Sean Murray PM/coder, 4 support roles) attempted AAA-scale ambition. Strengths: Agile team dynamics, low communication overhead, passionate ownership. Weaknesses: Key person dependencies (Sean Murray wrote 50%+ of codebase, wore PM/dev/spokesperson hats simultaneously), burnout risk (7-year post-launch support marathon), no specialized roles (BA, scrum master, dedicated QA lead). Post-launch, team grew to ~25 (added QA, specialized artists/designers), enabling faster update cadence. **Lesson:** Small teams enable agility but need role clarity. HomePet Pro's 3-student simulation must acknowledge capacity limits—better to cut scope than commit unachievable features.

**Risk Management - Identified but Unmitigated:** Five critical risks materialized: (R1) Multiplayer technical infeasibility → Shipped without it despite promises, (R2) Procedural generation repetition → Players discovered pattern limits in 48 hours, (R3) Overhype backlash → Reddit/YouTube fury, death threats, (R4) Legal/regulatory scrutiny → ASA investigation for false advertising, (R5) Reputation damage → "Sean Murray liar" became meme, affecting future projects. Sean Murray later admitted (2018 IGN interview): "I knew multiplayer wasn't ready but felt pressured to launch." Risk response was ACCEPT (ship incomplete, fix post-launch), gambling that revenue would fund recovery. It worked financially but destroyed trust. **Lesson:** Transparency mitigates reputation risk. If Murray had said "multiplayer coming in 6-month update" pre-launch, backlash would have been 80% less severe. Honesty > hype.

---

## 3. LESSONS LEARNED & APPLICATION TO HOMEPET PRO

**What I Would Have Done Differently as BA/QA Lead:**

1. **Requirements Traceability Matrix (RTM)** - Document every Sean Murray promise in interviews/demos (e.g., "multiplayer encounters"), trace to design docs and code implementation. Flag "NOT IMPLEMENTED" items pre-launch. Escalate to PM: "We have 15 committed features only 6 delivered—recommend scope cut announcement or delay."

2. **Acceptance Criteria for All Features** - Multiplayer AC: "Player A at coordinates (X,Y,Z) must see Player B avatar within 10m radius, verified through 100 test scenarios." If AC fails in testing, feature status = RED, blocks gold master approval.

3. **Public Beta Testing (UAT)** - Launch 3-month beta with 10,000 players before August 2016 release. Collect feedback: biome repetition (discovered in 48h), missing multiplayer (discovered Day 1), crashes (discovered constantly). Use findings to either delay 6 months or transparently cut scope.

4. **Quality Gates at Milestones** - M1 (2014): Prototype vertical slice with 3 planets—validate procedural diversity works. M2 (2015): Alpha with 100 planets—measure repetition rate, if >50% similar biomes, redesign algorithm. M3 (2016): Beta with all features or NONE (no placeholder systems). M4 (July 2016): Gold master requires <100 critical bugs, crash rate <5%, UAT survey ≥80% positive.

5. **Transparent Roadmap Communication** - Work with Sean Murray to publish honest roadmap: "Launch: single-player exploration, base building, trading. Post-Launch (6 months): Multiplayer. Post-Launch (12 months): Factions, complex economy." Set realistic expectations = manageable backlash.

**Application to HomePet Pro:**

**Requirements Validation (My BA Responsibility):** I will create RTM linking Charter objectives to WBS work packages to UAT test scenarios. Every feature in scope baseline must have documented AC. If clinic stakeholders request "insurance payment" mid-project, I'll assess: Is this Phase 1 MVP or Phase 2? If Phase 2, transparently communicate timeline. No overpromising features we can't deliver in 14 weeks.

**Quality Standards Definition:** HomePet Pro's quality criteria (UAT ≥90% success, SUS ≥4.0, Lighthouse ≥90) will be documented Week 2, tracked at every milestone. If Week 11 pilot UAT <90%, I'll escalate to PM: "We need 1-week delay to fix critical usability issues before M5 launch." Quality gates are non-negotiable.

**UAT Planning:** Week 11 pilot UAT (5 pet owners + 3 clinic staff), Week 13 full UAT (20-30 participants). Test scenarios cover: booking flow, provider onboarding, admin verification, payment (cash), notifications. If scenarios fail, we fix—no "patch later" mentality like No Man's Sky.

**Scope Cut Transparency:** If Technical Writer or UX Designer identifies features requiring >10% timeline extension (e.g., offline mode for Provider App), I'll propose SCR: "Defer to Phase 2, communicate to stakeholders." Better to under-promise and over-deliver than No Man's Sky's over-promise and under-deliver.

**Testing Strategy:** Our QA pyramid: Unit tests (Week 7-10 by developers), Integration tests (Week 10-11 by QA Tester), System tests (Week 11-12 by QA Tester + BA), UAT (Week 11-13 by real users). Each layer has defined coverage % (80% unit, 60% integration, 100% critical path system, 90% UAT success). If any layer fails threshold, we don't advance to next milestone.

**Stakeholder Communication (Team Responsibility):** Weekly status reports to instructor (course sponsor) and bi-weekly clinic interviews (service provider stakeholders). If risks materialize (e.g., developer capacity constraint Week 8), we communicate immediately with mitigation plan—not hide until launch disaster.

**Key BA/QA Principle Learned:**

**"Requirements validation failures destroy launch; transparent communication and iterative quality improvement restore trust."**

No Man's Sky's launch was preventable. If BA had validated Sean Murray's promises against technical feasibility, if QA had enforced UAT before launch, if PM had transparently cut scope or delayed—the catastrophe wouldn't have happened. However, Hello Games' 7-year redemption proved: honest communication ("we know we failed, here's our plan") + relentless quality updates (30+ free patches) can rebuild stakeholder trust.

As HomePet Pro BA/QA Lead: **My job is to be the "bad cop" who says NO to unrealistic features, YES to quality gates, and TRANSPARENT about project health.** I'd rather tell our instructor Week 8 "We're cutting offline mode to protect 14-week deadline" than launch Week 14 with broken features and excuses. Sean Murray's redemption took 7 years—we have 14 weeks. Quality must be designed in, not patched in.

---

**End of Personal Report - Lê Hùng Chính**

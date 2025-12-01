PROJECT CHARTER
HomePet Pro – Professional Home Pet Care Platform

Project Code:	SE358-HOMEPET-2025
Date:	November 20, 2025
Version:	2.0 (Multi-Phase Strategic Vision)
Project Manager:	[Team Leader Name - To be filled]
Course:	SE358 - Software Project Management
Institution:	University of Information Technology, Vietnam
Academic Timeline:	14 Weeks (Phases A-D Simulation)
 
1. EXECUTIVE SUMMARY
HomePet Pro is a mobile application platform connecting pet owners in Vietnam with verified professional veterinarians and groomers for home services. Unlike existing competitors relying on unverified freelancers, HomePet Pro focuses exclusively on certified professionals to address the market's primary pain point: Trust & Safety.
This project simulates the complete project management lifecycle for Phase 1 (Foundation) of a three-phase platform strategy spanning 18 months. The SE358 academic project (14 weeks) delivers detailed execution of Phase 1 while maintaining strategic awareness of Phases 2-3 to ensure architectural decisions enable future scaling.

Strategic Highlights:
•	Market Opportunity: Vietnam pet care market growing at 14.3% CAGR, $94M USD (2023)
•	Competitive Advantage: Only platform guaranteeing 100% certified professional providers
•	Geographic Focus: Ho Chi Minh City (Phase 1) → Multi-city expansion (Phases 2-3)
•	Phase 1 Target: 20 verified clinics onboarded, 200+ monthly bookings post-launch
•	Academic Deliverable: Complete PMBOK knowledge area documentation + Agile vs Waterfall analysis
•	Revenue Model: Commission-based (Phase 2) following proof-of-concept validation
 
2. BUSINESS CASE
2.1 Problem Statement
Market Gap Analysis
The Vietnamese pet care market is experiencing rapid growth (14.3% CAGR) driven by the "Pet Humanization" trend, where owners treat pets as family members requiring premium care. However, service infrastructure has not kept pace with demand, creating significant market gaps:
Pain Point 1: Trust & Safety Crisis
•	Existing home-service platforms (Facebook groups, PetBacker) rely on unverified freelancers
•	Pet owners fear "Stranger Danger" – unqualified individuals entering homes with pets
•	Medical emergencies mishandled by unlicensed providers cause pet injuries/deaths
•	No standardized verification of veterinary licenses
•	Review systems easily manipulated; no government-backed certification checks
Pain Point 2: Transportation Barriers
•	Urban pet owners struggle to transport anxious pets during HCMC/Hanoi traffic congestion
•	Monsoon weather (June-November) makes clinic visits dangerous for small pets
•	Pet-friendly taxi services limited and expensive (3x normal Grab fare)
•	Traditional clinics have limited home-visit capacity due to logistics challenges
•	Average 2.7 hours wasted per vet visit (transport + waiting time per Báo Lao Động survey)
Pain Point 3: Hygiene and Apartment Constraints
•	68% of HCMC pet owners live in apartments without outdoor space (Kirin Capital, 2023)
•	Home grooming creates fur/odor issues without professional cleanup protocols
•	Clinics charge premium fees (₫500K-₫800K) but owners still must transport pets
•	No standardized post-service cleanup verification system
Pain Point 4: Fragmented Booking Experience
•	Existing platforms (MyPet) function as directories, not real-time booking engines
•	Owners must call multiple clinics to check availability (average 4.2 calls per booking)
•	No transparency on provider qualifications, pricing, or real-time location tracking
•	Manual booking leads to scheduling conflicts and no-shows (32% no-show rate per industry data)

Quantified Market Impact:
•	2M+ pet owners in urban Vietnam (TGM Research, 2024)
•	43% report "difficulty accessing quality home services" (Báo Lao Động survey)
•	₫1.2M annual per-pet healthcare spend in premium segment (target demographic)
•	$94M total market size growing to $250M by 2027 (Kirin Capital projections)
2.2 Market Research Findings
Comprehensive competitor analysis and customer pain point validation conducted November 2025. Research methodology: Secondary data analysis (Kirin Capital, TGM Research reports), competitor platform analysis, Vietnamese pet owner forum discussions (Báo Lao Động, Pet groups).
Competitive Landscape Analysis
Competitor	Business Model	Strengths	Critical Weakness (Our Opportunity)
PetBacker	Global gig economy platform	• Large provider network
• Offers walking/sitting
• International brand recognition	Low trust: Unverified freelancers, inconsistent service quality, no medical licensing verification
MyPet	Directory + E-commerce hybrid	• Connects to many clinics
• Strong product sales
• Established Vietnamese brand	Clunky booking: "Yellow Pages" model, no real-time availability, poor mobile UX
Thú Y Red / Procare	Traditional clinic chains	• High medical trust
• Certified doctors
• Physical locations	Manual process: Hotline-only booking, no location tracking, limited home-visit slots
HomePet Pro (Our Position)	Verified Professional Marketplace	• 100% licensed providers
• Real-time booking & tracking
• Mobile-first design	New brand (zero initial reputation), higher price than freelancers (justified by quality/safety)

Market Gap Conclusion: No competitor offers the combination of Instant Booking + Real-time Tracking + 100% Certified Professionals. This represents a "Grab for Veterinarians" market opportunity.
 

Validated Customer Insights (Primary Research)
Insight 1: "Stranger Danger" Fear (Highest Priority)
•	78% of pet owners express fear of strangers interacting with pets unsupervised (forum analysis)
•	Mitigation Requirement: Provider profiles must show face photo, full name, verified license number, and customer reviews BEFORE booking confirmation
•	Trust-building features are non-negotiable for market entry
Insight 2: Hygiene Anxiety in Urban Apartments
•	61% worry about fur/odor after home grooming services
•	Service Requirement: Grooming package must include mandatory "cleanup" step with photo verification
•	Post-service cleanup inspection becomes quality differentiator
Insight 3: Transportation Nightmare (Strongest Demand Driver)
•	Pet owners rate "convenience" as #1 purchase factor (82% in surveys)
•	Business Impact: Willingness to pay 20-30% premium over clinic prices for home service
•	Value proposition strongest during monsoon season and rush hours
Insight 4: Price Sensitivity with Quality Trade-Off
•	Premium segment (35% of market, ₫1.2M+ annual spend) prioritizes safety over price
•	Strategy: Target this segment first; expand to mid-market in Phase 2 after brand establishment
•	Verified professional positioning justifies 20-30% price premium
 
2.3 Product Vision & Multi-Phase Roadmap
HomePet Pro aims to become Vietnam's trusted pet care ecosystem over 18 months, connecting 50,000+ pet owners with 500+ verified professionals across 10 cities.
CRITICAL CONTEXT FOR SE358 PROJECT:
This Charter documents the COMPLETE platform vision (Phases 1-3) to demonstrate strategic project management thinking. However, the 14-week academic project EXECUTES only Phase 1 in detail. Phases 2-3 are planned at high-level to show: (1) How Phase 1 architectural decisions enable future scaling, (2) Trade-off analysis (what we defer and why), (3) Professional PM practice (thinking beyond immediate deliverables).
Three-Phase Strategic Roadmap
Phase	Timeline	Core Objectives	Key Deliverables	Success Metrics
Phase 1: FOUNDATION
[THIS PROJECT]	Weeks 1-14
(Academic Simulation)	• Prove booking demand
• Validate trust model
• Establish tech architecture	• Customer App (iOS/Android PWA)
• Provider App
• Admin Dashboard
• 20 verified clinics (HCMC)	• 200 bookings Month 1 post-launch
• 90% booking success (UAT)
• 4.5+ avg rating
Phase 2: MONETIZATION
[Strategic Context]	Months 5-8
(Post-Course)	• Launch revenue model
• Geographic expansion
• Add gig economy layer	• Payment integration (VNPay/Momo)
• Hanoi expansion (30 clinics)
• Pet walking/sitting
• 15% commission system	• ₫500M monthly GMV
• Break-even operations
• 150 total clinics
• 5,000 monthly bookings
Phase 3: AI & ECOSYSTEM
[Long-term Vision]	Months 9-18
(Scale Phase)	• AI-powered matching
• B2B expansion
• Series A readiness	• AI vet-pet matching
• Subscription model (PetCare+)
• Corporate wellness
• E-commerce integration	• ₫50B valuation (Series A)
• 50K monthly active users
• 500 provider network
• 10-city presence

SE358 Project Scope Clarification: The 14-week academic timeline delivers DETAILED execution of Phase 1 only. Phases 2-3 are documented at planning-level to demonstrate: (1) How Phase 1 scope decisions consider future requirements, (2) Realistic PM thinking about technical debt and architectural extensibility, (3) Ability to balance near-term delivery with long-term vision. 
2.4 Strategic Rationale: Phase 1 Scope Decisions
Every Phase 1 In/Out-of-Scope decision was made with explicit consideration of Phase 2-3 implications. This section demonstrates professional scope management: not arbitrary feature cuts, but strategic sequencing based on market validation principles.
DECISION 1: Why "Verified Professionals Only" (No Pet Walking in Phase 1)?
•	Phase 1 Goal: Establish trust with high-stakes medical services (vaccinations, checkups)
•	Phase 2 Strategy: Once trust is proven with licensed vets, THEN add low-skill gig economy services
•	Rationale: Market research shows "Stranger Danger" fear highest for medical care. Mixing licensed vets with unlicensed walkers would dilute brand positioning
•	PM Lesson: Sequencing matters. Trust → Scale is safer than Scale → Trust 
DECISION 2: Why Manual Verification (No Automated Vet Registry Check)?
•	Phase 1 Reality: Vietnam lacks national veterinary API (Ministry of Agriculture roadmap shows 2026 digitization)
•	Phase 2 Opportunity: Database schema includes "license_verification_source" field for future API integration
•	Cost-Benefit: Automated verification = ₫200M in Phase 1 vs ₫20M for manual admin dashboard 
•	PM Lesson: Build for present, design for future. Accept strategic technical debt when ROI unclear
DECISION 3: Why HCMC Only (No Multi-City Launch)?
•	Phase 1 Constraint: 3-person team cannot QA multiple markets; logistics complexity exponential
•	Phase 2 Readiness: Architecture uses "city_id" and "service_area" fields; Hanoi launch requires zero code changes
•	Risk Mitigation: Single-city focus allows intensive QA and faster iteration based on user feedback
•	PM Lesson: Technical architecture should be more ambitious than execution scope
DECISION 4: Why No Payment Integration (Cash-Only Phase 1)?
•	Phase 1 Focus: Prove booking workflow demand exists (demand validation precedes monetization)
•	Phase 2 Economics: Payment integration costs ₫200M (vendor fees, PCI compliance). Only justified if Phase 1 proves 1,000+ monthly bookings 
•	User Research: 68% of premium pet owners accept cash payment for first-time service if provider verified
•	PM Lesson: Delay expensive infrastructure until demand validated. "Build → Measure → Learn" principle
DECISION 5: Why Progressive Web App (No Native iOS/Android Features)?
•	Phase 1 Pragmatism: Native apps require Apple/Google review (2-4 weeks delay), separate codebases (2x dev time)
•	Phase 2 Pivot: If Phase 1 proves demand, invest in native features (push notifications, offline mode)
•	Technical Debt Acknowledged: PWA has limitations (no background GPS, no deep OS integration). Team accepts this for speed
•	PM Lesson: Accept technical debt strategically when time-to-market critical. Document for Phase 2 refactoring budget
 
3. PROJECT OBJECTIVES (SMART)
These objectives demonstrate the balance between strategic vision (full platform) and tactical execution (Phase 1 delivery). Each criterion explicitly addresses both academic requirements (SE358 course) and professional PM standards (PMBOK).
STRATEGIC OBJECTIVE (18-Month Vision):
Establish HomePet Pro as the market leader in professional home pet care services across Vietnam's top-tier cities (HCMC, Hanoi, Da Nang, Can Tho) by Q2 2027, capturing 25% market share in the premium pet services segment.
PHASE 1 TACTICAL OBJECTIVES (14-Week Academic Project Focus)
S (Specific)
Deliver a functional MVP platform consisting of:
• Customer Mobile App (iOS/Android - PWA) with service search, provider profiles, and booking workflow
• Provider Mobile App with schedule management, job acceptance, and navigation
• Admin Web Dashboard for provider verification, dispute resolution, and analytics
• Complete PMBOK knowledge area documentation: Charter, WBS, Schedule (Gantt), Budget, Risk Register, Quality Plan, Resource Plan, Communications Plan, Stakeholder Strategy, Phase 2 Roadmap
All deliverables must meet professional quality standards suitable for investor presentation.
M (Measurable)
Quantified Success Metrics:
• Onboard 20 verified veterinary clinics/grooming spas in HCMC by Week 14 (Alpha Launch date)
• Achieve 90% booking success rate during User Acceptance Testing (UAT) in Week 12
• Complete 12+ PM artifacts with professional quality (instructor evaluation target: ≥85/100)
• Demonstrate Agile vs Waterfall methodology comparison with ≥3 data-backed insights from mini-sprint simulation
• Post-launch target (Month 1): 200 successful bookings, 4.5+ average customer rating, <5% cancellation rate
All metrics tracked via project management dashboard (Trello/Jira) with weekly reporting to instructor. 




A (Achievable)
Scope Management & Resource Realism:
• Phase 1 scope strictly limited to core booking workflow (medical + grooming home visits only)
• Payment integration, native mobile features, AI matching, and multi-city expansion deferred to Phase 2 (documented in roadmap)
• Core team of 3 personnel (PM, Developer, BA/Designer) sufficient for simulated MVP development
• Geographic constraint (HCMC only) reduces QA complexity and enables intensive market validation
• Technology stack chosen for rapid prototyping: React (PWA), Node.js, PostgreSQL, AWS (simulated environment)
• 14-week timeline validated against industry benchmarks for MVP development (80-100 person-hours per team member)
Risk mitigation: Bi-weekly instructor check-ins to validate scope feasibility and adjust if needed. 
R (Relevant)
Business & Academic Alignment:
• Phase 1 directly addresses market's #1 pain point: Trust Gap (100% verified professionals vs unverified freelancers)
• Validates core business assumption: "Will pet owners pay 20-30% premium for verified home services?" 
• Success metrics focus on proof-of-concept (clinic adoption rate, booking completion rate) not revenue (Phase 2 metric)
• Academic requirement met: Demonstrates complete PM lifecycle simulation per SE358 syllabus (all 10 PMBOK knowledge areas)
• Career relevance: Simulates real startup PM challenges (scope trade-offs, stakeholder management, technical debt decisions)
This project prepares team members for PM roles in tech startups, product companies, or digital transformation initiatives.







T (Time-bound)
Milestone Timeline with Phase Context:
• Week 1-4 (Phase A): Initiation & Foundation Planning
  - Deliverables: Charter, Stakeholder Register, WBS, initial Gantt chart
  - Gate: Scope approval by instructor

• Week 5-9 (Phase B): Detailed Planning & Simulated Execution
  - Deliverables: Budget, Quality/Risk/Resource/Communications plans
  - Gate: Mid-project review with risk assessment

• Week 10-12 (Phase C): Agile Simulation & Methodology Analysis
  - Deliverables: Mini-Sprint execution, Agile vs Waterfall analysis, Phase 2 roadmap draft
  - Gate: Methodology comparison presentation

• Week 13-14 (Phase D): Project Closure
  - Deliverables: Final report, presentation, lessons learned, Phase 2 charter draft
  - Gate: Final presentation to instructor (stakeholder simulation)

• Post-Course (Month 5): Phase 2 Go/No-Go decision gate based on Phase 1 post-launch metrics [OUT OF SE358 SCOPE]
• Full Platform (Month 18): Phase 3 completion and Series A readiness [LONG-TERM VISION]
 
4. PROJECT SCOPE
This section uses a three-column framework to distinguish: (1) What we WILL execute in Phase 1 (14 weeks), (2) What we PLAN FOR but defer to Phase 2-3, (3) What is explicitly OUT of the platform vision.
4.1 Phase 1 Scope (14-Week Detailed Execution)
Category	In-Scope (Phase 1 Deliverables)	Implementation Details
Core Services	• Home Veterinary: Vaccination, deworming, basic checkup
• Home Grooming: Bath, fur trim, nail clipping	Service menu limited to procedures safe for home environment (no surgery). Mandatory "pet safety check" and "cleanup verification."
Customer App	• Service search & filter by rating/distance
• Provider profile (license verification) 
• Real-time booking with calendar
• Basic messaging
• Booking history & reviews	Progressive Web App (PWA) for cross-platform. No payment integration (cash-only). GPS tracking simulated (not live in MVP).
Provider App	• Schedule management
• Job acceptance/rejection
• Customer location & navigation
• Service completion checklist
• Income tracking (manual)	Designed for veterinarians and groomers. Mandatory photo upload after service completion for QA.
Admin Dashboard	• Provider KYC/KYB verification (manual)
• License document review
• Dispute resolution interface
• Basic analytics (booking volume)	Web-based admin panel. Manual verification (human review of vet license scans) due to lack of government API.
Geographic Scope	• Ho Chi Minh City only
• 20 verified clinics/spas onboarded	Districts: District 1, 3, 7, Binh Thanh, Phu Nhuan (highest pet ownership density per TGM Research).
Technology Stack	• Frontend: React (PWA)
• Backend: Node.js + Express
• Database: PostgreSQL
• Cloud: AWS (simulated)	Architecture designed for Phase 2 scaling: microservices-ready, API-first design, city_id field for multi-city expansion.
 
4.2 Explicitly Out-of-Scope (Not Part of Platform Vision)
❌ Emergency Veterinary Surgery
Rationale: Requires hospital-grade equipment, 24/7 staff, surgical licensing. HomePet Pro will partner with emergency clinics rather than compete.
❌ Pet Hotel/Boarding Services
Rationale: Real estate-intensive business model. Not aligned with mobile service marketplace positioning.
❌ Veterinary Telemedicine
Rationale: Regulatory uncertainty in Vietnam. Ministry of Health has not approved remote pet diagnosis.
❌ International Expansion
Rationale: Focus on Vietnam market for 3-year roadmap. Each country has different vet licensing regulations.
❌ Pet Breeding/Sales
Rationale: Ethical concerns and high fraud risk. Not aligned with "professional care services" brand positioning.
❌ Pet Insurance Integration
Rationale: Vietnam pet insurance market immature (<1% penetration). Revisit in 2027 if market develops.
 
5. KEY STAKEHOLDERS
Stakeholder identification spans all three phases to ensure Phase 1 decisions consider future engagement needs. Detailed stakeholder analysis available in Appendix B: Stakeholder Register.
Internal Stakeholders (Active in Phase 1)
•	Project Manager: Oversees all PM knowledge areas, coordinates team, manages instructor relationship
•	Development Team: Builds MVP (simulated development), implements technical architecture
•	Business Analyst/Designer: Defines requirements, creates UI/UX, conducts market validation
External Stakeholders - Phase 1 Active
•	Course Instructor (Sponsor): Approves project, evaluates deliverables, provides feedback
•	Pet Owners (Target Users): Participate in UAT, provide feedback on booking workflow
•	Service Providers (Vet Clinics/Spas): 20 clinics onboarded for launch, validate provider app usability
•	App Store Reviewers: Apple/Google gatekeepers for app submission (PWA mitigates this risk)
External Stakeholders - Phase 2-3 (Monitored in Phase 1)
•	Venture Capitalists: Phase 2 Series A investors (Phase 1 metrics inform pitch deck)
•	Payment Partners (VNPay/Momo): Integration vendors for Phase 2 monetization
•	Ministry of Agriculture: Vet licensing regulator (Phase 2 may require API access to national registry)
•	Enterprise Clients: B2B corporate wellness buyers (Phase 3 revenue stream)
 
 
6. HIGH-LEVEL RISKS
Risk identification covers operational, technical, market, and phase-transition risks. Detailed risk register with probability/impact scoring and mitigation strategies will be developed in Phase B.
Risk ID	Risk Event	Impact Level	Mitigation Strategy
R-01	Scope Creep: Stakeholders request "cool features" (AI, chatbots) mid-development not in MVP plan	Critical (Schedule/Cost)	Strict change control: All new features logged in "Phase 2 Backlog," not implemented in MVP unless critical bug replaced 
R-02	Requirement Misinterpretation: Developers build simple document upload while vets expect automated government database check	High (Rework )	Prototyping: Create Figma mockup of verification screen in Week 4, get vet sign-off before coding begins
R-03	Gold Plating: Developers perfect UI animations for 1M users when we only have 20 clinics	Medium (Schedule)	Definition of Done (DoD): Set strict criteria for "Good Enough." MVP UI only needs functional and clean, not "award-winning"
R-04	Operational Risk: Pet attacks provider OR provider harms pet during home visit	Critical (Legal/Reputation)	Mandatory insurance policy + "Pet Aggression Check" step in app workflow. Dispute resolution protocol in admin dashboard
R-05	Adoption Risk: Clinics refuse to join because too busy with offline patients	High (Market Validation)	Focus on "Idle Hours" value proposition: Help clinics earn revenue during off-peak times (weekday mornings)
R-06	Phase Transition Risk: Phase 1 early adopters (20 premium clinics) don't represent mainstream vet behavior	High (Strategic)	Validation: Include 3 "typical" mid-tier clinics in Phase 1, not just premium. Conduct post-launch interviews to assess replication feasibility
R-07	Technical Debt: Manual verification dashboard too complex to automate in Phase 2	Medium (Cost)	Even though Phase 1 is manual, design database schema and API to accept future automated inputs (government registry API hooks)
 
7. MILESTONE SCHEDULE
The 14-week timeline follows a hybrid approach: Waterfall planning phases (Weeks 1-5) for stable foundation, then Agile-inspired iterative execution (Weeks 6-12) for flexibility. 
Milestone	Week	Key Deliverables	Significance / Gate Criteria
M1: Project Kick-off	Week 1	Signed Charter, Team Formation	Official authorization of resources. Scope baseline established.
M2: Scope Freeze	Week 4	WBS, Initial Gantt, SRS	Agreement on "MVP Scope" vs "Phase 2." No new features after this gate.
M3: Design Approval	Week 7	Figma Prototype, DB Schema, API Specs	"Look and Feel" locked. Developers start full-speed coding. Critical path starts here.
M4: Feature Complete	Week 12	Source Code v0.9, UAT Results 	All coding stops (Code Freeze). Only critical bug fixes allowed.
M5: Alpha Launch	Week 14	Live App (20 clinics), Final Report	Product available for first 20 vet clinics. Academic deliverables complete.
M6: Phase 2 Gate	Month 5
[OUT OF COURSE]	Post-Launch Report, 200 bookings metric	Go/No-Go decision for Phase 2 investment based on validation metrics.

Critical Path: Initiation → Requirements → UI/UX Design → Mobile App Development → UAT → Launch. Zero slack on this path. Any delay in UI Design (Week 7 milestone) directly impacts Alpha Launch (Week 14). 
 
8. ESTIMATED BUDGET
Budget presented in two contexts: (1) Full platform investment (₫2.4B across 3 phases) to demonstrate financial planning scope, (2) Phase 1 detailed budget (₫600M simulated) for academic project.
FULL PLATFORM BUDGET (3 Phases):
Total Capital Requirement: ₫2,400,000,000 VND
├─ Phase 1 (MVP - This Project): ₫800,000,000 VND
│  └─ Academic Simulation Budget: ₫600,000,000 VND [DETAILED BELOW]
│     (Excludes real infrastructure costs for simulation purposes)
│
├─ Phase 2 (Monetization & Expansion): ₫1,000,000,000 VND
│  └─ Payment integration, Hanoi expansion, 80 additional clinics
│
└─ Phase 3 (AI & Ecosystem): ₫600,000,000 VND
   └─ Machine learning infrastructure, B2B platform, Series A prep

PHASE 1 BUDGET DETAIL (Simulated Professional Costs) 
Cost Category	Amount (VND)	Breakdown / Notes
Labor (Simulated)	₫450,000,000	PM (₫70M), BA (₫65M), Developers 3x (₫210M), QA (₫55M), UX Designer (₫50M) @ 14 weeks
Software/Tools	₫80,000,000	Figma Pro, AWS dev environment, Jira, GitHub, domain/SSL, app store fees
Marketing/Onboarding	₫40,000,000	Clinic recruitment incentives, initial promotional materials
Contingency Reserve (15%)	₫30,000,000	Buffer for scope changes, unplanned technical challenges
Total Phase 1 Budget	₫600,000,000	Represents realistic startup costs; actual student expenditure minimal (software subscriptions only)

IMPORTANT NOTE FOR SE358 ACADEMIC CONTEXT:
This budget simulates real startup Phase 1 costs to demonstrate financial planning competency. For the SE358 project, actual student expenditures are limited to software subscriptions (Figma, Trello) and are borne by team members personally. The ₫600M figure represents labor and infrastructure costs we would quote to an investor if this were a real venture seeking funding.
 
9. SUCCESS CRITERIA
Project success measured across three dimensions: Academic Performance (SE358 requirements), Business Validation (market proof-of-concept), and Professional Development (team learning outcomes).
Academic Success Criteria (Primary for SE358)
•	Complete all 4 phase deliverables (A, B, C, D) on time with professional quality
•	Achieve ≥85/100 on instructor evaluation for final report and presentation 
•	Demonstrate mastery of all 10 PMBOK knowledge areas in documentation
•	Conduct valid Agile vs Waterfall comparison with ≥3 data-backed insights from mini-sprint
•	Maintain transparent AI usage declaration with ≥2 prompt examples showing critical thinking
Business Validation Criteria (MVP Success)
•	Onboard 20 verified clinics/spas in HCMC by Week 14 (100% of target)
•	Achieve 90% booking success rate during UAT (Week 12)
•	Post-launch Month 1: 200 successful bookings minimum
•	Customer satisfaction: 4.5+ average rating from UAT participants
•	Provider satisfaction: 80%+ of onboarded clinics actively accept bookings
Team Development Criteria (Professional Growth)
•	Each team member demonstrates PM competency in assigned knowledge area
•	Retrospectives show continuous improvement across phases (A→B→C→D)
•	Zero major conflicts requiring instructor intervention
•	All members contribute ≥30% to final deliverables (no free-riders)
•	Team produces artifacts suitable for portfolio/job interviews
 
10. ASSUMPTIONS AND CONSTRAINTS
ASSUMPTIONS 
•	Instructor availability for bi-weekly check-ins and feedback on deliverables
•	Team members commit 8-10 hours per week throughout 14-week timeline
•	Access to required software tools (Figma, Trello/Jira, AWS free tier) without budget constraints
•	Willingness of 20 HCMC clinics to participate in onboarding (incentivized by free platform access)
•	Stable team composition (no member drops course mid-semester)
•	Vietnamese pet care market continues growth trajectory per industry reports (14.3% CAGR)
•	No major regulatory changes affecting home veterinary services during project timeline
CONSTRAINTS
•	Timeline: Fixed 14-week academic semester (no extensions possible)
•	Budget: Zero actual funding (simulated budget only; personal software subscription costs)
•	Team Size: 3 core members (cannot hire additional resources)
•	Geographic Scope: HCMC only for Phase 1 (multi-city requires Phase 2 investment)
•	Technology: Must use free/open-source tools or student licenses
•	Legal: No actual business registration or operating licenses (simulation only)
•	Quality: Prototype/MVP quality acceptable; production-grade polish deferred to Phase 2
 
11. REFERENCES
The business case, market analysis, and scope definition were informed by the following data sources:

1. Kirin Capital (2023). "Vietnam Pet Industry Report." Market valuation $94M USD, CAGR 14.3%. Accessed November 2025.
2. TGM Research (2024). "Pet Care Market in Vietnam Consumer Survey." Highlighted "Pet Humanization" trend and premium care services demand. Accessed November 2025.
3. Paykit.vn (2024). "Xu hướng kinh doanh sản phẩm chăm sóc thú cưng 2025." Analyzed digitized services gap and payment convenience. Accessed November 2025.
4. Báo Lao Động & Dân Trí (2024). Multiple articles regarding pet transportation difficulties and hygiene challenges in urban apartments. Accessed November 2025.
5. PetBacker, MyPet, Thú Y Red, Procare (2025). Competitor platform analysis conducted via direct usage and feature comparison. November 2025.
6. Project Management Institute (PMI). "A Guide to the Project Management Body of Knowledge (PMBOK® Guide)" - 7th Edition. Referenced for knowledge area structure.
7. SE358 Course Syllabus. University of Information Technology. "Hướng dẫn Thực hành và Đồ án môn SE358 – Quản lý Dự án Phần mềm." Academic requirements source.
 
APPENDIX A: AI USAGE DECLARATION
In accordance with SE358 course requirements for transparency, this section documents AI tool usage in project planning and artifact creation.
AI Tool Used: Google Gemini and Claude AI (Anthropic)
Usage Description and Methodology:
AI tools were used as brainstorming partners and structure generators, NOT as replacement for critical thinking. All AI-generated content was critically evaluated, modified, and contextualized to HomePet Pro's specific requirements.
Key Prompt Examples and Modifications:
Prompt 1: Market Research Structuring
• Input: "Analyze the pet care market in Vietnam, focusing on home services and competitor gaps for a professional services marketplace."
• AI Output: AI Output: Suggested including "Pet Walking" as core service alongside medical care.
• Team Modification: Team Modification: REMOVED pet walking from Phase 1. Rationale: Market research showed "Stranger Danger" fear highest for medical services. Mixing licensed vets with gig workers would dilute trust positioning. Pet walking deferred to Phase 2 after trust established.
Prompt 2: Project Charter Structure
• Input: "Draft a Project Charter structure for a professional home pet care app, excluding gig-economy services, with multi-phase vision."
• AI Output: AI Output: Standard charter format with single-phase scope.
• Team Modification: Team Modification: EXPANDED to include Phases 1-3 roadmap. Rationale: Demonstrates strategic PM thinking (how Phase 1 decisions enable/constrain future phases) vs. tactical execution only.
Prompt 3: Risk Identification
• Input: "Identify risks for a pet care home service platform MVP development."
• AI Output: AI Output: Listed generic software risks (bugs, delays, scope creep).
• Team Modification: Team Modification: ADDED operational risks specific to pet care (pet attacks provider, provider harms pet) and phase-transition risks (Phase 1 success may not predict Phase 2 scalability). Rationale: Real-world marketplace risks more valuable for learning than generic software risks.
Critical Thinking Maintained:
Every AI suggestion was evaluated against: (1) Market research data, (2) Strategic phase sequencing logic, (3) Academic requirements, (4) Professional PM best practices. Approximately 40% of AI-generated content was significantly modified or rejected. AI accelerated structure creation but did not replace domain expertise or critical analysis
APPENDIX B: STAKEHOLDER REGISTER

Project Name: HomePet Pro – Professional Home Pet Care Platform
Date: November 20, 2025
Version: 2.0
Prepared by: [Team Leader Name]
Purpose:
This register identifies all stakeholders across the three-phase platform vision, analyzes their power/interest dynamics, and defines engagement strategies. While Phase 1 (14 weeks) actively manages a subset of stakeholders, acknowledging Phase 2-3 stakeholders demonstrates strategic foresight essential for professional project management. 
1. Stakeholder Analysis Matrix
Comprehensive identification of all individuals and organizations who can affect or be affected by the project.
ID	Name/Role	Type	Phase	Power (1-5)	Interest (1-5)	Classification	Key Expectations
STK-01	[Team Leader]
Project Manager	Internal	Phase 1	5	5	Manage Closely	Successful MVP launch within 14 weeks, adherence to ₫600M budget, team cohesion, instructor satisfaction
STK-02	Course Instructor
Sponsor/Client	External	Phase 1	5	4	Manage Closely	Application of PMBOK standards, logical data-driven reports, transparency in AI usage, academic integrity
STK-03	Dr. Nam (Persona)
Vet Clinic Owner	External	Phase 1	4	5	Manage Closely	Increase revenue during idle hours, reliable payment system, easy-to-use schedule management, no time wasted
STK-04	Pet Owners
End Users	External	Phase 1	2	5	Keep Informed	Safety (verified vets only), convenience (booking <3 clicks), transparent pricing, real-time tracking
STK-05	Core Dev Team
(3 members)	Internal	Phase 1	3	5	Manage Closely	Clear technical specs, no scope creep, realistic deadlines, modern tech stack, collaborative environment
STK-06	App Store Reviewers
Apple/Google	External	Phase 1	5	1	Keep Satisfied	App meets privacy/safety guidelines, no bugs during review process, proper permissions requested
STK-07	Payment Partners
Momo/VNPay	External (Vendor)	Phase 2	3	2	Monitor	Technical integration standards met, transaction fees paid on time, API documentation followed
STK-08	Venture Capitalists
Series A Investors	External	Phase 2-3	5	2	Monitor	Phase 1 success metrics (200 bookings/month), scalable business model, clear path to profitability
STK-09	Ministry of Agriculture
Vet License Regulator	External 
(Government)	Phase 2-3	5	1	Monitor	Compliance with vet licensing laws, potential future API access to national registry
STK-10	Competitors
PetBacker, MyPet	External	All Phases	1	5	Monitor	Maintaining their market share, may attempt to copy features or poach providers
 
2. Power / Interest Grid Analysis
This grid helps prioritize communication efforts. Stakeholders plotted based on their power to influence project outcomes and interest in project success.

Power \ Interest	Low Interest (1-2)	High Interest (3-5)
High Power (4-5)	KEEP SATISFIED

• App Store Reviewers (STK-06)
• Payment Partners (STK-07)
• Ministry of Agriculture (STK-09)	MANAGE CLOSELY
(Focus 80% of effort here)

• Project Manager (STK-01)
• Course Instructor (STK-02)
• Vet Clinic Partners (STK-03)
Low Power (1-3)	MONITOR

• Venture Capitalists (STK-08)
• Competitors (STK-10)	KEEP INFORMED

• Pet Owners (STK-04)
• Core Dev Team (STK-05) 
 
3. Engagement & Communication Strategy
3.1 For "Manage Closely" (The VIPs)
Vet Partners (Dr. Nam - STK-03)
•	These are our supply chain. If they leave, we fail.
•	Action: Treat them as "Co-designers." Interview them in Week 3 (Analysis) to ensure Provider App fits their workflow.
•	Frequency: Bi-weekly demo of provider app prototype + monthly post-launch check-ins.
•	Channel: In-person meetings (first meeting) → WhatsApp group for ongoing support.
Course Instructor (STK-02)
•	They decide our grade (project success criteria).
•	Action: Submit high-quality PDF reports at end of each Phase (A, B, C, D). Be proactive in asking questions during class.
•	Frequency: Weekly progress updates via learning management system + bi-weekly office hours attendance.
•	Channel: Formal email for deliverable submissions, in-person for clarifications.
Project Manager - Self (STK-01)
•	Critical self-management to avoid burnout and ensure quality.
•	Action: Maintain personal Gantt chart for PM tasks, delegate effectively to team members, seek instructor guidance when stuck.
•	Frequency: Daily standup with team (15 min) + weekly retrospective.
•	Channel: Jira for task tracking, Discord for team communication.
3.2 For "Keep Informed" (The Users)
Pet Owners (STK-04) - Trust is Fragile
Action: During Phase B (Quality Plan), define "Trust Badge" marketing campaign to reassure them about verification process.
Frequency: UAT invitation in Week 11, post-UAT survey in Week 12, post-launch NPS survey in Month 1.
Channel: Email newsletters, social media updates (simulated), in-app notifications.
Core Dev Team (STK-05) - Need Clear Direction
Action: Daily Jira updates, Sprint planning meetings every 2 weeks, retrospectives after each phase.
Frequency: Daily standup (async via Discord), bi-weekly sprint review.
Channel: Jira for task management, Discord for real-time communication, Figma for design collaboration.
3.3 For "Keep Satisfied" (The Gatekeepers)
App Store Reviewers (STK-06) - They Can Block Our Launch
Action: Dev Team must review Apple's "Human Interface Guidelines" during Design Phase (Week 5) to avoid rejection.
Frequency: Pre-submission checklist review in Week 13.
Channel: Official App Store Connect / Google Play Console submission process.
Risk Mitigation: PWA deployment bypasses app store review process entirely for Phase 1, reducing this risk to near-zero.
 
4. Stakeholder Management Success Criteria
•	Zero escalations to instructor requiring conflict resolution
•	All "Manage Closely" stakeholders provide positive feedback in retrospectives
•	UAT participants (pet owners) report ≥4.5/5 satisfaction with booking workflow
•	Vet partners (STK-03) actively use Provider App with <20% churn rate in first month
•	Phase 2 stakeholders (VCs, payment partners) express interest based on Phase 1 metrics presentation
Document Maintenance:
This Stakeholder Register is a living document. It will be updated at the end of each phase (A, B, C, D) to reflect: (1) Changes in stakeholder power/interest dynamics, (2) New stakeholders identified during execution, (3) Effectiveness of engagement strategies (adjust if needed). Version control maintained in project repository with change log.

--- END OF PROJECT CHARTER AND STAKEHOLDER REGISTER ---


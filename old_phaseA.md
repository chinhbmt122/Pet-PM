VIETNAM NATIONAL UNIVERSITY HO CHI MINH CITY
UNIVERSITY OF INFORMATION TECHNOLOGY
FACULTY OF SOFTWARE ENGINEERING

PHASE A REPORT

PET CARE SERVICE SEARCH AND BOOKING APPLICATION

Đặng Ngọc Trường Giang – 23520406
Lê Hùng Chính – 23520187
Nguyễn Quốc Hải – 23520419

Ho Chi Minh City – October 2025


I. TABLE OF CONTENTS

II. PROJECT INITIATION

PROJECT CHARTER

Project Name: Pet Care Service Search and Booking Application – PetCareNow
Project Sponsor: Dr. Lê Văn Tuấn – Lead Academic Supervisor
Project Manager: Đặng Ngọc Trường Giang
Date Created: October 4, 2025

Project Objectives (SMART)

Criteria	Objective
Specific	Develop a mobile application to help pet owners find, book, and review at-home pet care services.
Measurable	Complete ≥95% of features, achieve ≥1,000 downloads and ≥500 active users in the first month.
Achievable	Team of 5 members (PM, 2 Developers, 1 UI/UX Designer, 1 Tester) completes within 4 months.
Relevant	Addresses real needs, aligns with community service application development direction.
Time-bound	Complete and launch first version in March 2026.

Preliminary Scope

Product Scope:
●	Android/iOS mobile application including: registration/login, caregiver search, booking, online payment, reviews.
●	Admin website: user management, services, feedback, statistics.

Work Scope:
●	Requirements analysis, design, development, testing, deployment, marketing.

Out of Scope:
●	Does not include specialized veterinary services or international expansion.

Key Milestones

Milestone	Content	Timeline
1	Project Initiation – Build plan, assign personnel	10/2025
2	Interface Design – Complete UI/UX and functional requirements	11/2025
3	Programming & Testing – Complete application, internal testing	02/2026
4	Product Launch – Release on Google Play & App Store	03/2026

Estimated Budget

Category	Cost (VND)
Development Personnel	70,000,000
Design & Testing	20,000,000
Marketing & Deployment	30,000,000
Total	120,000,000

Preliminary Risks

●	Insufficient programming staff → Reserve freelancer support.
●	Payment security risks → Use secure payment gateways (MoMo, ZaloPay).
●	Difficult caregiver verification → Apply profile authentication & user reviews.

Approval Signatures

Role	Name	Signature Date
Project Sponsor	Dr. Lê Văn Tuấn	04/10/2025
Project Manager	Đặng Ngọc Trường Giang	04/10/2025


STAKEHOLDER REGISTER

Name/Role	Role Description	Influence Level	Interest Level	Communication Strategy
Dr. Lê Văn Tuấn	Lead academic supervisor, approves plans & results	Very High	High	Bi-weekly progress reports, direct result presentations
Đặng Ngọc Trường Giang	Project manager, team coordinator, schedule controller	High	High	Weekly team meetings, sponsor progress updates
Development Team	Performs technical work, design, testing	Medium	High	Stand-up meetings twice weekly, tracked via Trello/Jira
Pet Caregivers	Provide services through application	Low	High	Notifications, guidance and feedback via app
Pet Owners	End users of application	Low	Very High	In-app notifications, post-use satisfaction surveys
Marketing Team	Promotes and attracts users	Medium	Medium	Pre-launch meetings, feature documentation sharing
PetConnect Technical Department	Supports operations & system security	Medium	Medium	Communicate via Slack/email, immediate error reporting


III. SCOPE AND SCHEDULE

WORK BREAKDOWN STRUCTURE (WBS)

The 3-level WBS structure is built based on 7 main phases (Level 1), including 6 defined work areas and the mandatory Project Initiation/Closure phase, ensuring scope coverage.

1. Detailed WBS Structure Table

The Work Breakdown Structure (WBS) below demonstrates a systematic breakdown from phase level (Level 1) to work packages that can be estimated and assigned (Level 3).

2. Importance of Level 2 Parallel Deliverables

The PetCareNow project requires two complex and distinct deliverables: a Mobile Application for end users and an Admin Website for internal operations. To meet the 4-month timeline, Level 2 deliverables (4.1 Build Mobile Application and 4.3 Develop Admin Website) must be conducted in parallel.

This division allows two programmers to work independently on two different product components, maximizing resource utilization efficiency during the Development phase (4.0). Detailed decomposition into Level 3 work packages such as Secure Payment Integration (WP 4.1.3) and Report Function Development (WP 4.3) is necessary for the Project Manager to accurately identify cross-dependencies. For example, Report module development (4.3) depends on the transaction processing API (4.2), while this API is an input for the payment module on the application (4.1.3). By clearly decomposing Work Packages, the project can effectively manage these critical paths, avoiding overall delays.

DETAILED WORK PACKAGE DESCRIPTION (WORK PACKAGE DICTIONARY)

1. Role of WBS Dictionary

The WBS Dictionary provides detailed technical descriptions for each Level 3 Work Package, including work scope, input conditions (Input), acceptance criteria (Acceptance Criteria), and responsible person (Owner). This clarity helps prevent the risk of misunderstanding requirements (SR-03) and ensures that the product developed meets sponsor expectations correctly.

2. Work Package Example Illustration

Attribute	WP 4.1.2: Search & Booking Module (Mobile App)	WP 4.3: Reporting & Statistics (Admin Website)
WBS Code	4.1.2	4.3
Description	Program user interface (UI) and navigation logic for caregiver search function (by location, service type, rating) and detailed booking interface, including booking confirmation.	Program backend and frontend to display core reports and statistics (number of users, bookings, revenue, service frequency) as required by Admin Website.
Owner	Mobile Developer (Dev 1)	Backend Developer (Dev 2)
Input	UI/UX Design Document (3.2), Core API Design (4.2), Database Design (3.3)	Statistical function requirements (2.1), Transaction processing API (4.2)
Acceptance Criteria	Search, filter and booking functions must work stably on both Android/iOS; Search response time must be <2 seconds; Successful booking must create a record in the database.	All reports displayed accurately based on transaction data; Filter and export report functions (e.g., Excel format) work efficiently.
Preliminary Time Estimate	80 man-hours (10 working days)	64 man-hours (8 working days)


SCOPE RISK ANALYSIS AND REGISTER

Scope risk is one of the biggest threats to software project schedule and cost. Identifying risks directly related to scope, especially Scope Creep, is necessary to establish control measures.

1. Assessment of Scope Risk Management Importance

In a 4-month project environment, failure to control scope, even with a small change, can lead to significant delays in achieving Milestone 3 (Programming & Testing) and Milestone 4 (Product Launch). Therefore, WBS is used not only to break down work but also as a tool to measure and evaluate change proposals against the initial plan.

2. Scope Risk Register Table

Risk ID	Scope Risk	Root Cause	Project Impact	Response/Mitigation Strategy
SR-01	Scope Creep	Unnecessary feature requests from Stakeholders (e.g., End users, Caregivers) or internal team (Internal Scope Creep), especially requests related to specialized veterinary services already excluded.	Sudden increase in Level 3 workload, exceeding 5-person team capacity; Consumes costs and delays Launch Milestone 03/2026.	Apply formal Change Control Process; All WBS Level 2/3 adjustment requests must be approved by Project Sponsor (Dr. Lê Văn Tuấn).
SR-02	Requirements Change	Changes in Sponsor business strategy or external technical regulation changes (e.g., payment gateway, Store security policies).	Work already completed in Development phase (4.0) must be redone, wasting invested resources and costs.	Ensure Core Sign-off on SRS Document (2.1) and Technical Design (3.3) from Sponsors before starting Programming work (4.0).
SR-03	Requirements Misunderstanding	Lack of clarity or inconsistent understanding of complex functions (e.g., pricing logic, caregiver verification process) between project management and development team.	Level 3 Deliverables do not meet Acceptance Criteria, leading to costly retesting and bug fixing (5.0).	Enhance use of Prototype/Mockup (3.1) and regular Review meetings with Stakeholders to confirm common understanding of important Work Packages.
SR-04	Lack of Programming Manpower	Insufficient personnel in software development team, causing schedule delays and inability to meet work demands.	Ability to complete Work Packages within estimated time is affected, potentially causing delays in important milestones.	Plan to hire freelancers for supplementary personnel, ensure reasonable work assignments and maintain project schedule.
SR-05	Payment Security Risk	Security issues related to online payment processing.	User data and transactions may be exposed, causing loss of trust and financial damage.	Use secure payment gateways like MoMo, ZaloPay to ensure data safety and payment information security.
SR-06	Difficult Caregiver Verification	Caregiver verification procedures are unclear and can be abused.	Causes difficulty in verifying caregivers, affects service quality.	Apply caregiver profile authentication and user review system to ensure transparency and trustworthiness.

3. Relationship Between Scope and Initial Risks

A preliminary risk identified is 'Difficult caregiver verification'. This risk relates to service operations and management, but it can transform into a scope risk if the project team arbitrarily expands technical features to solve it.

Specifically, if the development team proposes adding complex verification features (e.g., facial recognition integration, third-party profile checking) that are not in the initial SRS Document, this constitutes Internal Scope Creep. To prevent this, Work Packages related to Authentication (e.g., WP 4.2 – Authentication API development) need to have clear scope boundaries in the WBS Dictionary. It should only include profile verification steps and user reviews as committed, avoiding getting bogged down in complex technical solutions that exceed the 4-month budget and timeline.


SCOPE CONTROL STRATEGY AND IN-DEPTH RECOMMENDATIONS

The 3-level WBS structure is not just a plan but also an active scope control tool. Integrating WBS into project management processes is a key strategy to ensure the PetCareNow project completes on target and on time.

1. Establish Change Control Process

Due to the real risk of Scope Creep (SR-01), a formal change control process is mandatory. Any change proposal requiring adjustment to WBS Level 2 (Major Deliverable) or Level 3 (Work Package) must be documented and assessed for impact on three core factors: schedule, cost, and quality.

With the Project Sponsor having very high influence and interest levels, all major scope change proposals (Scope Change Requests) must be presented in detail about impacts and require formal approval from them. This aligns with the defined communication strategy of reporting progress and results directly to the Sponsor.

2. Integrate WBS into Schedule Management

WBS must be deeply integrated into the development team's daily workflow. It is recommended to use WBS Codes (e.g., 4.1.2 or 7.2) as prefixes for Tasks in project management tools (Jira/Trello).

Attaching WBS Codes ensures that all activities performed by the team directly contribute to an approved Deliverable. This allows the Project Manager (Đặng Ngọc Trường Giang) to easily monitor progress in stand-up meetings and report progress in hierarchical structure to the Sponsor. WBS Level 3 becomes Control Accounts allowing precise measurement of scope completion progress and budget usage tracking.

3. In-Depth Recommendations for Marketing Phase (7.0)

The objectives of ≥1,000 downloads and ≥500 active users in the first month are vital SMART business criteria for the project. Although Marketing is often considered the final work, Work Packages under WBS 7.0 (e.g., 7.1 Build promotional content) need to start in parallel with the Testing phase (5.0).

The Project Manager needs to ensure that the Marketing and Deployment budget is clearly allocated and effectively used for Work Packages 7.1 and 7.2. Treating the Marketing Phase (7.0) as a Major Deliverable on par with Development (4.0) is necessary to ensure the project not only completes technically but also achieves committed commercial objectives.


TIME ESTIMATION FOR EACH PROJECT PHASE

1. Initiation & Project Management (Phase 1)
Estimated Time: 10 days
Work includes: confirming initiation documents, planning, setting up work environment, configuring project management tools. These tasks require participation of project manager and key members to complete initial documents and setup.

2. Requirements Analysis (Phase 2)
Estimated Time: 30 days
Includes work packages such as functional requirements analysis, non-functional requirements, and market analysis. Detailed analysis of each requirement requires meetings with stakeholders, user surveys, and analysis of external factors.
Main work packages include:
●	Functional requirements analysis: 15 days
●	Non-functional requirements analysis: 10 days
●	Market analysis: 5 days

3. System Design (Phase 3)
Estimated Time: 40 days
Includes user experience (UX) design, user interface (UI), and database. UI/UX design may face some challenges and requires continuous interaction with stakeholders to ensure feasibility.
Main work packages include:
●	User experience design: 15 days
●	User interface design: 15 days
●	Database design: 10 days

4. Development & Programming (Phase 4)
Estimated Time: 60 days
Includes mobile application development, backend and API, and admin website. These work packages require at minimum two programmers (Frontend and Backend) working in parallel on different product components.
Main work packages include:
●	Mobile application development (Frontend): 25 days
●	Backend and API development: 20 days
●	Admin website development: 15 days

5. Testing & Quality Assurance (Phase 5)
Estimated Time: 30 days
Includes internal testing (Alpha Testing), system testing (System Testing), and user acceptance testing (UAT). This work will include verifying all features and ensuring the application works stably on all platforms.
Main work packages include:
●	Internal testing: 10 days
●	System testing: 10 days
●	User acceptance testing: 10 days

6. Deployment & Operations (Phase 6)
Estimated Time: 15 days
Includes preparing deployment environment, deploying product to app stores, and training operations team. This time will mainly be spent on environment setup and final testing before product launch.
Main work packages include:
●	Prepare deployment environment: 5 days
●	Deploy product: 5 days
●	Training and handover: 5 days

7. Marketing & Project Closure (Phase 7)
Estimated Time: 20 days
Includes user acquisition strategy, executing PR and advertising campaigns, and project results reporting. This work involves promoting the product and monitoring campaign results.
Main work packages include:
●	User acquisition strategy: 10 days
●	Marketing & Launch activities: 5 days
●	Evaluation & Project closure: 5 days


KEY DEPENDENCY MILESTONES

1. Initiation & Project Management (Phase 1)
Milestone: Confirm Project Charter and WBS, detailed planning.
Dependencies: None, this is the project's starting milestone.

2. Requirements Analysis (Phase 2)
Milestone: Complete requirements documentation (Functional Requirements, Non-Functional Requirements).
Dependencies: Depends on completion of Initiation and Project Management phase (Phase 1) to ensure clear plan before starting detailed requirements analysis.

3. System Design (Phase 3)
Milestone: Complete UI/UX and database design.
Dependencies: 
●	Must complete requirements analysis (Phase 2) first to accurately design interface and database system.
●	Depends on completion of SRS document (Functional/Non-Functional Requirements).

4. Development & Programming (Phase 4)
Milestone: Complete mobile application and admin website development.
Dependencies: 
●	Must complete system design (UI/UX and database) before starting application development.
●	Mobile application and admin website modules must depend on API (Backend) and database development.

5. Testing & Quality Assurance (Phase 5)
Milestone: Complete internal, system and user testing.
Dependencies: 
●	Must complete development and programming (Phase 4) before starting testing.
●	System Testing depends on completion of module integration in both mobile application and admin website.

6. Deployment & Operations (Phase 6)
Milestone: Deploy product to app stores and prepare infrastructure.
Dependencies: 
●	Must complete system testing and user acceptance testing (Phase 5) to ensure product is ready for deployment.
●	Infrastructure (server, environment) must be ready before product deployment.

7. Marketing & Project Closure (Phase 7)
Milestone: Evaluate marketing campaign and close project.
Dependencies: 
●	Must complete product deployment (Phase 6) before starting marketing campaign and product promotion.
●	Evaluation and project closure must be based on achieved results compared to SMART objectives (≥1,000 downloads, ≥500 active users).


GANTT CHART
[Gantt Chart would be inserted here]


IV. INDIVIDUAL REPORTS

Đặng Ngọc Trường Giang

1. Project Introduction
PetCareNow is a simulation project for an application connecting pet owners and at-home care service providers, helping users easily book bathing, training, pet-sitting, or basic health checkups for pets.

As Project Manager and Risk Owner, I am responsible for team coordination, schedule-risk management, ensuring output quality and compiling reports. The project is implemented using the Waterfall model, simulating PMI's 5 processes: Initiation – Planning – Execution – Monitoring – Closure.

2. Detailed Analysis

Scope:
The team identified three main modules: (1) Search & view caregiver profiles, (2) Book & track services, (3) Account management & reviews. When a requirement emerged for 'verify caregiver identity via ID card', I organized a meeting and agreed to move it to extended scope to avoid schedule delays.
→ Lesson learned: early scope control helps prevent 'scope creep' and ensures focus on main objectives.

Schedule:
The plan was divided into 4 weeks: Week 1 – Charter & Stakeholder Register; Week 2 – WBS & Risk List; Week 3 – Gantt Chart & Review; Week 4 – Retrospective & Report. Some tasks were delayed by 2 days, so I learned to add 'internal milestones' 2-3 days before deadlines to check progress timely.

Cost & Resources:
The project had no actual costs, but I simulated labor budget (3 people × 10h/week × 4 weeks × 50,000đ/h ≈ 6,000,000đ, plus 10% contingency). Resource allocation was based on strengths: Giang: scope, schedule, risk management, document compilation; Lê Hùng Chính: Stakeholder & Quality; Nguyễn Quốc Hải: WBS, schedule & cost. I used Trello for RACI-style responsibility management, helping transparency in accountability and progress for each task.

Quality:
Together with Chính, we built consistent presentation and content criteria (font, line spacing, PMI format). Initially, merging Word files caused formatting errors, so I switched to Google Docs for direct team editing, ensuring consistency and saving editorial time.

Risks:
Main risks included deadline delays, formatting errors and requirement changes. I created a Risk Register table with Probability – Impact – Response, updated weekly. When the team was 2 days late, we applied a contingency plan: prioritize main content and make up hours, so we still completed on time.

3. Lessons Learned & Improvements
I realized the Project Manager role is not just task distribution but also maintaining team rhythm and spirit. Plans are only effective when regularly monitored. Tools like Google Docs, Trello and Notion help increase transparency and reduce coordination errors.

In the next phase, I will:
●	Establish short 'daily check-ins' for progress updates.
●	Use Notion Timeline to visualize tasks and risks.
●	Standardize document templates to shorten editorial time.

4. Conclusion
Phase A helped me understand more deeply the Project Manager role – the person who maintains rhythm and ensures cohesion between scope, schedule and quality. I developed skills in planning, risk management, teamwork and presenting consistent documentation.

AI Evidence: I used ChatGPT to reference framework structure according to 6 PMI factors, Risk Register template and quality checklist; content was compiled and adjusted by the team according to PetCareNow context.


Lê Hùng Chính (Stakeholder & Quality Manager)

1. Project Introduction
PetCareNow is a simulation project for a platform connecting pet owners and at-home care service providers, helping users easily book bathing, grooming, pet-sitting or health checkups.

As Stakeholder & Quality Manager, I am responsible for identifying stakeholders, designing the Stakeholder Register table and monitoring team documentation quality. The goal is to ensure outputs both meet instructor requirements and maintain consistency and professionalism throughout the report.

2. Detailed Analysis

Scope:
Based on the overall scope defined by Giang, I focused on two main stakeholder groups: Customers (pet owners) – people who book and use services; Service providers – people who perform at-home services. Additionally, there are development team, instructor (Project Sponsor) and service reviewers. Initially I missed 'service reviewers', after receiving feedback, I added and classified by influence level (High – Medium – Low).
→ Lesson learned: need to consider stakeholders from multiple perspectives, not just direct system users.

Schedule:
I completed the Stakeholder Register on time in week 2, while reviewing content when the team added 'service review' feature. However, the team editing separate files led to discrepancies between versions. Afterward, I proposed switching to Google Docs to avoid version errors and ensure synchronous updates.

Cost & Resources:
My work incurred no actual costs, but took about 6 hours for surveys and internal exchanges. Close coordination with Giang (PM) and Quốc Hải helped me better understand the relationship between scope, schedule and stakeholders. I realized that standardizing formats and tracking documents is also an important part of 'quality resources'.

Quality:
I built a general quality checklist for the team, including: Correct PMI standard structure (Charter – Stakeholder – WBS – Gantt – Risk – Retrospective); Consistent formatting (font, line spacing, headings, header/footer); Each document has clear, concise, easy-to-read objectives. When editing, I corrected small formatting errors, created automatic table of contents and reformatted headings. This checking helped our team's report receive high marks from instructors for professionalism and clarity.

Risks:
Main risks in my work were missing stakeholders, inconsistent documentation or inconsistent formatting. I overcame this by cross-checking with PM, organizing 15-minute 'mini meetings' to review stakeholder list and update when changes occurred. Then I combined stakeholders with Communication Strategy for easy transition to next phase.

3. Lessons Learned & Improvements
I realized that managing stakeholders is not just listing, but understanding each party's needs and influence to adjust communication plans appropriately. Ensuring document quality is an important part of project success — because even correct content can be rated low if poorly presented.

In the next phase, I plan to:
●	Develop Communication Matrix linked to each stakeholder.
●	Maintain standard format checklist for all members.
●	Propose cross-checking mechanism before submitting each document.

4. Conclusion
Phase A helped me clearly understand the role of stakeholder and quality manager in projects: ensuring content meets scope requirements while maintaining consistent presentation. I learned how to coordinate effectively with Project Manager and Planner, as well as how to build a quality checking system that saves editorial time.

AI Evidence: I used ChatGPT to reference PMI-standard Stakeholder Register template and report presentation checklist. Content and examples were adjusted by the team to fit PetCareNow project context.


Nguyễn Quốc Hải (Planner & Resource Manager)

1. Project Introduction
PetCareNow is a simulation project for a platform helping connect pet owners and at-home care service providers. The application allows users to easily book bathing, pet-sitting, training, or basic health checkups for pets.

As Planner & Resource Manager, I am responsible for detailed work planning, building WBS, creating Gantt Chart, time estimation and resource allocation for the team. The goal is to help the team manage schedule effectively and ensure balance between workload, time and output quality.

2. Detailed Analysis

Scope:
Based on the overall direction given by Project Manager, I broke down the project into 3 main levels in WBS: Initiation – Project Charter, Stakeholder Register; Planning – WBS, Gantt Chart, Risk Register; Execution and summary – Reports and Retrospective. Initially I mistakenly placed 'stakeholder analysis' in execution phase instead of planning. After receiving feedback, I adjusted the structure to correct PMI process logic. The lesson learned is to clearly understand the relationship between processes and outputs before creating WBS.

Schedule:
I made plans in Excel and estimated time by effort-hour (e.g., 4 hours for WBS, 6 hours for Gantt Chart, 3 hours for Risk Review). This way, the team could clearly visualize each task's duration. However, when a member was late in delivery, I realized just one delayed task can pull the entire schedule chain. To remedy this, I added a 'critical path' column in the Gantt Chart and divided internal checkpoints every 2 days to monitor progress more closely.

Cost & Resources:
I coordinated with Project Manager to simulate project labor costs based on working time: 3 members × 10 hours/week × 4 weeks × 50,000đ/h ≈ 6,000,000đ, plus 10% contingency. Although no real costs, estimation helped me understand how to convert effort into budget. Additionally, I built a Resource Allocation Matrix to balance workload among members. This helped the team avoid 'one person overloaded, another idle' situations.

Quality:
I coordinated with Chính to recheck schedule logic, Gantt Chart format and ensure work milestones correctly linked to WBS. Initially, the Gantt Chart had formula errors due to independent data entry; I fixed this by saving the master file on Google Drive, allowing only one person to edit to avoid version errors.

Risks:
The main risk in my part was inaccurate time estimation, leading to deadline delays or insufficient review time. I added a 'Risk Level' column to the Gantt Chart to mark important tasks. When a 2-day delay occurred in week 3, I proposed a recovery plan by reducing supplementary parts and concentrating effort on core tasks.

3. Lessons Learned & Improvements
Through the project, I realized that a clear WBS is the foundation of all plans. If decomposition is wrong or lacks detail, both schedule and cost will be inaccurate. Skills in estimating effort and managing work dependencies are important factors helping projects maintain stability.

In the next phase, I plan to:
●	Link WBS with Risk Register to identify risks from the planning stage.
●	Use Notion Gantt View instead of Excel for better visualization.
●	Standardize WBS and Gantt Chart templates for team reuse in later phases.

4. Conclusion
Phase A helped me better understand the Planner role in ensuring schedule and optimizing resources. I learned how to balance between detailed planning and flexibility when changes occur. This experience gives me more confidence in estimation, work allocation and schedule monitoring in future real projects.

AI Evidence: I used ChatGPT to reference 3-level WBS structure and Gantt Chart examples from software projects, then adjusted to fit PetCareNow characteristics. Content and numbers were all compiled by the team.


V. PHASE A RETROSPECTIVE

Phase A Objectives

Phase A – Project Foundation aims to help the team:
●	Clearly define objectives, scope and development direction of PetCareNow project.
●	Become familiar with PMI-standard project management tools (Project Charter, Stakeholder Register, WBS, Risk Register, Gantt Chart).
●	Form teamwork skills, role assignment and effective coordination in real project simulation learning environment.
Thanks to this, the team has built a complete framework for the entire project lifecycle, laying the foundation for Phase B (Detailed Planning and Execution).

What the Team Did Well

●	Clear assignment: Each member took on a specific area, suitable to individual strengths (PM, WBS, Risk, Stakeholder, Editing...).
●	On-time schedule: Despite slight delays in some parts, the whole team completed all deliverables on required milestones (Week 4).
●	Synchronized and professional documentation: Layout, font, and presentation were unified. Automatic table of contents, headings, clear tables.
●	Deep understanding of PMI processes: All members understood the relationship between scope – schedule – cost – quality – risk.
●	Effective AI tool application: ChatGPT was used to reference sample structures and improve presentation methods, not copying content.

Challenges Encountered

●	Lack of document coordination experience: When consolidating files from multiple members, formatting errors, duplicate fonts, and broken table of contents appeared.
●	Unsynchronized communication: Some members updated progress slowly, requiring manual control by team leader.
●	Initial scope misunderstanding: Some expansion requirements (like caregiver verification) were put into main scope then had to be removed.
●	Lack of central management tools: Despite using Trello, monitoring progress and dependencies between tasks was still manual.

Lessons Learned

●	Communication is key: Short team meetings (daily check) help detect issues early and ensure schedule.
●	Standardize processes: Need standard templates (Word, Excel, Canva) to avoid presentation errors when merging files.
●	Early scope control: Before accepting new requirements, check impact on time and resources.
●	Continuous risk management: Risk Register monitoring must be done throughout, not just when submitting.
●	Apply professional tools: Next phase will integrate Notion or Jira for work management, linked with WBS.

Improvement Plan for Phase B

Area	Improvement Solution
Document synchronization	Create team template and set internal deadlines 2-3 days before due date.
Progress tracking	Use Notion + Gantt Timeline to visualize work.
Emerging risks	Create Risk Matrix and hold weekly risk assessment meetings.
Scope changes	Establish Change Control Process.
Team performance	Organize short weekly retrospectives for continuous improvement.

General Conclusion

Phase A helped the team form systematic project thinking, practice time management and team collaboration skills. The PetCareNow project not only finished report completion but also helped each member clearly recognize their role, responsibilities and the importance of planning in software management. The team believes that with this foundation, Phase B will be implemented faster, more effectively and more professionally.

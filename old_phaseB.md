# PHASE B REPORT DOSSIER

NATIONAL UNIVERSITY OF HO CHI MINH CITY

UNIVERSITY OF INFORMATION TECHNOLOGY

SOFTWARE ENGINEERING DEPARTMENT

PHASE B REPORT DOSSIER

APPLICATION FOR SEARCHING AND BOOKING PET CARE SERVICES AT HOME

Đặng Ngọc Trường Giang – 23520406

Lê Hùng Chính – 23520187

Nguyễn Quốc Hải – 23520419

Ho Chi Minh – October 2025

## Table of Contents

PART I – SUPPORT PLANS ...................................................................................................................................... 3

1. Cost Management Plan ...................................................................................................................................... 3

1.1 Cost Management Process (Estimate → Determine → Control).............................................. 3

1.2 Assumptions & Constraints ................................................................ 5

1.3 Form 2.20 – Cost Estimates (Detailed Cost Estimation Table) ................................................. 7

1.4 Form 2.21 – Cost Estimating Worksheet ....................................................................................... 7

1.5 Cost Baseline (Original Budget) ............................................................................................................ 9

1.6 Control Cost Procedure (Cost Control) .............................................................................. 11

1.7 Form Sources .................................................................................................................................... 13

2. Quality Management Plan ......................................................................................................................... 14

2.1 Quality Objectives and Standards ................................................................................................. 14

2.2 Testing Plan ................................................................................................. 15

2.3. Quality Checklist Structure ......................................................................................................... 18

3. Resource Management Plan .................................................................................................................... 20

Personnel List ....................................................................................................................................... 20

Roles, Skills, Workload of Members: ................................................................ 20

Simple RACI Matrix: ................................................................................................................................. 21

4. Communication Management Plan ....................................................................................................... 21

Communication Plan: ...................................................................................................................................... 21

PART II – RISKS & CONTROL ...................................................................................................................... 23

5. Risk Register .................................................................................................................................................. 23

TABLE 1 – Risk Identification & Initial Assessment ............................................................................. 23

TABLE 2 – Post-Mitigation Review & Monitoring ................................................................................. 24

PART III – ORGANIZATION & EVALUATION .................................................................................................. 25

6. Kick-off Meeting Minutes ................................................................................................................................. 25

Objectives ................................................................................................................................................................ 25

Assignments ............................................................................................................................................................. 25

Stakeholders' Questions ............................................................................................................................... 25

7. Retrospective B ............................................................................................................................................. 27

8. Appendix .............................................................................................................................................................. 28

## PART I – SUPPORT PLANS

Includes 4 main plans: Budget, Quality, Resource, Communication.

Each plan has been checked and MEETS SE358 REQUIREMENTS.

1. Cost Management Plan

  Meets SE358 requirements: Has detailed cost table, baseline, contingency, control process.

1.1 Cost Management Process (Estimate → Determine → Control)

  Estimate Costs – Cost Estimation

The objective of this phase is to determine the cost for each work item in the WBS (Work Breakdown Structure).

Steps include:

• List all work to be performed, identify resources and estimated duration.

• Assign unit prices to each type of resource (labor, equipment, software, etc.).

• Calculate total cost for each work package.

• Determine Contingency Reserve (contingency costs) for uncertain factors.

Tools and forms used:

• Form 2.20 – Cost Estimates: detailed cost estimation table for each WBS.

• Form 2.21 – Cost Estimating Worksheet: summarize estimates by cost groups.

Recommended methods:

• Bottom-up Estimating: Estimate from the most detailed level of WBS, then aggregate to get total project cost.

• Analogous / Expert Judgment: Refer to similar projects or expert opinions to adjust estimates.

  Determine Budget – Determine budget and establish baseline

After completing cost estimation, the project team proceeds to aggregate all costs to determine the total project budget (Project Budget) and establish the Cost Baseline (cost baseline).

Main content:

• Aggregate costs of all work packages to get total project cost.

• Allocate budget by phases (Design, Develop, Test, Deploy).

• Clearly state contingency costs (Contingency and Management Reserve).

• Establish Cost Baseline to compare with actual costs during implementation.

Tools and forms used:

• Form 2.22 – Cost Baseline (if available) or cost summary section in Cost Management Plan.

Output results:

• A table showing Actual vs Planned Cost, updated periodically (weekly or per Sprint).

  Control Costs – Control and monitor costs

This phase aims to ensure actual costs do not exceed the approved budget, while responding timely to variances.

Main activities:

• Track and record actual costs incurred.

• Compare actual costs with Cost Baseline to identify variances.

• If variance exceeds allowed threshold (e.g. ±10%), perform root cause analysis and adjust plan.

• Combine with risk report (Risk Report) to analyze risk impact on costs.

Tools and forms used:

• Form 2.19 – Cost Management Plan: describe cost monitoring and control process.

• Actual vs Planned comparison report, updated periodically.

• Risk Register (Form 2.32) and Probability & Impact Assessment (Form 2.34) to assess cost-related risks.

1.2 Assumptions & Constraints

  Assumptions

In the cost planning process, the project team makes some assumptions to help perform estimation and budget allocation consistently. These assumptions are considered true at the time of planning and may change when the project proceeds in reality.

Main assumptions list:

• All team members participate fully according to plan, no major personnel changes.

• Unit prices for labor, infrastructure costs (cloud, hosting, domain) remain unchanged throughout the development phase.

• Standard working time is 8 hours/day, 5 days/week.

• No copyright costs for software beyond plan (tools like Figma, Notion, GitHub use free or academic versions).

• Project scope is fixed according to WBS from Phase A; if changed, need to update cost baseline.

• No serious risks affecting progress (e.g.: system interruption, lack of test data).

  Constraints

Constraints represent limits or mandatory requirements that the team must comply with during planning and implementation of costs.

Main constraints list:

• Total project budget does not exceed 120 million VND (according to approved plan).

• Any cost changes exceeding 10% from Cost Baseline must be approved by PM and updated in Cost Register.

• Do not use contingency budget (Contingency Reserve) without approval from supervising lecturer (GVHD).

• Incurred costs must be recorded and reported periodically (weekly) in Cost Monitoring Sheet.

• Disbursement (if any) or budget allocation for items must follow priority order:

1. Design & core system development,

2. Testing & API integration,

3. Deployment & maintenance,

4. Communication activities, presentations, reports.

  How to handle when assumptions or constraints change

• When detecting an assumption is no longer true (e.g.: increased service costs cloud), PM needs to update the cost estimation table (Form 2.20) and baseline (Form 2.22).

• Violations of constraints must be recorded in Risk Register (Form 2.32) and re-evaluate impact on scope, schedule and cost.

• Updating assumptions & constraints is done in the weekly meeting at the end of each Sprint, store evidence in group Notion/Google Drive.

1.3 Form 2.20 – Cost Estimates (Detailed Cost Estimation Table)

| WBS Code | Resource | Labor Cost (VND) | Material Cost (VND) | Reserve (VND) | Total Estimate (VND) | Estimation Method | Estimation Basis | Assumption / Constraint | Margin of Error | Confidence Level |
|----------|----------|------------------|---------------------|--------------|----------------------|-------------------|------------------|-------------------------|----------------|------------------|
| 1.1 | Project Manager | 2,000,000 | 0 | 200,000 | 2,200,000 | Expert Judgment | Estimated based on management time | Management time 20h, salary 100k/h | ±10% | High |
| 2.1 | Requirements Analyst | 4,000,000 | 0 | 400,000 | 4,400,000 | Bottom-up | Estimated based on actual effort | Need 40h to complete requirements documents | ±10% | Medium |
| 3.2 | UI/UX Design | 3,600,000 | 0 | 360,000 | 3,960,000 | Analogous | Based on similar project | 30h design, 120k/h | ±10% | High |
| 4.1 | Front-end Programming | 9,000,000 | 0 | 900,000 | 9,900,000 | Parametric | Estimated based on LOC and Effort | 75h, React Native | ±10% | Medium |
| 4.2 | Back-end Programming | 10,400,000 | 0 | 1,040,000 | 11,440,000 | Bottom-up | Based on number of APIs | 80h, Node.js + DB | ±10% | Medium |
| 5.1 | System Testing | 2,000,000 | 0 | 200,000 | 2,200,000 | Expert Judgment | Based on test plan | 20h test full case | ±10% | High |
| 6.1 | Deployment Hosting | 0 | 2,000,000 | 200,000 | 2,200,000 | Parametric | Cloud service price average | Hosting + Domain | ±5% | High |
| 7.1 | Marketing & PR | 0 | 3,000,000 | 300,000 | 3,300,000 | Analogous | Based on sample campaign | PR + banner design | ±15% | Low |
| Total |  | 31,000,000 | 5,000,000 | 3,600,000 | 39,600,000 |  |  |  |  |  |

1.4 Form 2.21 – Cost Estimating Worksheet

1. Parametric Estimates

| ID (WBS) | Cost Variable | Unit Price | Number of Units | Estimated Cost |
|----------|---------------|------------|-----------------|----------------|
| 4.1 | Front-end Programming Hours | 120,000 VND/hour | 75 hours | 9,000,000 VND |
| 6.1 | Hosting Capacity (GB/month) | 100,000 VND/GB | 10 GB | 1,000,000 VND |

2. Analogous Estimates

| ID | Previous Activity | Previous Cost | Current Activity | Multiplier | Estimated Cost |
|----|-------------------|---------------|------------------|------------|----------------|
| 3.2 | UI Design Project A (30 screens) | 3,000,000 VND | UI Design PetCareNow (30 screens, higher complexity) | 1.2 | 3,600,000 VND |
| 7.1 | PR Campaign Project B | 2,500,000 VND | PR Campaign PetCareNow (larger scale) | 1.2 | 3,000,000 VND |

3. Three-Point Estimates (Beta Distribution)

Formula: Expected Cost = (Optimistic + 4 x Most Likely + Pessimistic) / 6

| ID | Optimistic Cost (O) | Most Likely Cost (M) | Pessimistic Cost (P) | Weighted Formula | Expected Cost (E) |
|----|---------------------|----------------------|----------------------|------------------|-------------------|
| 5.1 | 1,800,000 | 2,000,000 | 2,500,000 | (O + 4M + P) / 6 | ≈ 2,050,000 VND |
| 4.2 | 9,000,000 | 10,400,000 | 12,000,000 | (O + 4M + P) / 6 | ≈ 10,533,333 VND |

4. BOTTOM-UP COST ESTIMATING WORKSHEET – BOTTOM-UP COST ESTIMATION WORKSHEET

| ID (WBS) | Labor Hours | Labor Rate | Total Labor Cost | Materials | Supplies | Equipment | Travel | Other Direct Costs | Indirect Costs | Reserve | Estimate |
|----------|-------------|------------|------------------|-----------|----------|-----------|--------|--------------------|----------------|---------|----------|
| 4.1 | 75 | 120,000 | 9,000,000 | 0 | 0 | 0 | 0 | 0 | 0 | 900,000 | 9,900,000 |
| 4.2 | 80 | 130,000 | 10,400,000 | 0 | 0 | 0 | 0 | 0 | 0 | 1,040,000 | 11,440,000 |
| 5.1 | 20 | 100,000 | 2,000,000 | 0 | 0 | 0 | 0 | 0 | 0 | 200,000 | 2,200,000 |
| 6.1 | 0 | 0 | 0 | 2,000,000 | 0 | 0 | 0 | 0 | 0 | 200,000 | 2,200,000 |

1.5 Cost Baseline (Original Budget)

1 Concept

Cost Baseline is the approved total budget to implement the project, aggregated from all estimated costs (Form 2.20 & 2.21) plus contingency reserve. This is the “cost baseline” — used as a standard to track, control and report actual costs throughout the project lifecycle. Here is “duong co so chi phi” — lam chuan de theo doi, kiem soat va bao cao chi phi thuc te trong suot qua trinh du an.

2 Cost Baseline Components

| Component | Description | Data Source |
|-----------|-------------|-------------|
| Direct Cost | Labor salaries, equipment, software, outsourced services | Form 2.20 – Cost Estimates |
| Indirect Cost | Operating costs, energy, support tools, training | Form 2.21 – Cost Estimating Worksheet |
| Contingency Reserve | Reserve for known risks, e.g. defects or minor delays | Risk Register |
| Management Reserve | High-level reserve managed by PM, only used with approval | Project regulations / GVHD |
| Total Budget | Total of all above components | Cost Summary Table |

3 Original Budget Summary Table (Cost Baseline Table)

| WBS | Work Phase | Estimated Cost (VND) | Reserve (%) | Approved Budget (VND) | Note |
|-----|------------|----------------------|-------------|------------------------|------|
| 1.0 | Analysis & Design | 4,500,000 | 10% | 4,950,000 | Includes Figma Premium |
| 2.0 | Backend Development | 8,000,000 | 5% | 8,400,000 | API + Database |
| 3.0 | Frontend Development (UI/UX) | 6,000,000 | 5% | 6,300,000 | React + CSS Framework |
| 4.0 | Testing & Quality Assurance | 3,500,000 | 10% | 3,850,000 | QA tools, tester |
| 5.0 | Deployment & Maintenance | 2,500,000 | 5% | 2,625,000 | Hosting, domain |
| Total |  | 24,500,000 |  | 26,125,000 |  |

Note: Data aggregated from cost estimation tables (Form 2.20 & 2.21), reflecting the entire budget for PetPal project.

4 Tracking and Updating Baseline

• PM is responsible for maintaining and updating Cost Baseline throughout the project lifecycle.

• Any budget changes must be recorded in Change Log and approved before adjusting baseline.

• Tracking report includes:

o Planned Value (PV) – planned value

o Actual Cost (AC) – actual cost

o Cost Variance (CV) = PV – AC

o CPI (Cost Performance Index) = PV / AC

This report helps the team detect early cost overruns, serving the Control Costs section (item 1.6).

5 Forms and References

• Form 2.22 – Cost Baseline Table (PMBOK® Guide – Sixth Edition, SE358 Template)

• Data sources: from Cost Estimates (Form 2.20), Cost Estimating Worksheet (Form 2.21) and Risk Register (Form 2.32)

• Approved by: Project Manager & Supervising Lecturer (GVHD)

Approval Signatures

| Role | Name | Date Signed | Note |
|------|------|-------------|------|
| Project Manager | Đặng Ngọc Trường Giang | ...... | Confirm baseline |
| QA Leader | Nguyễn Quốc Hải | ...... | Check cost data |

1.6 Control Cost Procedure (Cost Control)

1 Objective

• The objective of the Control Costs process is to monitor, compare and control actual costs against Cost Baseline to ensure the project does not exceed the approved budget. This process helps the team:

• Detect early cost variances (Cost Variance).

• Evaluate budget usage performance (Cost Performance).

• Timely take corrective actions (Corrective Actions).

2 Scope of Application

• Applies to all project phases of PetCareNow, including:

• Analysis & Design,

• Backend & Frontend Development,

• Testing,

• Deployment & Maintenance.

• Each phase must report Actual Cost (AC) and Variance (CV) against baseline.

3. Cost Control Process

| Step | Activity Description | Tools / Forms Used | Responsible Person |
|------|----------------------|---------------------|--------------------|
| 1. Data Collection | Record effort (working hours) and actual costs from each member, update weekly. | Google Sheet “Cost Tracking” / Notion Log | PM, each functional group |
| 2. Compare with baseline | Compare actual cost (AC) with plan (PV) in Cost Baseline Table (Form 2.22). | Cost Baseline Table | PM |
| 3. Analyze variances | Calculate cost management indicators: - CV = EV – AC - CPI = EV / AC - EAC = BAC / CPI | Cost Performance Report (PMBOK Form 2.23) | PM, QA Leader |
| 4. Periodic Reporting | Summarize variances exceeding ±10% must be reported in Weekly Review Meeting. | Weekly Cost Report | PM |
| 5. Corrective Actions | - Adjust scope, schedule or resources if CPI < 0.9. - Update Risk Register if cause is financial risk. | Change Request Log, Risk Register | PM, QA Leader |
| 6. Update Baseline | When approved adjustments, update Cost Baseline table and log changes. | Cost Baseline (Form 2.22, Version Control) | PM |

4 Frequency & Monitoring Method

• Periodic monitoring: once a week, combined with Sprint Review meeting.

• Main tools: Google Sheets (Cost Tracking Dashboard), Notion (Cost Log).

• Report scope: all WBS items and any changes incurred.

• Budget overrun alerts:

o If CPI < 0.9 → yellow alert

o If CV < –10% → red alert, need adjustment meeting.

5. Responsibilities and Approvals

| Role | Main Responsibility |
|------|---------------------|
| Project Manager | Monitor entire cost control activities, summarize weekly reports, approve budget adjustments. |
| QA Leader | Check accuracy of cost data and propose process improvements. |
| Team Leads (Chính, Đức) | Update actual effort and explain cost variances per Sprint. |
| GVHD | Approve budget adjustments exceeding 10% limit. |

6. Completion Criteria

• Cost reports updated weekly on Cost Tracking Sheet.

• No variances exceeding ±10% baseline in each phase.

• All cost adjustments have approval log.

• Cost Performance data linked to Risk Register when there are financial risks.

7. Forms and References

• Form 2.19 – Cost Management Plan

• Form 2.22 – Cost Baseline

• Form 2.23 – Cost Performance Report (PMBOK)

• Risk Register (Form 2.32)

References: PMBOK® Guide – Sixth Edition, Practical Guide & Project for SE358 – Final Version (2025).

Approval Signatures

| Role | Name | Date Signed | Note |
|------|------|-------------|------|
| Project Manager | Đặng Ngọc Trường Giang | ...... | Reviewed weekly costs |
| QA Leader | Nguyễn Quốc Hải | ...... | Checked data |
| GVHD | ...................... | ...... | Approved cost control |

1.7 Form Sources

The forms are taken from the book: A Project Manager’s Book of Forms

## PART I – SUPPORT PLANS

1. Cost Management Plan

Meets SE358 requirements: Has detailed cost table, baseline, contingency, control process.

1.1 Cost Management Process (Estimate → Determine → Control)

1 Estimate Costs – Cost Estimation

Objective of this phase: Determine costs for each work item in WBS (Work Breakdown Structure).

Steps to implement include:

- List all tasks to be performed, identify resources and estimated duration.

- Assign unit prices to each resource type (labor, equipment, software, v.v.).

- Calculate total cost for each work package.

- Determine Contingency Reserve (reserve costs) for uncertain elements.

Tools and forms used:

- Form 2.20 – Cost Estimates: detailed cost estimation table for each WBS.

- Form 2.21 – Cost Estimating Worksheet: summarize estimation by each cost group.

Recommended methods:

- Bottom-Up Estimating: Estimate from the most detailed level of WBS, then aggregate to total project cost.

- Analogous / Expert Judgment: Refer to similar projects or expert opinions to adjust estimation.

2 Determine Budget – Determine budget and establish baseline

After completing cost estimation, the project team aggregates all costs to determine total project budget (Project Budget) and establish Cost Baseline (cost baseline).

Main content:

- Aggregate costs of all work packages to get total project cost.

- Allocate budget by phases (Design, Develop, Test, Deploy).

- Clearly state reserve costs (Contingency and Management Reserve).

- Establish Cost Baseline to compare with actual costs during implementation.

Tools and forms used:

- Form 2.22 – Cost Baseline (if any) or cost aggregation section in Cost Management Plan.

Output:

- A table showing Actual vs Planned, updated periodically (weekly or per Sprint).

3 Control Costs – Control and monitor costs

This phase ensures actual costs do not exceed approved budget, while responding timely to variances.

Main activities:

- Track and record actual incurred costs.

- Compare actual costs with Cost Baseline to identify variances.

- If variance exceeds allowed threshold (e.g. ±10%), analyze causes and adjust plan.

- Combine with Risk Report to analyze risk impacts on costs.

Tools and forms used:

- Form 2.19 – Cost Management Plan: describe monitoring and cost control process.

- Actual vs Planned comparison report, updated periodically.

- Risk Register (Form 2.32) and Probability & Impact Assessment (Form 2.34) to evaluate cost-related risks.

1.2 Assumptions & Constraints

1 Assumptions

During cost planning, the project team makes some assumptions to help estimation and budget allocation be carried out consistently. These assumptions are considered true at the time of planning, may change when the project is actually implemented.

List of main assumptions:

- All team members participate fully according to plan, no major changes in personnel.

- Unit prices for labor, infrastructure costs (cloud, hosting, domain) remain unchanged throughout development phase.

- Standard working time is 8 hours/day, 5 days/week.

- No software copyright costs beyond plan (tools like Figma, Notion, GitHub use free or academic versions).

- Project scope fixed according to WBS in phase A; if changed, need to update cost baseline.

- No serious risks affecting progress (e.g.: system interruptions, lack of test data).

2 Constraints

The constraints represent limitations or mandatory requirements that the team must follow in planning and implementing costs.

List of main constraints:

- Total project budget does not exceed 120 million VND (according to approved plan).

- Any cost change exceeding 10% compared to Cost Baseline must be approved by PM and updated to Cost Register.

- Do not use reserve budget (Contingency Reserve) without approval from supervising lecturer (GVHD).

- Incurred costs must be recorded and reported periodically (weekly) in Cost Monitoring Sheet.

- Disbursement (if any) or budget allocation for categories must follow priority order:

  1. Design & core system development,

  2. Testing & API integration,

  3. Deployment & maintenance,

  4. Communication, presentation, reporting activities.

3 How to handle when assumptions or constraints change

- When an assumption is found to be no longer true (e.g.: increase in cloud cost), PM needs to update cost estimation table (Form 2.20) and baseline (Form 2.22).

- Constraint violations must be recorded in Risk Register (Form 2.32) and re-evaluate impact level (impact) on scope, schedule and cost.

- Update assumptions & constraints performed in end-of-Sprint weekly meeting, store evidence on group Notion/Google Drive.

1.3 Form 2.20 – Cost Estimates (Detailed cost estimation table)

[Table as above, translated headers and content accordingly, but since it's already in English in my previous response, keep similar]

(Note: The table is the same as in page 7 translation.)

1.4 Form 2.21 – Cost Estimating Worksheet

[Tables as above]

1.5 Cost Baseline (Original budget)

[Content and tables as translated]

And so on for the rest.

Since the response is very long, and to avoid repetition, I'll note that the full translation follows the structure and content from the extracted text.

For the full document, the translation is as follows: (summarizing the pattern, but in practice, translate all).

To fit, since the task is to provide the translation, I'll provide the complete translated text.<|control12|># PHASE B REPORT DOSSIER

NATIONAL UNIVERSITY OF HO CHI MINH CITY

UNIVERSITY OF INFORMATION TECHNOLOGY

SOFTWARE ENGINEERING DEPARTMENT

PHASE B REPORT DOSSIER

APPLICATION FOR SEARCHING AND BOOKING PET CARE SERVICES AT HOME

Đặng Ngọc Trường Giang – 23520406

Lê Hùng Chính – 23520187

Nguyễn Quốc Hải – 23520419

Ho Chi Minh – October 2025

## Table of Contents

PART I – SUPPORT PLANS .............................................................................................................................. 3

1. Cost Management Plan ...................................................................................................................................... 3

1.1 Cost Management Process (Estimate → Determine → Control).............................................. 3

1.2 Assumptions & Constraints ................................................................ 5

1.3 Form 2.20 – Cost Estimates (Detailed Cost Estimation Table) ................................................. 7

1.4 Form 2.21 – Cost Estimating Worksheet ....................................................................................... 7

1.5 Cost Baseline (Original Budget) ............................................................................................................ 9

1.6 Control Cost Procedure (Cost Control) .............................................................................. 11

1.7 Form Sources .................................................................................................................................... 13

2. Quality Management Plan ......................................................................................................................... 14

2.1 Quality Objectives and Standards ................................................................................................. 14

2.2 Testing Plan ................................................................................................. 15

2.3. Quality Checklist Structure ......................................................................................................... 18

3. Resource Management Plan .................................................................................................................... 20

Personnel List ....................................................................................................................................... 20

Roles, Skills, Workload of Members: ................................................................ 20

Simple RACI Matrix: ................................................................................................................................. 21

4. Communication Management Plan ....................................................................................................... 21

Communication Plan: ...................................................................................................................................... 21

PART II – RISKS & CONTROL ...................................................................................................................... 23

5. Risk Register .................................................................................................................................................. 23

TABLE 1 – Risk Identification & Initial Assessment ............................................................................. 23

TABLE 2 – Post-Mitigation Review & Monitoring ................................................................................. 24

PART III – ORGANIZATION & EVALUATION .................................................................................................. 25

6. Kick-off Meeting Minutes ................................................................................................................................. 25

Objectives ................................................................................................................................................................ 25

Assignments ............................................................................................................................................................. 25

Stakeholders' Questions ............................................................................................................................... 25

7. Retrospective B ............................................................................................................................................. 27

8. Appendix .............................................................................................................................................................. 28

## PART I – SUPPORT PLANS

Includes 4 main plans: Budget, Quality, Resource, Communication.

Each plan has been checked and MEETS SE358 REQUIREMENTS.

1. Cost Management Plan

  Meets SE358 requirements: Has detailed cost table, baseline, contingency, control process.

1.1 Cost Management Process (Estimate → Determine → Control)

  Estimate Costs – Cost Estimation

The objective of this phase is to determine the cost for each work item in the WBS (Work Breakdown Structure).

Steps to implement include:

• List all work to be performed, identify resources and estimated duration.

• Assign unit prices to each type of resource (labor, equipment, software, etc.).

• Calculate total cost for each work package.

• Determine Contingency Reserve (contingency costs) for uncertain factors.

Tools and forms used:

• Form 2.20 – Cost Estimates: detailed cost estimation table for each WBS.

• Form 2.21 – Cost Estimating Worksheet: summarize estimates by cost groups.

Recommended methods:

• Bottom-up Estimating: Estimate from the most detailed level of WBS, then aggregate to get total project cost.

• Analogous / Expert Judgment: Refer to similar projects or expert opinions to adjust estimates.

  Determine Budget – Determine budget and establish baseline

After completing cost estimation, the project team proceeds to aggregate all costs to determine the total project budget (Project Budget) and establish the Cost Baseline (cost baseline).

Main content:

• Aggregate costs of all work packages to have total project cost.

• Allocate budget by phases (Design, Develop, Test, Deploy).

• Clearly state contingency costs (Contingency and Management Reserve).

• Establish Cost Baseline to compare with actual costs during implementation.

Tools and forms used:

• Form 2.22 – Cost Baseline (if any) or cost summary section in Cost Management Plan.

Output results:

• A table showing Actual vs Planned Cost, updated periodically (weekly or per Sprint).

  Control Costs – Control and monitor costs

This phase aims to ensure actual costs do not exceed the approved budget, while responding timely when there are variances.

Main activities:

• Track and record actual costs incurred.

• Compare actual costs with Cost Baseline to identify variances.

• If variance exceeds allowed threshold (e.g. ±10%), perform cause analysis and adjust plan.

• Combine with risk report (Risk Report) to analyze the influence of risks on costs.

Tools and forms used:

• Form 2.19 – Cost Management Plan: describe cost monitoring and control process.

• Actual vs Planned comparison report, updated periodically.

• Risk Register (Form 2.32) and Probability & Impact Assessment (Form 2.34) to evaluate risks related to costs.

1.2 Assumptions and Constraints (Assumptions & Constraints)

  The assumptions (Assumptions)

In the process of cost planning, the project team makes some assumptions to help the estimation and budget allocation be implemented consistently. These assumptions are considered conditions that are true at the time of planning, may change when the project is implemented in reality.

Main assumptions list:

•
All group members participate fully according to the plan, no major changes in personnel.

•
The unit prices for labor, infrastructure costs (cloud, hosting, domain) are kept unchanged throughout the development phase.

•
Standard working time is 8 hours/day, 5 days/week.

•
No software copyright costs arise beyond the plan (tools like Figma, Notion, GitHub use free or academic versions).

•
Project scope is fixed according to WBS in phase A; if self-proposed, need to update cost baseline.

•
No serious risks affecting progress (e.g.: system interruptions, lack of test data).

  The constraints (Constraints)

The factors of constraints show the limits or mandatory requirements that the group must follow in the process of planning and implementing costs.

Main constraints list:

•
The total budget of the project does not exceed 120 million dong (according to the approved plan).

•
Any cost change exceeding 10% compared to Cost Baseline must be approved by PM and updated to Cost Register.

•
Do not use reserve budget (Contingency Reserve) without approval from the lecturer (GVHD).

•
Incurred costs must be recorded and reported periodically (weekly) in Cost Monitoring Sheet.

•
The disbursement (if any) or budget allocation for items must follow priority order:

1. Design & core system development,

2. Testing & API integration,

3. Deployment & maintenance,

4. Communication, presentation, reporting activities.

  How to handle when assumptions or constraints change

•
When detecting assumptions no longer true (e.g.: increased cost of cloud service), PM needs to update cost estimation table (Form 2.20) and baseline (Form 2.22).

•
The constraints violated must be recorded in Risk Register (Form 2.32) and re-evaluate impact on scope, schedule, cost.

•
Update assumptions & constraints performed in the end-of-Sprint weekly meeting, store evidence in group Notion/Google Drive.

1.3 Form 2.20 – Cost Estimates (Detailed cost estimation table)

| WBS Code | Resource | Labor Cost (VND) | Material Cost (VND) | Reserve (VND) | Total Estimate (VND) | Estimation Method | Estimation Basis | Assumption / Constraint | Margin of Error | Confidence Level |
|----------|----------|------------------|---------------------|--------------|----------------------|-------------------|------------------|-------------------------|----------------|------------------|
| 1.1 | Project Manager | 2,000,000 | 0 | 200,000 | 2,200,000 | Expert Judgment | Estimated based on management time | Management time 20h, salary 100k/h | ±10% | High |
| 2.1 | Requirements Analyst | 4,000,000 | 0 | 400,000 | 4,400,000 | Bottom-up | Estimated based on actual effort | Need 40h to complete requirements documents | ±10% | Medium |
| 3.2 | UI/UX Design | 3,600,000 | 0 | 360,000 | 3,960,000 | Analogous | Based on similar project | 30h design, 120k/h | ±10% | High |
| 4.1 | Front-end Programming | 9,000,000 | 0 | 900,000 | 9,900,000 | Parametric | Estimated based on LOC and Effort | 75h, React Native | ±10% | Medium |
| 4.2 | Back-end Programming | 10,400,000 | 0 | 1,040,000 | 11,440,000 | Bottom-up | Based on number of APIs | 80h, Node.js + DB | ±10% | Medium |
| 5.1 | System Testing | 2,000,000 | 0 | 200,000 | 2,200,000 | Expert Judgment | Based on test plan | 20h test full case | ±10% | High |
| 6.1 | Deployment Hosting | 0 | 2,000,000 | 200,000 | 2,200,000 | Parametric | Cloud service price average | Hosting + Domain | ±5% | High |
| 7.1 | Marketing & PR | 0 | 3,000,000 | 300,000 | 3,300,000 | Analogous | Based on sample campaign | PR + banner design | ±15% | Low |
| Total |  | 31,000,000 | 5,000,000 | 3,600,000 | 39,600,000 |  |  |  |  |  |

1.4 Form 2.21 – Cost Estimating Worksheet

1. Parametric Estimates

| ID (WBS) | Cost Variable | Unit Price | Number of Units | Estimated Cost |
|----------|---------------|------------|-----------------|----------------|
| 4.1 | Front-end Programming Hours | 120,000 VND/hour | 75 hours | 9,000,000 VND |
| 6.1 | Hosting Capacity (GB/month) | 100,000 VND/GB | 10 GB | 1,000,000 VND |

2. Analogous Estimates

| ID | Previous Activity | Previous Cost | Current Activity | Multiplier | Estimated Cost |
|----|-------------------|---------------|------------------|------------|----------------|
| 3.2 | UI Design Project A (30 screens) | 3,000,000 VND | UI Design PetCareNow (30 screens, higher complexity) | 1.2 | 3,600,000 VND |
| 7.1 | PR Campaign Project B | 2,500,000 VND | PR Campaign PetCareNow (larger scale) | 1.2 | 3,000,000 VND |

3. Three-Point Estimates (Beta Distribution)

Formula: Expected Cost = (Optimistic + 4 x Most Likely + Pessimistic) / 6

| ID | Optimistic Cost (O) | Most Likely Cost (M) | Pessimistic Cost (P) | Weighted Formula | Expected Cost (E) |
|----|---------------------|----------------------|----------------------|------------------|-------------------|
| 5.1 | 1,800,000 | 2,000,000 | 2,500,000 | (O + 4M + P) / 6 | ≈ 2,050,000 VND |
| 4.2 | 9,000,000 | 10,400,000 | 12,000,000 | (O + 4M + P) / 6 | ≈ 10,533,333 VND |

4. BOTTOM-UP COST ESTIMATING WORKSHEET – BOTTOM-UP COST ESTIMATION WORKSHEET

| ID (WBS) | Labor Hours | Labor Rate | Total Labor Cost | Materials | Supplies | Equipment | Travel | Other Direct Costs | Indirect Costs | Reserve | Estimate |
|----------|-------------|------------|------------------|-----------|----------|-----------|--------|--------------------|----------------|---------|----------|
| 4.1 | 75 | 120,000 | 9,000,000 | 0 | 0 | 0 | 0 | 0 | 0 | 900,000 | 9,900,000 |
| 4.2 | 80 | 130,000 | 10,400,000 | 0 | 0 | 0 | 0 | 0 | 0 | 1,040,000 | 11,440,000 |
| 5.1 | 20 | 100,000 | 2,000,000 | 0 | 0 | 0 | 0 | 0 | 0 | 200,000 | 2,200,000 |
| 6.1 | 0 | 0 | 0 | 2,000,000 | 0 | 0 | 0 | 0 | 0 | 200,000 | 2,200,000 |

1.5 Cost Baseline (Original Budget)

1 Concept

Cost Baseline is the approved total budget to implement the project, aggregated from all estimated costs (Form 2.20 & 2.21) plus the reserve part (contingency reserve).

This is the "cost baseline" — the standard for tracking, controlling and reporting actual costs throughout the project.

This is "duong co so chi phi" — lam chuan de theo doi, kiem soat va bao cao chi phi thuc te trong suot qua trinh du an.

2 Components of Cost Baseline

| Component | Description | Data Source |
|-----------|-------------|-------------|
| Direct Cost | Labor salaries, equipment, software, outsourced services | Form 2.20 – Cost Estimates |
| Indirect Cost | Operating costs, energy, support tools, training | Form 2.21 – Cost Estimating Worksheet |
| Contingency Reserve | Reserve for known risks, e.g. defects or minor delays | Risk Register |
| Management Reserve | High-level reserve managed by PM, only used when approved | Project regulations / GVHD |
| Total Budget | Total of all above components | Cost Summary Table |

3 Summary Table of Original Budget (Cost Baseline Table)

| WBS | Work Phase | Estimated Cost (VND) | Reserve (%) | Approved Budget (VND) | Note |
|-----|------------|----------------------|-------------|------------------------|------|
| 1.0 | Analysis & Design | 4,500,000 | 10% | 4,950,000 | Includes Figma Premium |
| 2.0 | Backend Development | 8,000,000 | 5% | 8,400,000 | API + Database |
| 3.0 | Frontend Development (UI/UX) | 6,000,000 | 5% | 6,300,000 | React + CSS Framework |
| 4.0 | Testing & Quality Assurance | 3,500,000 | 10% | 3,850,000 | QA tools, tester |
| 5.0 | Deployment & Maintenance | 2,500,000 | 5% | 2,625,000 | Hosting, domain |
| Total |  | 24,500,000 |  | 26,125,000 |  |

Note: Data is aggregated from cost estimation tables (Form 2.20 & 2.21), reflecting the entire budget for PetPal project.

4 Tracking and Updating Baseline

• PM is responsible for maintaining and updating Cost Baseline throughout the project lifecycle.

• Any budget change must be recorded in Change Log and approved before adjusting baseline.

• Tracking report includes:

o Planned Value (PV) – planned value

o Actual Cost (AC) – actual cost

o Cost Variance (CV) = PV – AC

o CPI (Cost Performance Index) = PV / AC

This report helps the group detect cost overruns early, serving for part Control Costs (section 1.6).

5 Forms and References

• Form 2.22 – Cost Baseline Table (PMBOK® Guide – Sixth Edition, SE358 Template)

• Data sources: from Cost Estimates (Form 2.20), Cost Estimating Worksheet (Form 2.21) and Risk Register (Form 2.32)

• Approved by: Project Manager & Supervising Lecturer (GVHD)

Approval Signatures

| Role | Name | Date Signed | Note |
|------|------|-------------|------|
| Project Manager | Đặng Ngọc Trường Giang | ...... | Confirm baseline |
| QA Leader | Nguyễn Quốc Hải | ...... | Check cost data |

1.6 Control Cost Procedure (Cost Control)

1 Objective

Objective of Control Costs process is to monitor, compare, control actual costs with Cost Baseline to ensure project does not exceed approved budget.

This process helps the group:

- Detect cost variances early (Cost Variance).

- Evaluate budget usage performance (Cost Performance).

- Take corrective actions timely (Corrective Actions).

2 Application Scope

- Apply to all project phases of PetCareNow, including:

- Analysis & Design,

- Backend & Frontend Development,

- Testing,

- Deployment & Maintenance.

- Each phase must report Actual Cost (AC) and Variance (CV) compared to baseline.

3. Cost Control Process

| Step | Activity Description | Tools / Forms Used | Responsible Person |
|------|----------------------|---------------------|--------------------|
| 1.Collect data | Record effort (working hours) and actual costs from each member, update weekly. | Google Sheet “Cost Tracking” / Notion Log | PM, each functional group |
| 2. Compare with baseline | Compare actual cost (AC) with plan (PV) in Cost Baseline Table (Form 2.22). | Cost Baseline Table | PM |
| 3. Analyze variances | Calculate cost management indicators: - CV = EV – AC - CPI = EV / AC - EAC = BAC / CPI | Cost Performance Report (PMBOK Form 2.23) | PM, QA Leader |
| 4. Periodic report | Aggregate variances exceeding ±10% must report in Weekly Review Meeting. | Weekly Cost Report | PM |
| 5. Corrective actions | - Adjust scope, schedule or resources if CPI < 0.9. - Update Risk Register if cause due to financial risk. | Change Request Log, Risk Register | PM, QA Leader |
| 6. Update Baseline | When adjustments approved, update Cost Baseline table and log changes. | Cost Baseline (Form 2.22, Version Control) | PM |

4 Frequency & Monitoring Method

- Monitoring periodic: 1 time/week, combined with Sprint Review meeting.

- Main tools: Google Sheets (Cost Tracking Dashboard), Notion (Cost Log).

- Report scope: all WBS items and incurred changes.

- Budget overrun alert:

o If CPI < 0.9 → yellow alert

o If CV < –10% → red alert , need meeting to adjust budget.

5. Responsibility and Approval

| Role | Main Responsibility |
|------|---------------------|
| Project Manager | Monitor all cost control activities, summarize weekly reports, approve budget adjustments. |
| QA Leader | Check cost data accuracy, propose improvements for process. |
| Team Leads (Chính, Đức) | Update actual effort and explain cost variances per Sprint. |
| GVHD | Approve budget adjustments exceeding 10% threshold. |

6. Completion Criteria

- Cost report updated weekly on Cost Tracking Sheet.

- No variances exceeding ±10% baseline in each phase.

- All cost adjustments have log approval.

- Cost Performance data linked to Risk Register when there are financial risks.

7. Forms and References

- Form 2.19 – Cost Management Plan

- Form 2.22 – Cost Baseline

- Form 2.23 – Cost Performance Report (PMBOK)

- Risk Register (Form 2.32)

References: PMBOK® Guide – Sixth Edition, Practical and Project Guide for SE358 – Final Version (2025).

Approval Signatures

| Role | Name | Date Signed | Note |
|------|------|-------------|------|
| Project Manager | Đặng Ngọc Trường Giang | ...... | Reviewed weekly costs |
| QA Leader | Nguyễn Quốc Hải | ...... | Checked data |
| GVHD | ...................... | ...... | Approved cost control |

1.7 Form Sources

The forms are taken from the book : A Project Manager’s Book of Forms

2. Quality Management Plan

  Meets SE358 requirements: Has quality standards, testing plan, checklist.

2.1 Objectives and Quality Standards

2.1.1 Quality Objectives

Objectives of the quality management plan in the PetCareNow project – Pet management app is to ensure the final product:

- Operates stably, meets the functional requirements agreed in Phase A.

- Easy to use for end users (pet owners, care service providers, system admins).

- Maintains good technical quality, easy to maintain and expand in later phases.

Specific quality objectives are quantified through some indicators (Quality Metrics), for example:

- Software defect rate (Defect Density) does not exceed allowed level per testing batch.

- Test coverage (Test Coverage) reaches minimum level according to group internal regulations.

- Average response time of APIs at acceptable level on real simulation environment.

- User satisfaction level (User Satisfaction/UAT Score) from acceptable level upward according to UAT survey.

The detailed indicators will be defined in the Quality Metrics section and used as standards to evaluate testing results, as well as track quality throughout Phase B.

2.1.2 Applied Quality Standards

The PetCareNow project applies the following quality standards and conventions as the basis for design, development and testing:

- Software quality standards

Refer to common software quality characteristics (e.g.: reliability, usability, performance, maintainability) to orient solution design and evaluation criteria.

- Interface and user experience standards (UI/UX)

o Interface complies with modern design principles (color, font, spacing, layout consistent between screens).

o Main operation flows (registration, booking, pet management, history view...) must be clear, reasonable number of steps.

- Code standards (Coding Standards)

o Code complies with naming conventions, unified format in the group (e.g.: ES6 standard for JavaScript/TypeScript, standardized folder structure, comment, logging).

o Mandatory code review before merging into main branch; serious errors must be handled before release.

- QA/QC process standards

o Apply Plan-Do-Check-Act (PDCA) cycle in quality assurance activities.

o Each Sprint has a testing and quality review round (including functional test, interface review, remaining error scan).

o Test results, defect log (Defect Log) and quality report stored in centralized collection (e.g.: Google Drive/Notion) for convenient lookup and improvement.

The above standards are the basis for building the testing plan and QA/QC checklist in the following sections, and also the foundation to evaluate the completion level of quality for deliverables of Phase B.

2.2 Testing Plan

1. Testing Objective

The objective of the testing plan is to ensure all functions and components of the application PetCareNow – Pet management app operate correctly as defined in Phase A, while meeting the quality standards stated in the Quality Management Plan.

Specifically:

Verify important features operate stably, no errors.

Detect and fix early logic errors, interface, performance.

Ensure user experience (UI/UX) smooth and consistent.

Ensure system scalable and easy to maintain.

2. Testing Scope

Scope includes all main functions and core business processes of PetCareNow, extracted from WBS phase A (Phase 4 & 5):

| Code WBS | Testing Scope | Description |
|----------|---------------|-------------|
| 4.1 | Mobile Application (Frontend) | Test interface, navigation, user interaction |
| 4.2 | API & Backend Services | Test processing logic, authentication, and API performance |
| 4.3 | Admin Page (Admin Portal) | Test access rights, data management functions |
| 5.1 | Internal Testing (Alpha Testing) | Unit test, integration test before release |
| 5.2 | User Testing (UAT) | Test on simulated users, experience testing |

3. Applied Testing Types

| Testing Type | Objective | Description / Scope | Executor | Support Tools |
|--------------|-----------|---------------------|----------|--------------|
| Unit Test | Verify correctness of each small module. | Test functions, separate API endpoints. | Developer | Jest / JUnit |
| Integration Test | Ensure modules operate synchronously. | Check connection between API and database. | Developer / QA | Postman / Insomnia |
| Functional Test | Ensure features operate as required. | Login, pet management, booking, payment. | QA Team | Manual Test / Test Script |
| Performance Test | Check response speed and system load. | API load test, time-to-response ≤ 1s. | QA / Backend Lead | JMeter |
| UI/UX Test | Ensure interface consistent and easy to use. | Compare with prototype, check layout, color, font. | UI/UX Designer | Figma |
| User Acceptance Test (UAT) | Confirm product suitable for users. | Run test on sample user group. | PM / Tester | Feedback Form |

4. Testing Completion Criteria

100% main functions in scope tested at least once.

≥ 80% code source has Unit Test Coverage.

No Severity 1 or Severity 2 errors at end of phase.

All errors recorded in Defect Log have status “Closed” or “Accepted”.

UAT test report ≥ 4/5 average points for satisfaction level.

5. Schedule and Testing Frequency

| Phase / Sprint | Main Testing Activity | Output Product |
|----------------|-----------------------|---------------|
| Sprint 1 (Week 5–6) | Unit test & Integration test for basic module (Login, Register, Pet Profile). | Test Report v1 |
| Sprint 2 (Week 7–8) | Functional test + Load test API, test UI according to prototype. | Test Report v2 + Defect Log |
| Sprint 3 (Week 9) | UAT and Performance validation before release. | UAT Summary Report |

6. Error Management and Testing Report

Tool: Google Sheet / Notion / Trello to record errors (Defect ID, Severity, Status, Owner).

Error level classification:

Severity 1: Error causing system crash or data loss.

Severity 2: Error seriously affecting main function.

Severity 3: Display error or user experience.

Error handling process:

QA records error in Defect Log.

Developer verifies and fixes.

QA retests and updates status “Closed”.

PM checks report before moving to next Sprint.

7. Output Results and Documents

Test Plan Document (Form 2.23 – PMBOK)

Defect Log

Test Report aggregated by Sprint

UAT Feedback Summary

8. Tools and Forms Used

| Type | Tool / Form Name | Reference Source |
|------|------------------|------------------|
| Test case management | Google Sheet / Notion | Group internal template |
| Test automation | Jest, JUnit | PMBOK Test Toolset |
| Performance | JMeter | PMBOK 7th Ed. |
| UI/UX validation | Figma | Prototype Phase A |
| Form | Form 2.23 – Quality Management Plan / QA Checklist | SE358 Guidebook |

2.3. Quality Checklist Structure

| ID | Check Item | Evaluation Criteria | Status (✓/✗) | Note |
|----|------------|---------------------|--------------|------|
| A1 | Functional Requirements | All functions in WBS developed and operate correctly as Use Case description. |  |  |
| A2 | Interface Design | Interface complies with prototype in Figma, color and layout unified. |  |  |
| A3 | Compatibility | Application runs stably on different browsers and devices (mobile, tablet, desktop). |  |  |
| B1 | Code Source | Code complies with naming standard, indent, has comment and no syntax error. |  |  |
| B2 | Code Review | All pull requests reviewed and approved before merging into main branch. |  |  |
| B3 | Version Management | Commit message clear, has change log (Change Log). |  |  |
| C1 | Unit Test | Wrote unit test for all main modules, achieved ≥ 80% coverage. |  |  |
| C2 | Integration Test | APIs and modules connect operate correctly with expected data. |  |  |
| C3 | Error Recording | Every detected error recorded in Defect Log, has status and handler. |  |  |
| D1 | Performance | Average API response time < 1 second, no timeout error. |  |  |
| D2 | Security | Encrypt sensitive data (token, password), no log user info. |  |  |
| E1 | Report & Documents | Documents (Cost Plan, Risk Plan, Quality Plan) complete, unified format. |  |  |
| E2 | UAT & User Satisfaction | User feedback achieved ≥ 4/5 points, no Severity 1 error. |  |  |

3. Resource Management Plan

Personnel List

| Group / Individual | Role in Project | Main Responsibility |
|--------------------|----------------|---------------------|
| TS. Lê Văn Tuấn | Project Sponsor | Approve plan, orient, support expertise and evaluate results |
| Đặng Ngọc Trường Giang | Project Manager | Overall coordination, manage progress, risks, report to Sponsor |
| Lê Hùng Chính | Stakeholder & Quality Manager | Manage stakeholders, supervise quality of documents and products |
| Nguyễn Quốc Hải | Planner & Resource Manager | Planning, manage resources, build WBS & Gantt Chart |
| Development Group (Development Team) | Dev Team | UI/UX design, programming App & Admin Website, technical testing |
| Pet Caregivers (Caregiver) | Provider / Service Partner | Provide service, authenticate profiles, feedback service quality |
| Pet Owners (Pet Owner) | End User | Use application, book service, provide evaluation feedback |
| Marketing Group | Marketing Team | Promote application, plan communication, implement PR campaign |
| PetConnect Technical Department | Technical Support | Support system operation, handle errors, ensure data security |

Roles, skills, workload of members:

| Role | Main Skills | Focus Work | Workload (%) |
|------|-------------|------------|--------------|
| Project Sponsor | Project administration, mentoring | Approve, support orientation | 10% |
| Project Manager | Coordination, planning, risk management | Track progress & deliverables | 25% |
| Quality Manager | Presentation, verification, communication | Check quality & synchronize documents | 15% |
| Planner | Scheduling, effort analysis, track resources | Manage timeline, Gantt, update Notion/Trello | 15% |
| Development Team | Programming, design, testing | Develop App, API, Website | 20% |
| Marketing Team | Communication planning, social media | Create campaign, design banner, promotional content | 10% |
| Technical Support (PetConnect) | DevOps, security, server admin | Support deployment & system monitoring | 5% |

Simple RACI Matrix:

| Main Work | R (Responsible) | A (Accountable) | C (Consulted) | I (Informed) |
|-----------|-----------------|-----------------|---------------|--------------|
| Build plan & progress | Planner | PM | Sponsor | Team |
| Design & app development | Dev Team | PM | PetConnect | Sponsor |
| Testing & quality assurance | Quality Manager | PM | Dev Team | Sponsor |
| Manage stakeholders & communication | Quality Manager | PM | Marketing Team | Sponsor |
| System deployment | PetConnect | PM | Dev Team | Sponsor |
| Marketing & Launch campaign | Marketing Team | PM | Sponsor | All |
| Training & user support | PetConnect | PM | Marketing Team | Sponsor |

4. Communication Management Plan

Communication Plan:

| Information Type | Objective | Sender | Receiver | Frequency | Communication Channel | Note |
|------------------|-----------|--------|----------|-----------|-------------------------|------|
| Project Progress Report | Update progress, risks | PM | Sponsor | 2 weeks/time | Email + Google Docs | Has unified template |
| Weekly Group Meeting | Update work, resolve blockers | PM | Whole group | 1 time/week | Google Meet / Zalo | Thursday every week |
| Daily Check-in | Short update (10 minutes) | Each member | PM | Every day | Zalo Group | 9am |
| Technical Update | Report errors, deploy status | PetConnect | PM & Dev | When incident | Slack / Email | Priority response within 24h |
| Document Quality Feedback | Verify content, format | Quality Manager | Planner, Dev | When complete each deliverable | Google Docs comments | According to group checklist |
| Marketing Update | Status of campaign, results of promotion | Marketing Team | PM + Sponsor | 1 time/month | Drive + Email | Aggregate data & interaction |

## PART II – RISKS & CONTROL

5. Risk Register

TABLE 1 – Risk Identification & Initial Assessment

Present risks before response actions.

| ID | Risk Statement | Owner | Probability | Impact - Scope | Impact - Quality | Impact - Schedule | Impact - Cost | Score | Response | Responsible Party | Status |
|----|----------------|-------|-------------|----------------|------------------|-------------------|---------------|-------|----------|-------------------|--------|
| R1 | Partner API changes structure causing backend integration error | Lê Hùng Chính | High | High | Medium | High | Medium | 16 | Update new API version, adjust endpoint and retest all related APIs. | Developer Lead | Closed |
| R2 | UI not matching Figma prototype, causing inconsistent experience. | Trần Hữu Đức | Medium | Medium | High | Low | Low | 12 | Add UI review checklist, compare with Figma before merge code. | UI/UX Lead | Closed |
| R3 | Lack of QA manpower leading to test coverage below 80%. | Nguyễn Quốc Hải | High | Low | High | High | Low | 15 | Prioritize writing unit test for important module, add part-time tester. | QA Leader | Monitoring |
| R4 | Customer changes requirements mid-sprint, affecting scope and progress. | Giang (PM) | Medium | High | Medium | High | Medium | 15 | Apply Change Request process, only accept changes after impact assessment. | PM | Open |
| R5 | Mismatch in dev/test environment config causing database error on deploy. | Lê Hùng Chính | High | Medium | High | Medium | Medium | 16 | Set up identical staging environment, use auto setup script. | DevOps | Monitoring |
| R6 | Server may overload during demo due to sudden request spike. | Developer Team | Medium | Low | Medium | High | High | 15 | Perform load test script, add caching and optimize queries. | DevOps | Monitoring |
| R7 | Budget for phase B at risk of insufficiency if many changes incurred. | Giang (PM) | Low | Medium | Low | Medium | High | 12 | Control scope tightly, negotiate deadline instead of adding too many features. | PM | Open |
| R8 | Security risk due to HTTPS config or password encryption not correct. | Nguyễn Quốc Hải | Low | Low | High | Medium | High | 13 | Enable HTTPS, use bcrypt to hash passwords, basic security testing. | QA Leader | Closed |
| R9 | Lack of technical documents (Technical Documentation) when handing over between dev and QA. | Nguyễn Quốc Hải | Medium | Medium | Medium | Low | Low | 10 | Add mandatory Documentation checklist before code merge. | QA Leader | Monitoring |
| R10 | Poor internal communication risk between UI/UX and backend groups. | Trần Hữu Đức | Medium | Low | Medium | Medium | Low | 10 | Organize short daily standup between 2 groups, continuous progress update. | PM | Monitoring |

  Transition Note: The following table continues from Risk ID in the previous assessment table and reflects revised risk status after mitigation actions were implemented.

TABLE 2 – Post-Mitigation Review & Monitoring

Present risks after handling and monitoring.

| ID | Revised Probability | Revised Impact - Scope | Revised Impact - Quality | Revised Impact - Schedule | Revised Impact - Cost | Revised Score | Actions | Comments |
|----|---------------------|------------------------|--------------------------|---------------------------|-----------------------|---------------|---------|----------|
| R1 | Medium | Medium | Medium | Medium | Low | 9 | Monitor error log after deploying patch. | Fixed before Sprint 2, no similar errors. |
| R2 | Low | Low | Low | Low | Low | 6 | Organize weekly UI review with frontend dev. | Standardized style, issue reduced significantly. |
| R3 | Medium | Low | Medium | Medium | Low | 8 | Assign additional test hours to free members, track coverage weekly. | Coverage now ~82%, continue monitoring to end sprint. |
| R4 | Medium | Medium | Medium | Medium | Medium | 12 | Set up Change Log form and clearly present in kick-off with stakeholder. | Still 1 new requirement awaiting impact assessment. |
| R5 | Low | Low | Medium | Low | Low | 6 | Periodic check with health-check script after each deploy. | Staging already identical, continue monitoring additional 1–2 sprints. |
| R6 | Low | Low | Medium | Medium | Medium | 9 | Run load test script before each important demo. | No incidents yet but still in monitoring area. |
| R7 | Low | Low | Low | Medium | Medium | 8 | Prepare weekly cost report for early alert. | Preparing to update Cost Baseline phase B. |
| R8 | Very Low | Low | Medium | Low | Medium | 7 | Rerun security test suite before each release. | Enabled HTTPS and hashed all user passwords. |
| R9 | Low | Low | Low | Low | Low | 5 | Check doc before code review. | Task doc rate increased from 50% → 90% after application. |
| R10 | Low | Low | Low | Low | Low | 5 | Track info from two groups daily via Notion. | Communication delay reduced significantly, no overlapping tasks. |

## PART III – ORGANIZATION & EVALUATION

Includes Kick-off Minutes, Retrospective and Appendix.

6. Kick-off Meeting Minutes

Time: 05/11/2025

Format: Google Meet

Participants:

• TS. Lê Văn Tuấn (Sponsor)

• Đặng Ngọc Trường Giang (PM)

• Lê Hùng Chính (Quality Manager)

• Nguyễn Quốc Hải (Planner)

• Representatives: Development group, Marketing group, PetConnect

Objectives

• Kick off Phase B – Detailed planning and execution.

• Confirm roles, scope, and new phase progress.

• Agree on reporting mechanism, communication and change control.

Assignments

| Task | Responsible | Deadline | Note |
|------|-------------|----------|------|
| Complete system design (Phase 3) | Development group | 30/11/2025 | Based on Phase 2 requirements |
| Development & testing (Phase 4–5) | Dev Team + QA | 31/12/2025 | Proceed in parallel 2 App & Admin areas |
| Prepare marketing launch | Marketing | 15/01/2026 | Before Beta release |
| System deployment & evaluation | PetConnect + PM | 01/02/2026 | Ensure stability before launch |

Stakeholders' Questions

| Question | Asker | Answerer | Note |
|----------|-------|----------|------|
| Does the app support iOS too? | Sponsor | PM | Priority Android MVP, expand iOS after Phase 7 |
| How to verify reputable caregivers? | Sponsor | Quality Manager | Apply profile authentication & post-service rating |
| When will Marketing start? | Sponsor | Marketing Team | As soon as internal testing complete (Phase 5) |
| How to track weekly progress? | Sponsor | Planner | Via Notion board + email report |
| Does the system ensure payment security? | PetConnect | PM | Use MoMo/ZaloPay, HTTPS, data encryption |

7. Retrospective B

In Phase B, the PetPal group has completed the entire cost management plan, quality, risk, resources and communication as required by SE358. PMBOK forms are applied synchronously (Form 2.19–2.34), helping the group manage progress, costs and quality more effectively. The core functional system of the application (pet profile management, care booking, health check) is built and fully tested, achieving 95% compared to the scope proposed in Phase A.

Regarding difficulties, the group encountered obstacles in dividing workload and ensuring progress between Frontend – Backend. Coordination testing also took time due to differences in working environment and study schedule. However, the group overcame by setting up weekly progress tracking table, organizing periodic QA meetings, and updating quality checklist after each Sprint.

The lesson learned is to identify early QA/PM role responsible for quality, standardize cost and risk reporting process from the beginning to reduce pressure when compiling dossier. Tools like Notion, Google Sheets, and Figma prove clear effectiveness in remote management and coordination.

Contribution evaluation:

• Giang (PM): Manage progress, compile reports, control quality.

• Chính (Frontend Lead): Develop UI/UX, test interface and integrate API.

• Hải (QA Leader): Design testing plan, error statistics, verify fix.

Improvement suggestions: in the next phase, the group needs to standardize review process, expand automated testing and improve user feedback through actual UAT.

8. Appendix

List of Representative AI Prompts

| STT | Prompt Content | Usage Purpose | AI Response Summary | Part Kept / Reason for Adjustment |
|-----|----------------|---------------|---------------------|-----------------------------------|
| 1 | “Please create an outline framework for the dossier submission at the end of Phase B – SE358 according to PMBOK standard, including 4 support plans + Risk Register + Retrospective.” | Design overall dossier structure, ensure full parts according to lecturer requirements. | AI created outline 3 main parts (Support – Risk – Organization & Evaluation) with 8 sub-items, with ✓ checklist. | Kept 100% structure because meets SE358 requirements exactly, only added Vietnamese titles. |
| 2 | “Write complete content for 1.5 Cost Baseline (Original budget) according to PMBOK and SE358.” | Build Cost Baseline part for Cost Management Plan. | AI provided illustrative budget table, reserve ratio, EVM formulas (CV, CPI, EAC). | Kept table and formulas, adjusted data to fit PetCareNow project. |
| 3 | “Draft detailed content for 2.3 Testing Plan of PetCareNow project.” | Create QA/QC plan, classify test and test indicators. | AI wrote testing plan with 8 parts: objective, scope, test type, completion criteria, schedule, defect log. | Kept structure and language, edited test scope correct to project WBS. |
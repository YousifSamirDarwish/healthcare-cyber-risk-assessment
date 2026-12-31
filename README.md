# Healthcare Cyber Risk Assessment

A desk-based cybersecurity risk assessment of a **fictional** 50-employee outpatient clinic. It covers an asset inventory, a scored risk register, controls mapped to ISO/IEC 27001:2022 Annex A and NIST CSF 2.0, and a 45-day remediation plan.

This was a five-person university team project (Cyber & Information Security, Fall 2026). I was the **risk scoring analyst**. See [Contributions](#contributions) for what I did and what my teammates did.

> All data is synthetic. No real organisation, patient record or live system was involved, and nothing was scanned or tested.

## Results

| Measure | Current state | After controls (projected) |
|---|---:|---:|
| High risks | 11 | 0 |
| Medium risks | 4 | 11 |
| Low risks | 1 | 5 |
| Total risk score | 912 | 450 |
| Highest single score | 80 | 48 |

The "after" column is a calculation, not a measured improvement. Every control is still at the planned stage. The rule behind it is described under [Remediation plan](#remediation-plan).

All 11 High risks have a Vulnerability rating of 4 or 5. The average Vulnerability rating is 3.81 and the average Threat rating is 3.19, so weak safeguards contribute more to the scores than threat likelihood does.

## Objective

1. Identify the clinic's important information assets and rate their confidentiality, integrity and availability needs.
2. Score and rank the main cyber risks with a repeatable method.
3. Select controls that suit a small clinic and map them to recognised frameworks.
4. Turn the controls into a phased plan with owners and measurable targets.

## Simulated environment

| Item | Assumed value |
|---|---|
| Organisation | Private multi-specialty outpatient clinic, one site |
| Staff | 50, including 3 IT staff; no dedicated security team |
| Systems | On-premises; one physical server hosting four virtual machines, a backup NAS and 25 staff PCs |
| Network | Flat LAN with no segmentation, one shared internet connection |
| Main weaknesses | No MFA, weak password policy, irregular patching, no formal awareness training, no documented incident response plan, irregular restore testing |

![Current-state logical network architecture of the fictional clinic](diagram/clinic_architecture.png)

The full clinic profile, 15 assumptions and 14-item security baseline are in [scope_and_assumptions.xlsx](analysis/scope_and_assumptions.xlsx).

## Scope

**In scope:** endpoints and servers, clinic applications, the local network and Wi-Fi, accounts and permissions, synthetic records, physical access, staff, backups, CIA assessment, risk ranking and control recommendations.

**Out of scope:** real organisations or patient data, penetration testing, vulnerability scanning, phishing simulations, implementing the controls, certification audits, medical-device safety, cloud infrastructure and financial risk quantification.

## Risk assessment method

The method uses ISO/IEC 27005 and NIST SP 800-30 as guidance. The rating scale and level thresholds were defined by the team; neither standard prescribes them.

### CIA scoring

Each of the 15 assets is rated from 1 (negligible) to 5 (severe) for confidentiality, integrity and availability. The highest of the three becomes the impact:

```text
Impact = MAX(C, I, A)
```

Taking the maximum keeps one severe consequence from being averaged away. For example, the EHR database is rated C = 5, I = 4, A = 5, so its impact is 5. Ten of the 15 assets have an impact of 5.

### Risk scoring

Threat (T) and Vulnerability (V) are also rated from 1 to 5, each with a written justification:

```text
Risk score = T × V × Impact
```

| Level | Score |
|---|---|
| Low | 1–24 |
| Medium | 25–59 |
| High | 60–125 |

## Risk register

[risk_register.xlsx](analysis/risk_register.xlsx) holds the rubric, 16 scored risks, the TC-05 recalculation sheet and a heat map. A row is scored only when all required fields are present and valid. The five highest risks are:

| Risk | Scenario | T | V | Impact | Score |
|---|---|---:|---:|---:|---:|
| R-08 | A phishing message leads to mailbox takeover | 4 | 5 | 4 | 80 |
| R-06 | An infected device disrupts other services on the flat LAN | 3 | 5 | 5 | 75 |
| R-11 | Someone takes over a privileged administrator account | 3 | 5 | 5 | 75 |
| R-05 | Stolen credentials are used to change bookings on the portal | 4 | 4 | 4 | 64 |
| R-10 | An impersonator persuades staff to disclose data | 4 | 4 | 4 | 64 |

<img src="docs/images/heat-map.png" alt="Heat map showing the number of risks in each Vulnerability and Impact cell" width="480">

## Selected controls and framework mapping

The 10 recommended controls cover all 16 risks. The table is condensed from [control_map.xlsx](analysis/control_map.xlsx), which also gives the CSF categories and what each control means for the clinic.

| ID | Control | Risks covered | ISO/IEC 27001:2022 Annex A | NIST CSF 2.0 function |
|---|---|---:|---|---|
| C-01 | Role-based access control and access reviews | 4 | A.5.15, A.5.18, A.8.2 | Protect |
| C-02 | Multi-factor authentication and password policy | 3 | A.5.17, A.8.5 | Protect |
| C-03 | Backup with regular restore testing | 2 | A.8.13 | Protect / Recover |
| C-04 | Patch management routine | 2 | A.8.8 | Protect |
| C-05 | Security awareness training | 6 | A.6.3 | Protect |
| C-06 | Network segmentation | 2 | A.8.22 | Protect |
| C-07 | Central logging and monitoring with alerts | 8 | A.8.15, A.8.16 | Detect |
| C-08 | Incident response and recovery plan | 3 | A.5.24, A.5.26 | Respond / Recover |
| C-09 | Registration and records-handling procedures | 3 | A.5.37, A.7.7 | Govern |
| C-10 | UPS maintenance and runtime test | 1 | A.7.11 | Protect |

Some risks are covered by more than one control, so the counts overlap. This is a mapping of recommendations to framework references. It is not a compliance audit or evidence of certification, and no control is mapped to the CSF Identify function.

## Remediation plan

[remediation_plan.xlsx](analysis/remediation_plan.xlsx) contains 10 actions, each with a clinic-role owner, an approver and a KPI:

- **Days 1–15:** MFA and password rules, backup restore test, UPS runtime test
- **Days 16–30:** access review, patch schedule, central logging, records-handling procedures
- **Days 31–45:** awareness training, network zones, incident response plan

The projected scores keep Threat and Impact fixed and lower Vulnerability by one level per mapped control, by two levels at most and never below 1.

![Risk score of each risk before controls and projected after controls](docs/images/before-after.png)

## Validation

| Test | What was checked | Result |
|---|---|---|
| TC-01 | All 15 assets appear in the register and all 16 risks are scored | Pass |
| TC-02 | A row with missing data shows `INCOMPLETE` and gets no score | Pass |
| TC-03 | Every asset is labelled as synthetic data | Pass |
| TC-04 | No High risk remains after controls | Pass (projected) |
| TC-05 | Hand recalculation of R-08, R-02 and R-16 matches the workbook (80, 36, 20) | Pass |

What these tests do and do not show:

- A second team member independently recalculated the three TC-05 risks. I reviewed the other 13 myself, and the register marks them "Self-reviewed".
- TC-02 was first run in Excel for the web, shown in the two screenshots. The extra TC-02 and TC-04 checks from 21 December 2026 ran in a workbook formula engine, not in the Excel interface.
- The tests check calculations, completeness and labelling. They do not test whether the controls work.

Procedures and results are in [validation_cases.xlsx](validation/validation_cases.xlsx), with supporting files in [validation/evidence](validation/evidence).

## Contributions

### My work: Yousif Samir Darwish, risk scoring analyst

- Built the 1–5 rating rubric and the T × V × Impact risk register covering 16 risks.
- Chose the multiplication formula, the `MAX(C, I, A)` impact rule and the Low / Medium / High thresholds.
- Ran TC-01 (register completeness) and the manual recalculation for TC-05.
- Reviewed the 13 risks that were not independently recalculated.

### Team work

| Role | Main deliverables |
|---|---|
| Scope and architecture | Scope and assumptions workbook, network diagram, report integration; TC-03 and the independent TC-05 review |
| Asset inventory analyst | Asset inventory, CIA ratings and asset owners; TC-02 |
| Controls analyst | Control map to Annex A and NIST CSF 2.0; TC-04 |
| Team leader, validation | Test cases, remediation plan, heat map, hash log |

The CIA ratings used in the risk register come from the asset inventory. The heat map is a sheet in the risk register workbook, but the team recorded it as the team leader's deliverable. The report and presentation are shared work.

Teammates are listed by role.

### AI use

The team's disclosure, from Appendix A of the report: Claude helped populate, organise and format the Excel files, and ChatGPT helped revise wording and translate Arabic drafts into English. The data, risk scores, formulas and analysis decisions were determined by the team.

## Repository structure

```text
healthcare-cyber-risk-assessment/
├── analysis/
│   ├── scope_and_assumptions.xlsx   Clinic profile, scope, assumptions, baseline
│   ├── asset_inventory.xlsx         15 assets with owners and CIA ratings
│   ├── risk_register.xlsx           Rubric, 16 risks, TC-05 sheet, heat map
│   ├── control_map.xlsx             10 controls, framework mapping, coverage
│   └── remediation_plan.xlsx        Projected residual risk and 45-day plan
├── validation/
│   ├── validation_cases.xlsx        TC-01 to TC-05
│   ├── TC-05_reviewer_sheet.xlsx    Independent recalculation
│   └── evidence/                    Screenshots and formula-check logs
├── diagram/                         Network diagram (PNG and draw.io source)
├── docs/
│   ├── final-report-public.pdf      Final report, publication copy
│   ├── presentation-public.pptx     Slides, publication copy
│   └── images/                      Report charts used in this README
└── SHA256SUMS                       Checksums of the files above
```

Open the workbooks in Microsoft 365 Excel; the TC-05 sheet uses `XLOOKUP`. The diagram source opens in [diagrams.net](https://app.diagrams.net/). To check file integrity, run `sha256sum -c SHA256SUMS` from the repository root.

## Limitations

- The clinic is fictional, and the 1–5 ratings are the team's estimates rather than measurements.
- No control has been implemented, so the projected scores do not prove that risk was reduced.
- Only 3 of the 16 risks were independently recalculated.
- The network diagram shows the internal network only. The booking portal, e-mail service and paper files are assessed but not drawn.
- Costs and specific products were not assessed.

## About this publication copy

The analysis, scores and formulas are the same as in the submitted version. For privacy, teammates' names were replaced with roles, and student IDs, the contribution ledger, university branding, grading details and viva preparation were removed. Account initials were masked in two screenshots, and speaker notes were removed from the slides. In the report, control names in Table 3 are worded slightly differently from the control map; this README follows the control map.

## References

- ISO/IEC 27001:2022, Information security management systems: Requirements
- ISO/IEC 27005:2022, Guidance on managing information security risks
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) (NIST CSWP 29)
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final), Guide for Conducting Risk Assessments

The complete reference list is in section 10 of the [report](docs/final-report-public.pdf).

## Rights

This is shared student work, and no open-source licence is granted. Please ask before reusing the material.

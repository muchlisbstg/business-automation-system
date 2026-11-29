# Project Governance Register — Business Automation System

**Record ID:** PGR-BUSINESS-AUTOMATION-SYSTEM-001  
**Repository:** muchlisbstg/business-automation-system  
**Baseline:** main at branch creation; this register is a proposal pending review.  
**Last prepared:** 2026-11-29  
**Status:** Draft — not a contract, legal opinion, Sharia certification, project approval or delivery commitment.

## 1. Proyek

| Field | Value | Evidence / owner |
|---|---|---|
| Nama proyek | Business Automation System | Repository scope; confirm with project sponsor |
| Ruang lingkup | Export-operations business-process automation architecture and reference implementation | README / existing project documentation |
| Klien | **TBD — belum ada bukti klien/kontrak yang terverifikasi** | Client legal name, registration, authorized representative and engagement evidence required |
| Tanggal mulai | **TBD** | Set from approved kickoff / notice-to-proceed; do not infer from repository creation or commit dates |
| Target selesai | **TBD** | Set after scope, dependencies, capacity and acceptance criteria are approved |
| Nilai kontrak | **TBD** | Currency, tax treatment, pricing basis, payment schedule and signed contract required |
| Project sponsor | TBD | Named accountable person required |
| Project manager | TBD | Named accountable person required |
| Delivery status | Discovery / planning — verify actual implementation separately | Evidence: issue, PR, CI, release and acceptance records |

**Commercial control:** No client, dates, contract value, invoice, receivable or revenue is asserted by this register. Record amendments with approval and an auditable history.

## 2. Syariah — Skrining

**Initial scope-specific screen:** Screen transaction-by-transaction: goods and HS classification; counterparty and end-use; ownership/title; contract and agency/commission structures; financing, insurance, fees, late-payment clauses, and settlement. Require qualified Sharia reviewer approval; no certification claimed.

| Screening domain | Required check | Status | Evidence / reviewer |
|---|---|---|---|
| Objek / goods / service | Halal object, lawful purpose, specification, end-use and prohibited components | Pending | SKU/BOM/service specification; qualified reviewer |
| Akad and contract | Identify actual akad and rights/obligations; assess gharar, riba, maysir, unjustified penalty and ownership/risk transfer | Pending | Draft and signed contract; Sharia reviewer |
| Parties and counterparties | Identity, authority, sanctions and prohibited-use screening | Pending | KYC/KYB and screening evidence; Compliance |
| Pricing and payment | Transparent price, currency, fees, payment sequence, late-payment treatment and reconciliation | Pending | Approved commercial schedule; Finance + Sharia reviewer |
| Supply chain and operations | Traceability, segregation, contamination, supplier and logistics controls as relevant | Pending | Supplier and operational evidence |
| Governance | Independent qualified Sharia review; conflicts and approval trail | Not approved | Named reviewer and signed decision required |

**Gate:** PENDING_REVIEW. No APPROVED status, halal claim, certification, real-money transaction or financial release may be inferred from this screening template. Record reviewer, decision, rationale, evidence, date, applicable standard and conditions before approval.

## 3. Milestone

| ID | Milestone | Target date | Owner | Status | Acceptance criteria |
|---|---|---|---|---|---|
| M1 | Confirm business scope and accountable client sponsor | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |
| M2 | Baseline existing services, workflows, data and controls | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |
| M3 | Approve target architecture, legal and Sharia control requirements | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |
| M4 | Implement prioritized workflows with authorization and audit evidence | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |
| M5 | Execute security, data, integration and business acceptance tests | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |
| M6 | Release-readiness review and operational handover | TBD | TBD | Proposed / Not started | Acceptance evidence and named approver required |

Dates and owners remain TBD until an authorized project plan is approved. A milestone is complete only when its evidence and acceptance are recorded.

## 4. Risiko

| ID | Risk statement | Probability | Impact / severity | Status | Required treatment |
|---|---|---|---|---|---|
| R1 | Architecture documented but runtime implementation incomplete | TBD | TBD | Open | Assign risk owner; define controls, trigger and residual risk |
| R2 | Workflow automation bypasses trusted authorization | TBD | TBD | Open | Assign risk owner; define controls, trigger and residual risk |
| R3 | Regulatory or Sharia decisions rely on stale or incomplete evidence | TBD | TBD | Open | Assign risk owner; define controls, trigger and residual risk |
| R4 | External provider failure causes duplicate or uncertain settlement | TBD | TBD | Open | Assign risk owner; define controls, trigger and residual risk |

Use a documented scoring scale (1–5 probability × 1–5 impact), assign a named risk owner, record inherent and residual score, mitigation due date, trigger/contingency and accepted-by authority. The TBD entries are unassessed, not low risk.

## 5. Governance and change control

- Maintain one project register per repository and link it to the authoritative contract, issue, milestone, evidence and decision records.
- Do not copy client personal data, bank details, secrets, credentials or sensitive contract attachments into public repositories.
- Require Legal, Compliance and qualified Sharia review before contract execution or regulated/financial activity.
- Separate proposal, implementation, test evidence, independent review and approval statuses.
- No production deployment, real-money transaction, migration, merge to main, or external commitment is authorized by this register.
- Changes to client, dates, value, scope, akad, milestone baseline or risk acceptance require a recorded approver and change history.

## 6. Completion checklist

- [ ] Client identity and authorized representative verified
- [ ] Start date and target completion date approved
- [ ] Contract value, currency, tax and payment schedule supported by signed commercial document
- [ ] Scope and deliverables baselined
- [ ] Sharia screening completed by qualified reviewer
- [ ] Milestones, owners, target dates and acceptance evidence approved
- [ ] Risks scored, owners assigned and mitigations funded/scheduled
- [ ] Legal/compliance approvals and evidence linked
- [ ] Project sponsor accepts baseline

**Current completeness:** Template established; project-specific commercial fields and approvals remain TBD.
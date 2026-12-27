# Interview preparation · Northstar Paper

Each React and TypeScript analyst workspace reads either a synthetic build snapshot or a local FastAPI report backed by SQLite. Scenario edits live in memory. Only the full-stack Registers persist changes. Each export captures a selected case and session history. These are single-user teaching tools. Never load sensitive information.

Open a bundled index.html offline. For the local version follow the application README with Python 3.12 and Node 24. Install requirements in a virtual environment, run npm ci and npm run build, then python -m pytest -q. Install Chromium with python -m playwright install chromium and run capture.py, verify_demo.py and scenario_test.py using Python. Keep the service on loopback.

AI-assisted development included code, interface design, synthetic scenarios, documentation and tests. Northstar Paper is fictional. The work illustrates analyst reasoning without implying customer work, certification or an assurance opinion.

## 1. Enterprise risk committee

**Interviewer** — Should Procurement accept the supplier exposure after the transfer review?

**Suggested answer** — Separate the acceptance decision from the action ticket. A closed task proves work was recorded. Retest the safeguard, challenge the remaining likelihood and confirm that the owner still has authority under the current appetite.

**Demonstrate** — Select risk 1. Move residual likelihood from 4 to 2 and try to accept. Lower it to 1, enter an accountable owner and rationale, then accept. Close the action. Check the linked evidence and retest. Set appetite to 4 and verify that acceptance requires review.

**Calculation and decision rule** — Inherent likelihood Ã— impact is 20. Remaining likelihood Ã— unchanged impact gives 10 then 5. Above 9 exceeds delegated authority. Above the default ceiling of 13 escalates to executives. The initial ceiling is appetite plus four capped at 25. Each matrix counts risks exactly once. Low is 1â€“7, moderate 8â€“14 and high 15â€“25. The owner department determines policy. Treatment, remediation closure and test outcomes never zero a risk.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — Acceptance is a simulated decision. Scores are ordinal. Control associations use synthetic department and threat relationships. A listed control only suggests evidence to investigate. No eliminated-risk status is inferred.

[NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) Â· [ISO 27001](https://www.iso.org/standard/27001) Â· [ISO 27002 identifier preview](https://cdn.standards.iteh.ai/samples/75652/f9b90f856c0d4c3dbef74cf67374d1c5/ISO-IEC-27002-2022.pdf) Â· [AICPA criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022)

## 2. Supplier assurance and concentration

**Interviewer** — Can a payroll supplier renew while its hosting provider is disrupted and its deletion obligations are unconfirmed?

**Suggested answer** — Request a current assurance package and a contractual exit plan. Even a supplier that passes individual checks can contribute to a shared outage. Ask whether the fallback uses the same provider.

**Demonstrate** — Inspect Aster Ledger. Simulate a Cirrus outage and compare the 13 affected suppliers to the critical subset. Restore normal service. Try approving the renewal before confirming exit deletion, MFA and backup testing. Add a fictional attestation reference, reassess for a year and compare the new score to the original. Record the rationale before approval.

**Calculation and decision rule** — The exercise date is 31 December 2026. Latest eligible evidence expires after 365 days. No, missing and unknown responses receive no credit. Standard, important and critical contribute 20/40/60, and public, internal and restricted data contribute 10/25/40. Deduct 15 per affirmative current safeguard and 5 per affirmative clause. Apply a zero floor then add 10 for lateness and 20 for disruption with a ceiling of 100. High starts at 60. Approval needs current evidence, current review, all three clauses, no active outage and a score under 60. Acceptance may waive review lateness or clauses but cannot waive missing evidence, high exposure or outage.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — Dependency share counts supplier records equally. A hosting relationship is a proxy for fourth-party exposure. A typed attestation simulates verification. The V2 register uses its own additive score.

[NIST supply chain risk management](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final)

## 3. SOC 2 readiness workpapers

**Interviewer** — Why does an operating exception still matter after a successful retest?

**Suggested answer** — Keep the original exception and the remediation date. One failed sample is a reason to investigate population impact, frequency and compensating controls. A successful retest does not rewrite the observation period.

**Demonstrate** — Open control 2. Compare Type I with Type II. Request and accept a revised evidence reference. Record remediation and attempt 21 exceptions in a sample of 20. Correct the sample, record a clean result and resolve separately. Compare the original two exceptions with the current conclusion.

**Calculation and decision rule** — Sixty assessment scenarios and four supplemental walkthroughs cover nine illustrative references. Design is assumed suitable on the original fixtures until reviewed. Type I is an as-of design exercise. Type II adds the latest in-period operating test. Both require accepted evidence current on 30 June 2026 and no open exception. The observation window starts 1 July 2025. Readiness uses the selected scope. All failed samples include historical failures even if a later test passes. Latest-failure and exception metrics count distinct affected controls across the full population.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — Sample selection and test observations are reviewer inputs. This lab does not draw a statistically representative population or issue an independent SOC report. A request reference is a simulated artifact identifier.

[AICPA Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) Â· [SOC 2 identifier examples in Microsoftâ€™s implementation catalog](https://learn.microsoft.com/en-us/azure/governance/policy/samples/soc-2)

## 4. Evidence research desk

**Interviewer** — Which payroll retention term can an auditor rely on when approved sources disagree?

**Suggested answer** — Quote both terms and route the discrepancy to the document owners. Check effective dates, precedence and scope. A high lexical score measures matching text, not authority or factual accuracy.

**Demonstrate** — Search payroll encryption and inspect the cited passage. Ask for payroll log retention and compare the two terms. Move freshness to 2031, then back to 2026. Escalate the conflict and export the memo.

**Calculation and decision rule** — After stopword removal every distinct query term must occur in one eligible passage. Sum rarity weights multiplied by 1 + log term frequency and divide by the square root of 5 plus passage length. Return at most five hits. Fixed evaluation queries outside the corpus check six first-ranked citations and five refusals. Dates and contradiction are separate checks.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — English lexical retrieval over ten seed records and 102 structured illustrations. No LLM, semantic inference or OCR. Conflict detection uses curated policy families. Simple instruction filters are incomplete. Approval is simulated. In local Registers import trusted synthetic text, Markdown or a text PDF up to 500 KB, ten pages and 6,000 characters. Parser limits cannot guarantee safety for hostile files. The evaluation is small and author-designed.

[NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) provides governance context. The retrieval algorithm is original.

## 5. Access certification

**Interviewer** — Can a finance manager certify a payment maker who can approve the same payment?

**Suggested answer** — Remove approval from the maker and recheck group inheritance before signing off. Review dormant and privileged accounts separately. A single account may trigger both tests.

**Demonstrate** — Attempt to certify Avery. Revoke Checker with a reason, then certify Maker. Filter by incompatible pairs and inspect directory scope. Move Avery to Reader, simulate an exit and onboard again.

**Calculation and decision rule** — Count enabled identities with at least one exposure once. Dormant begins at 90 idle days. A grant outside its role team is excessive. Disabled accounts retain assigned-role visibility. Privilege alone calls for manager review. Other flags block certification. Revocation changes entitlement membership and recomputes the flags. Only the last disposition counts toward certified totals.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — AD.json and Entra.json are imported build fixtures keyed to seed IDs, not directory connectors. Additional business grants illustrate conflicts. A joiner reactivates a disabled record. The workspace simulates manager review. Registers retain campaign-level grant records independently.

[NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) PR.AA-05 covers permissions management including least privilege and separation of duties.

## 6. Cloud maintenance planner

**Interviewer** — Does closing the public route resolve the billing-store vulnerability?

**Suggested answer** — The component remains vulnerable. Recheck routing and compensating controls, schedule the patch against the agreed deadline, and require version evidence before resolving the ticket.

**Demonstrate** — Inspect billing-store and record the 85 priority. Stage check 1. Verify that staging alone has no effect. Rescan, observe priority 75, then stage patch 6 and rescan again. Export the posture review and inspect the remaining configuration failures.

**Calculation and decision rule** — Round 8 times the supplied CVSS v3.1 base score, then add 10 each for public access and business criticality. Zero resolved work. Maintenance caps at 7 days from discovery for 80+, 30 for 60â€“79 and 90 otherwise, bounded by the original due date. Age uses 31 December 2026. A cap change is a simulation and requires owner review. Passing percentage counts all passing settings divided by 26 times inventory size.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — Synthetic cloud â†’ service â†’ resource hierarchy. Providers and 23 boolean checks supplement three register fields. The policy assumes all safeguards apply. No vendor APIs, real scans, CVSS vector calculation or automated enforcement. A rescan assumes selected fixes worked.

[FIRST CVSS v3.1 Â§5](https://www.first.org/cvss/v3.1/specification-document) Â· [CIS Controls](https://www.cisecurity.org/controls/cis-controls-list) Â· [NIST CSF 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf). Thematic references only, not provider benchmarks.

## 7. Incident command

**Interviewer** — What justifies escalation when an unexpected account and a logging interruption coincide?

**Suggested answer** — Verify whether an authorized change explains the activity. Preserve the timestamps, ticket reference and telemetry before any simulated containment. Recovery needs business confirmation and restored visibility.

**Demonstrate** — On FIN-07 inspect the three telemetry sources. Challenge premature closure. Record the authorization check, escalate and preserve an evidence reference. Note impact, removal, recovery validation and a follow-up owner before closure. Compare with a known exercise signal.

**Calculation and decision rule** — The 1,000 original batches and 24 boundary examples are replayed in timestamp order. One batch matches when count meets an enabled threshold. The highest matching priority sets initial severity (90 critical, 70 major). Correlate within 15 minutes on the same asset. The independent replay starts with fresh decisions and retains them on rewind. The register preserves original triage.

**Implementation** — Trace the seed records in domain.py through ui.tsx to workspace.tsx. Compare the exported fields in case-report.json with the actions in scenario_test.py.

**Limitations to volunteer** — Rules do not establish cause or attribute intent. Identity and endpoint labels on seed events are illustrative. Supplemental thresholds are local policy. Evidence records are in-memory copies without chain-of-custody guarantees. No command execution, real containment or enforcement.

MITRE Enterprise ATT&CK technique versions checked individually â€” [T1110 v2.8](https://attack.mitre.org/techniques/T1110/), [T1136 v2.6](https://attack.mitre.org/techniques/T1136/) and [T1685.001 v1.0](https://attack.mitre.org/techniques/T1685/001/). [Version history](https://attack.mitre.org/resources/versions/). References indicate investigative hypotheses only.

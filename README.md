# ElaaHafiz-GRC · Cybersecurity portfolio

Seven investigations in governance, technology risk and defensive operations. Each starts with a business decision and ends with a reviewable record.

**[Explore the interactive portfolio](https://elaahafiz-grc.github.io/ElaaHafiz-GRC/)** · [Interview guide](INTERVIEW.md) · [Downloadable site source](docs/)

Open docs/index.html after downloading the portfolio. Public simulations are session-based. The evidence lab uses local lexical ranking with citations and abstention. It does not generate answers.

## Enterprise risk committee

Should Procurement accept the supplier exposure after the transfer review?

[Live demo](https://elaahafiz-grc.github.io/enterprise-grc-risk-management/) · [Repository](https://github.com/ElaaHafiz-GRC/enterprise-grc-risk-management) · [Sample report](docs/enterprise-risk/case-report.pdf) · [Mobile](docs/enterprise-risk/mobile.png)

![Enterprise risk committee screenshot](docs/enterprise-risk/dashboard.png)

Select risk 1. Move residual likelihood from 4 to 2 and try to accept. Lower it to 1, enter an accountable owner and rationale, then accept. Close the action. Check the linked evidence and retest. Set appetite to 4 and verify that acceptance requires review.

Skills demonstrated include appetite policy, control challenge, residual simulation, acceptance authority, escalation and retesting.

## Supplier assurance and concentration

Can a payroll supplier renew while its hosting provider is disrupted and its deletion obligations are unconfirmed?

[Live demo](https://elaahafiz-grc.github.io/third-party-risk-management/) · [Repository](https://github.com/ElaaHafiz-GRC/third-party-risk-management) · [Sample report](docs/vendor-risk/case-report.pdf) · [Mobile](docs/vendor-risk/mobile.png)

![Supplier assurance and concentration screenshot](docs/vendor-risk/dashboard.png)

Inspect Aster Ledger. Simulate a Cirrus outage and compare the 13 affected suppliers to the critical subset. Restore normal service. Try approving the renewal before confirming exit deletion, MFA and backup testing. Add a fictional attestation reference, reassess for a year and compare the new score to the original. Record the rationale before approval.

Skills demonstrated include procurement, fourth-party concentration, criticality, due diligence, contractual risk and reassessment.

## SOC 2 readiness workpapers

Why does an operating exception still matter after a successful retest?

[Live demo](https://elaahafiz-grc.github.io/soc2-readiness/) · [Repository](https://github.com/ElaaHafiz-GRC/soc2-readiness) · [Sample report](docs/soc2-readiness/case-report.pdf) · [Mobile](docs/soc2-readiness/mobile.png)

![SOC 2 readiness workpapers screenshot](docs/soc2-readiness/dashboard.png)

Open control 2. Compare Type I with Type II. Request and accept a revised evidence reference. Record remediation and attempt 21 exceptions in a sample of 20. Correct the sample, record a clean result and resolve separately. Compare the original two exceptions with the current conclusion.

Skills demonstrated include scope, walkthroughs, design assessment, evidence requests, operating tests, exception resolution.

## Evidence research desk

Which payroll retention term can an auditor rely on when approved sources disagree?

[Live demo](https://elaahafiz-grc.github.io/ai-grc-evidence-copilot/) · [Repository](https://github.com/ElaaHafiz-GRC/ai-grc-evidence-copilot) · [Sample report](docs/evidence-copilot/case-report.pdf) · [Mobile](docs/evidence-copilot/mobile.png)

![Evidence research desk screenshot](docs/evidence-copilot/dashboard.png)

Search payroll encryption and inspect the cited passage. Ask for payroll log retention and compare the two terms. Move freshness to 2031, then back to 2026. Escalate the conflict and export the memo.

Skills demonstrated include evidence triage, passage ranking, provenance, abstention and policy escalation.

## Access certification

Can a finance manager certify a payment maker who can approve the same payment?

[Live demo](https://elaahafiz-grc.github.io/identity-access-governance/) · [Repository](https://github.com/ElaaHafiz-GRC/identity-access-governance) · [Sample report](docs/identity-governance/case-report.pdf) · [Mobile](docs/identity-governance/mobile.png)

![Access certification screenshot](docs/identity-governance/dashboard.png)

Attempt to certify Avery. Revoke Checker with a reason, then certify Maker. Filter by incompatible pairs and inspect directory scope. Move Avery to Reader, simulate an exit and onboard again.

Skills demonstrated include entitlement review, segregation of duties, directory reconciliation, lifecycle decisions.

## Cloud maintenance planner

Does closing the public route resolve the billing-store vulnerability?

[Live demo](https://elaahafiz-grc.github.io/cloud-security-posture/) · [Repository](https://github.com/ElaaHafiz-GRC/cloud-security-posture) · [Sample report](docs/cloud-posture/case-report.pdf) · [Mobile](docs/cloud-posture/mobile.png)

![Cloud maintenance planner screenshot](docs/cloud-posture/dashboard.png)

Inspect billing-store and record the 85 priority. Stage check 1. Verify that staging alone has no effect. Rescan, observe priority 75, then stage patch 6 and rescan again. Export the posture review and inspect the remaining configuration failures.

Skills demonstrated include cloud configuration review, business prioritization, SLA management and retest.

## Incident command

What justifies escalation when an unexpected account and a logging interruption coincide?

[Live demo](https://elaahafiz-grc.github.io/cyber-defense-incident-response/) · [Repository](https://github.com/ElaaHafiz-GRC/cyber-defense-incident-response) · [Sample report](docs/incident-response/case-report.pdf) · [Mobile](docs/incident-response/mobile.png)

![Incident command screenshot](docs/incident-response/dashboard.png)

On FIN-07 inspect the three telemetry sources. Challenge premature closure. Record the authorization check, escalate and preserve an evidence reference. Note impact, removal, recovery validation and a follow-up owner before closure. Compare with a known exercise signal.

Skills demonstrated include defensive threshold monitoring, timeline correlation, evidence handling, incident disposition and recovery.

## Architecture and reproduction

Each React and TypeScript analyst workspace reads either a synthetic build snapshot or a local FastAPI report backed by SQLite. Scenario edits live in memory. Only the full-stack Registers persist changes. Each export captures a selected case and session history. These are single-user teaching tools. Never load sensitive information.

Open a bundled index.html offline. For the local version follow the application README with Python 3.12 and Node 24. Install requirements in a virtual environment, run npm ci and npm run build, then python -m pytest -q. Install Chromium with python -m playwright install chromium and run capture.py, verify_demo.py and scenario_test.py using Python. Keep the service on loopback.

AI-assisted development included code, interface design, synthetic scenarios, documentation and tests. Northstar Paper is fictional. The work illustrates analyst reasoning without implying customer work, certification or an assurance opinion.

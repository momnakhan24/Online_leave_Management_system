# Risk Register

Scoring: Likelihood (L) 1-5 x Impact (I) 1-5 = Score.
Levels: Low 1-5, Medium 6-11, High 12-19, Critical 20-25.
Higher level means more techniques and deeper coverage (see Approach column).
Evidence: D = defect already logged, T = confirmed by running the app, S = from source review. The Residual risk table at the end records the state after testing (29 November 2026).

## Product risks

| ID | Risk | L | I | Score | Level | Approach (technique and depth) | Evidence / links |
|----|------|---|---|-------|-------|--------------------------------|------------------|
| PR1 | Leave balance becomes wrong: deduction is clamped at 0 instead of refusing, approval paths may differ, or a partial failure may commit/double-apply a deduction | 4 | 5 | 20 | Critical | Unit: full MCC and MC/DC on the balance rule. API: BVA on duration vs balance. Read back the balance after every success and rejection. Controlled failure/retry test and atomic transaction for multi-record transitions. Mutation testing on this module. | DEF-002, DEF-007, DEF-016, T, S |
| PR2 | Invalid dates accepted (end before start, very long ranges) | 5 | 4 | 20 | Critical | BVA with 3 points on every date limit, EP on date groups. Unit and API levels. | DEF-001, DEF-002, T |
| PR4 | Overlap rule can be bypassed (checks only the new start date, and only Pending applications) | 4 | 4 | 16 | High | Decision table of all condition combinations, MC/DC, API test with repeated requests. | S, FR3, BR2 |
| PR6 | State-changing actions work on GET (approve, cancel), so a link can change data (CSRF-style risk) | 4 | 4 | 16 | High | Security checks in Playwright and API tests. ZAP passive scan. Source review of method checks. | T (approve), S (cancel) |
| PR8 | Insecure configuration: DEBUG on, secret key committed, old dependencies | 4 | 4 | 16 | High | pip-audit, ZAP passive scan, settings review. | S |
| PR7 | Application rejected with an empty reason | 5 | 3 | 15 | High | Decision table (reason present or blank), EP, unit and API tests. | DEF-004, BR4 |
| PR5 | A normal employee performs admin actions or sees other users' data | 3 | 5 | 15 | High | Access matrix, Playwright role checks (one allowed and one denied per action), API tests with the wrong role. | FR5, FR6 |
| PR3 | Unexpected input causes a server error (500) instead of a clear message | 4 | 3 | 12 | High | EP with one invalid value per test, API negative tests, error handling review. | DEF-003, T |
| PR9 | Screens are hard to use with a keyboard or screen reader | 3 | 3 | 9 | Medium | Lighthouse and axe-core on both key screens, one keyboard navigation test. | Tested, see docs/ACCESSIBILITY_REPORT.md. Keyboard test U1 passed (focus order and Enter submit). Lighthouse accessibility before the fix: 85 to 97. axe found three issue types: contrast, no main landmark, no h1. Apply screen fixed: axe 13 elements to 0, Lighthouse 90 to 100 (evidence 47 to 50). Remaining findings on the other screens are in the residual table. |

## Project risks

| ID | Risk | L | I | Score | Level | Mitigation |
|----|------|---|---|-------|-------|------------|
| PJ1 | Unstable internet interrupts pushes, installs and Docker downloads (seen during this project) | 4 | 3 | 12 | High | Commit locally often and push when the connection is stable. Download Docker images early. |
| PJ2 | Teammates are new to the tools or unavailable, so areas slip behind schedule | 3 | 4 | 12 | High | Weekly progress report. Each member owns one area from the start. Shared documents are started early. |

## Residual risk after testing (29 November 2026)

Residual level is the level of the risk that remains after our testing, judged from the open defects. "Original" is the level in the tables above.

| ID | Original | What testing showed | Open defects | Residual | Reason |
|----|----------|---------------------|--------------|----------|--------|
| PR1 | Critical | Failed approval no longer leaves a deducted balance and a retry deducts once (DEF-016, fixed and verified). Approval in the Django admin still does not deduct the balance. A leave longer than the balance is accepted. | DEF-002, DEF-007 | High | The main approval path is now safe, but one approval path and the over-balance rule are still wrong. |
| PR2 | Critical | EP and 3-point BVA show an end date before the start date and a leave longer than the balance are accepted. | DEF-001, DEF-002 | High | Both are confirmed and unfixed. |
| PR3 | High | Non-date input to /apply/ gives a 500 error. Registration 500 was fixed (DEF-006). The profile edit pages crash. | DEF-003, DEF-008 | Medium | Server errors remain on specific inputs and pages; no data is corrupted. |
| PR4 | High | Full decision table and MC/DC for the overlap rule pass for Pending leave. Approved leave and partial overlaps are not refused. | DEF-009 | High | The rule can still be bypassed in confirmed cases. |
| PR5 | High | Six automated access checks across the two roles all passed (evidence B01). No unauthorised access found. | none | Low | Controls verified by tests and source review. |
| PR6 | High | Approve and cancel change data on a plain GET request (confirmed). | DEF-005 | High | A link can change data. |
| PR7 | High | A rejection with an empty reason is accepted. | DEF-004 | High | Business rule BR4 is not enforced. |
| PR8 | High | SECRET_KEY committed and DEBUG on, no Content-Security-Policy, third-party assets without full integrity protection, server details disclosed. Dependency pins with known advisories were upgraded and re-audited clean (DEF-015). | DEF-010, DEF-012, DEF-013, DEF-014 | High | One Critical and two Major findings are open. |
| PR9 | Medium | Keyboard test passed. The apply screen was fixed (axe 0, Lighthouse 100). Other screens still have axe findings (balance 1, admin list 2, detail 2, login 3 rule types) and no screen-reader testing was done. | none logged as GitHub Issues; findings in docs/ACCESSIBILITY_REPORT.md | Medium | One screen is fixed and verified; the rest are known and low severity. |

Project risks PJ1 and PJ2 are assessed in the test completion report.

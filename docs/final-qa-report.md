# Final QA Test Report

**Project:** Scandium QA Fellowship 2026 Capstone: Autonomous Application Testing with Rova AI and API Testing with Scandium

**Applications tested:** ParaBank demo bank (web frontend) and ReqRes practice API. These are two separate, unrelated practice applications. ReqRes does not serve ParaBank.

**QA Engineer:** Zuliyat Giwa

**Testing dates:** 16 to 17 November 2026, with a follow-up ParaBank retest on 27 November 2026.

**Tools:** Rova AI for autonomous frontend testing, Scandium for API testing, and Google Chrome on Windows 11.

**Currency note:** amounts are in Naira (₦). ParaBank shows a dollar sign on screen, so direct on-screen quotes keep the "$" and the figures are unchanged.

## 1. Executive summary

Tested the ParaBank web application with Rova AI and the ReqRes API with Scandium, Rova AI covered 13 goal-driven scenarios on ParaBank (8 functional, 3 exploratory, and 2 end-to-end) across 16 runs. Scandium executed 21 API test cases against ReqRes plus a critical-regression suite.

On ParaBank , **13 defects** were recorded (tracked as PARA-001 to PARA-013), plus two further security observations that could not be captured as a single screenshot and so are kept in this report rather than the bug sheet. The serious problems are concentrated in authentication, authorization, money handling and an exposed admin page. On ReqRes, the three behaviours that differ from a strict REST contract are expected for a non-persistent practice API, so they were recorded as test-case observations, not defects.

The most important lesson of the project is that autonomous results cannot be trusted on their own. Rova AI marked the authentication-bypass login and a money-adding bill payment as "passed", and once contradicted its own step log. Manual verification caught all of this.

**Release assessment:** ParaBank is **not fit for release**. Four Critical defects (a login that grants access to other customers, a profile update that locks the account out, cross-customer data access, and a publicly reachable admin page) each independently block a release. ReqRes behaves to its documented purpose and is acceptable as a practice API.

## 2. Scope and approach

**In scope:** ParaBank registration, login, logout and session handling, Accounts Overview, Open New Account, Transfer Funds, Bill Pay, Find Transactions, Update Contact Info, Request Loan, the Customer Care and Customer Lookup forms, and the public Admin page; on ReqRes, the users, unknown, register and login endpoints covering retrieval, create, update, delete, authentication and error handling.

**Out of scope:** ParaBank SOAP and REST web services; ReqRes project, collection and app-user endpoints; and load, cross-browser, mobile and accessibility testing.

**Approach:** Rova AI was given goal-driven prompts that named the feature, the expected outcome and the conditions to probe, with no "find bugs" prompts. Its steps and findings were then reviewed, and every finding was reproduced in an isolated browser session before it was classified. For ReqRes, a Scandium collection was built using base_url and api_key variables, each case was run with assertions, and a critical-regression suite was run. Because ParaBank has no published requirements, expected results were judged against standard online-banking behaviour and the on-screen text, and that basis is stated per finding. Only throwaway test data was used, with no real personal or financial information.

## 3. ParaBank testing

**Coverage:** login and authentication, registration validation, transfers, bill pay, find transactions, update contact info, open account and loan, logout and session; exploratory testing of interrupted and repeated actions, cross-screen consistency and URL and field tampering; and two end-to-end journeys (account lifecycle and money movement). A follow-up exploratory retest on 27 November added the public admin page, the Customer Care form and the site navigation.

**Execution:** 16 runs across the 13 scenarios. Some were re-run after the shared demo reset, one Rova AI run crashed, and the Register page once showed Rova AI's cloud browser a Cloudflare challenge it could not pass. The affected cases were re-run or covered by manual testing.

**What Rova AI found and what was added:** Rova AI reported 6 distinct issues on login, transfers and bill pay. All 6 were confirmed, 4 more were found during manual verification (the profile-update lockout, the cross-customer data access, the generic error pages, and the slow loan request that ends in an internal error), and 3 more were found on the retest (the public admin page, the Customer Care validation gap, and the insecure off-site menu links). That gives 13 tracked defects.

**Rova AI reliability:** Rova AI passed the login scenario even though a wrong password opened another customer's account, passed the bill-pay scenario even though a negative amount credited the payer, contradicted its own step log on the transfer scenario, and once reported a truncated name as a successful save. None of these are application defects, but together they are the clearest evidence that an autonomous "pass" must be verified.

**Additional security observations (not in the bug sheet):** the Update Contact Info request carries the SSN, username and password as URL query-string parameters, where they can leak through history, logs and the Referer header; and the site places the session id in page URLs on a first visit. Both are real and reproducible, but they are network-level and source-level findings without a single clear screenshot, so they are documented here rather than in the screenshot-based bug sheet.

## 4. ReqRes API testing

**Coverage:** GET /users (list, single and delayed), GET /users/{id} for a missing user, GET /unknown and /unknown/{id}, POST /users, PUT and PATCH /users/{id}, DELETE /users/{id}, POST /register and POST /login, plus keyless and nonexistent-id variants. That is 21 cases (API-01 to API-21).

**Assertions:** status code, response body type (application/json), request duration under 2000 ms, and JSON-field checks. The three Smoke requests carry full assertions and pass; all 21 cases are documented with the real captured responses.

**Results:** all 21 cases returned the expected or recorded behaviour. Error handling on the documented paths is sound: malformed JSON returns 400 with a clear message, a missing password returns 400, and a request for a user or resource that does not exist returns 404. Three behaviours differ from a strict REST contract (an empty-body create returns 201, and an update or delete of a nonexistent resource returns 200 or 204). These match ReqRes's documented non-persistence and its habit of accepting any JSON, so they were recorded as observations, not defects. The non-persistence was confirmed directly (a user is still present after a DELETE), the api-key header was confirmed as optional for the classic endpoints, and the documented example credentials were confirmed to still work. The "ReqRes Critical Regression" suite ran and passed, with all four members returning 200 in about 195 to 329 ms.

## 5. Defects identified

All severities and priorities below are the QA Engineer's assessment, and each defect was reproduced before being recorded. Full steps, expected and actual results and screenshots are in the bug tracking sheet (Parabank Application, QA Testing and Bug Report).

| Bug ID   | Summary                                                                             | Severity | Priority |
|----------|-------------------------------------------------------------------------------------|----------|----------|
| PARA-001 | Login accepts any non-empty credentials and opens another customer's account        | Critical | P1       |
| PARA-002 | Updating Contact Info locks the user out of the account on next login               | Critical | P1       |
| PARA-003 | A customer can view another customer's account by changing the id in the URL (IDOR) | Critical | P1       |
| PARA-004 | The Administration page is reachable with no login                                  | Critical | P1       |
| PARA-005 | Transfer Funds accepts a negative amount and reverses the transfer                  | High     | P2       |
| PARA-006 | Transfer Funds accepts an amount larger than the balance (overdraft)                | High     | P2       |
| PARA-007 | Bill Pay accepts a negative amount and credits the payer                            | High     | P2       |
| PARA-008 | Invalid input and post-logout access show a generic internal-error page             | Medium   | P2       |
| PARA-009 | Transfer Funds accepts a zero amount with a success message                         | Low      | P3       |
| PARA-010 | Transfer Funds accepts more than two decimal places and rounds silently             | Low      | P3       |
| PARA-011 | An empty loan amount returns an internal error after a long delay                   | Low      | P3       |
| PARA-012 | The Customer Care form accepts an invalid email and letters in the phone field      | Low      | P4       |
| PARA-013 | Products and Locations menu links leave the banking site over insecure http         | Low      | P4       |

**By severity:** Critical 4, High 3, Medium 1, Low 5, for 13 tracked defects. The two additional security observations in section 3 (sensitive data in the update URL, and the session id in URLs) would rate High and Medium respectively.

## 6. Outstanding issues and risks

- **Authentication and authorization are effectively absent.** PARA-001, PARA-003 and PARA-004 together mean account data and administrative functions are open. This is the highest risk and needs a dedicated security pass, including the unauthenticated REST customer endpoint and SSN exposure that Rova AI reported at API level, which could not be re-run in this environment.

- **A routine profile update breaks the account.** PARA-002 makes the account unusable after any contact-info change. The likely cause is the empty username and password sent in the update request, which appears to overwrite the stored credentials.

- **Money handling lacks server-side validation.** PARA-005, PARA-006 and PARA-007 move money incorrectly and should be re-verified on a stable, non-shared instance.

- **Sensitive data appears in URLs.** The SSN and credentials in the update request and the session id in page URLs should be removed from URLs.

- **Environment confound.** ParaBank is a shared public demo that reset several times and was changed by other users during testing, so a dedicated instance is needed to separate application defects from environment noise.

## 7. Release assessment

ParaBank is not recommended for release in its current state. Any one of the four Critical defects is a release blocker on its own: unauthenticated access to customer accounts, a self-inflicted account lockout on a common action, cross-customer data exposure, and an open admin panel. The High-severity money-handling defects compound the risk. ReqRes is acceptable for its stated purpose as a non-persistent practice API; its documented quirks are not defects.

## 8. Recommendations

1\. Validate credentials on the server and return a generic failure. Never open a session for a wrong password or an unknown user.

2\. Scope every account and transaction lookup to the authenticated owner to close the IDOR, require authentication and an admin role on the Admin page, and require authentication on the REST customer endpoints with the SSN removed from their responses.

3\. Fix the profile-update request so it never sends or overwrites the username and password, and move sensitive fields into the request body instead of the URL.

4\. Add server-side validation on money fields (positive, within balance, at most two decimal places) and on required loan and transfer inputs, validate email and phone formats on the public forms, and replace generic error pages with clear field validation and a redirect to login for protected pages.

5\. Keep the session in a cookie rather than the URL, and keep in-app navigation on the banking site over HTTPS.

6\. For teams consuming ReqRes: treat the classic endpoints as non-persistent and do not rely on a 404 for an update or delete of a missing record.

7\. As a process, treat any autonomous-tool "pass" as unverified until it is reproduced, and keep assertions that check business outcomes such as account ownership and balances, not just navigation or an HTTP 200.

## 9. Lessons learned

- Autonomous results must be verified before they are trusted. Rova AI explored quickly, but it passed a login that opened another customer's account and a bill payment that credited the payer, so every finding was reproduced by hand.

- With no published requirements, each result was judged against standard banking behaviour and the on-screen text, and that basis was stated for every defect.

- Exploratory testing surfaced the most serious issues: the profile-update lockout, the cross-customer access through the URL, and the publicly reachable admin page.

- Negative and edge-case testing found almost every defect, especially around money, where zero, negative, over-balance and extra-decimal amounts were all accepted, while positive cases mainly confirmed the core flows work.

- The shared public demo reset and changed during testing, which was the main constraint. A dedicated, stable test instance, more field-level API assertions, and earlier security checks would make future testing more reliable.

## 10. Limitations and conclusion

A few limitations are worth stating plainly. ParaBank is a shared public demo that reset and was modified by others during testing, so some behaviour reflects environment state rather than the application. Expected results are partly judgement-based because there are no published requirements. Testing was single-browser and single-OS. The unauthenticated REST customer and SSN finding was reported by Rova AI but it was not re-run at API level here, and credentials were not entered on the live site for the retest, so the login-dependent defects rely on the evidence captured during the main testing.

Overall, combining autonomous exploration with careful manual verification gave an evidence-based picture: ParaBank has several severe, reproducible defects in authentication, authorization and money handling and is not ready for release, while ReqRes behaves to its documented contract.

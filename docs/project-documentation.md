# Project Documentation

**Scandium QA Fellowship 2026 Capstone: Autonomous Application Testing with Rova AI and API Testing with Scandium**

**QA Engineer:** Zuliyat Giwa

## 1. Project introduction

This project evaluates the quality of a web application and a REST API using two approaches: autonomous, goal-driven testing with Rova AI against the ParaBank demo bank, and structured API testing with Scandium against the ReqRes practice API. ParaBank and ReqRes are separate, unrelated practice applications, and the API does not serve the frontend.

## 2. Application and environment setup

- **ParaBank:** https://parabank.parasoft.com/parabank/index.htm, a public demo online bank covering registration, login, accounts, transfers, bill pay, find transactions, update contact info and loans. It is a shared public instance that resets periodically.

- **ReqRes:** https://reqres.in/api

- **Environment:** Windows 11 with Google Chrome. Ran Rova AI and Scandium in my logged-in Chrome.

- **Test data:** test users in the shadeadeyemi111x series (primary) and kamilnowak1116 (secondary), with payee "Chinedu Okafor". The ParaBank register form has no email field. Because the shared demo reset during testing, I incremented usernames as needed and recorded the one used for each test.

## 3. Rova AI usage and testing approach

- Attempted a dedicated project, but the free plan allows only one project, so I ran the tests in the existing project with each test's base URL set to ParaBank.

- Wrote 13 goal-driven prompts (F1 to F8 functional, X1 to X3 exploratory, and E2E-1 and E2E-2 end-to-end). Each named the feature, the expected outcome and the conditions to probe.

- For each run I recorded the prompt, the steps Rova AI executed, the findings it reported and its result screenshots, then reproduced every finding in an isolated browser and assigned a classification. Also, verified business outcomes such as saved data, balances and access control, not just navigation.

- On 27 November 2026 I ran a follow-up exploratory retest of ParaBank that added three defects: the publicly reachable Admin page, the Customer Care form validation gap, and the insecure off-site menu links.

- The records are in the Rova AI Testing folders (Testing Prompt, Autonomous Execution Evidence, Findings and Verification, and End-to-End Workflows).

## 4. Scandium API testing setup

- Authored the collection "ReqRes API Capstone" as a Postman v2.1 file and imported it into Scandium, organised into Smoke, Retrieval, Create & Update, Delete, Authentication, and Negative & Error Handling.

- Set two environment variables, base_url = https://reqres.in/api and api_key = reqres-free-v1 (the public demo key). I deliberately did not use the personal key already in the project and kept it out of the evidence. The x-api-key header is optional for the classic endpoints.

- Assertions used: status code, response body type (application/json), request duration under 2000 ms, and JSON-field checks. The setup details are in the API Documentation and Setup document.

## 5. Features tested and test organisation

**ParaBank features:** registration and validation, login and authentication, Accounts Overview, Transfer Funds, Bill Pay, Find Transactions, Update Contact Info, Open New Account and Request Loan, logout and session handling, plus the Customer Care and Customer Lookup forms and the Admin page. Also ran two end-to-end journeys: an account lifecycle and a money-movement journey.

**ReqRes testing:** 21 API cases (API-01 to API-21) covering retrieval, create, update, delete, authentication and error handling, each executed and documented with the real captured responses. The suite "ReqRes Critical Regression" (four critical tests, with the three Smoke requests fully asserted) was created, run and passed.

**Evidence:** Captured browser-content-only screenshots and stored them with each phase, alongside the run records, the importable collection, the suite run report, the final report and the bug tracking sheet.

## 6. Defects and testing outcomes

- Reproduced every finding independently before recording it, and the severity and priority assigned are my own assessment as the QA Engineer.

- The bug tracking sheet, "Parabank Application, QA Testing and Bug Report", holds 13 ParaBank defects (PARA-001 to PARA-013), each with its steps, expected and actual results, severity, priority, status and an embedded screenshot. All are currently Open.

- Two further security observations are documented in the Final QA Report rather than the bug sheet, because they are network-level and source-level findings without a single clear screenshot: the Update Contact Info request carries the SSN and credentials in the URL, and the session id appears in page URLs.

- The three ReqRes behaviours that differ from a strict REST contract are expected for a non-persistent practice API, so I recorded them as test-case observations, not defects.

**ParaBank results:** 13 confirmed defects, including four Critical ones (login grants access to other customers, a profile update locks the account out, one customer can read another's account via the URL, and the Admin page is reachable with no login). Rova AI reported 6 issues; confirmed all 6, found 4 more during verification, and found 3 more on the retest. Two Rova AI "passes" were incorrect and overturned them.

**ReqRes results:** the API behaves to its documented contract. Non-persistence and the optional API key are confirmed, and the suite passed.

## 7. Challenges and limitations

- ParaBank is a shared public demo that reset several times and was changed by other users during testing (opening balances moved from ₦515.50 to ₦1,000 to ₦5,000), so some behaviour reflects environment state rather than the application.

- The profile-update lockout forced me to register a fresh user for many tests.

- Cloudflare blocked Rova AI's cloud browser on the Register page, one Rova AI run crashed, and long runs reached a 200-step cap while the Abort control was unreliable.

- Scandium's "check for field in JSON response" input kept a stale value that would not clear, so I used the reliable status, body-type and duration assertions and verified field presence against the captured responses.

- There are no published ParaBank requirements, testing was single-browser and single-OS, and the unauthenticated REST customer and SSN finding was not re-run at API level here.

## 8. Lessons learned

- Autonomous results must be verified before they are trusted. Rova AI explored quickly, but it passed a login that opened another customer's account and a bill payment that credited the payer.

- Negative and edge-case testing found almost every defect, especially around money, where zero, negative, over-balance and extra-decimal amounts were all accepted, while positive cases mainly confirmed the core flows work.

- The shared public demo reset and changed during testing, which was the main constraint. A dedicated, stable test instance, more field-level API assertions, and earlier security checks would make future testing more reliable.

## 9. Recommendations

The full recommendations are in the Final QA Report. In summary:

- Validate credentials on the server.

- Scope data access to the owner, and protect the REST customer endpoints and the Admin page.

- Stop the profile update from overwriting credentials.

- Keep sensitive data out of URLs.

- Add validation for money fields, required fields, and email and phone formats, with clear error messages.

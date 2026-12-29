# Test Plan: ParaBank (Frontend) and ReqRes (API)

**Project:** Scandium QA Fellowship 2026, Capstone: Autonomous Application Testing with Rova AI and API Testing with Scandium

**Document status:** Draft v0.1 (16 Nov 2026)

**Prepared by:** Zuliyat Giwa (QA Engineer)

## 1. Project introduction and objectives

This project evaluates the quality of a web application and a REST API using two complementary approaches:

- **Rova AI** for autonomous functional, exploratory and end-to-end testing of the ParaBank web application, driven by natural-language testing goals.

- **Scandium** for structured API testing of the ReqRes practice API: requests, assertions, suites and execution reports.

Objectives:

1.  Identify and prioritise ParaBank's features and quality risks.

2.  Write specific, goal-driven prompts for Rova AI covering functional, negative, edge-case and end-to-end scenarios.

3.  Independently verify every Rova AI finding and classify each as a confirmed defect, false positive, expected behaviour or inconclusive.

4.  Design and execute API tests in Scandium that cover retrieval, create, update, delete, authentication and error handling, with assertions on status, headers, body and response time.

5.  Record confirmed defects with evidence, severity and priority.

6.  Produce a final QA report with an evidence-based quality assessment, risks and recommendations.

## 2. Application overview

**ParaBank and ReqRes are two separate, unrelated practice applications.** ReqRes is not ParaBank's API, and results from one are not used to draw conclusions about the other.

### 2.1 ParaBank (frontend under test)

- **URL:** https://parabank.parasoft.com/parabank/index.htm

- **Owner/purpose:** A public demo online bank published by Parasoft for testing practice.

- **Intended users:** Retail banking customers who register for online access.

- **Key user journeys:** Register, Log in, View accounts, Open an account, Transfer funds, Pay bills, Find transactions, Update contact info, Request a loan, Log out.

- **Requirements available:** No formal requirements or user stories are published. Expected behaviour is derived from on-screen text (for example, "A minimum of $90.00 must be deposited"), standard banking conventions and reasonable user expectations. Each expectation is stated explicitly when a result is assessed.

- **Currency:** ParaBank shows amounts with a dollar sign ($). This project records all amounts in Naira (₦) using the same figures, with no conversion. Exact on-screen quotes keep the dollar sign.

- **Phase 1 exploration:** The application was explored before testing began; the Application Exploration Log (Deliverable 1) records each page's purpose, one valid action and its outcome, with screenshots. Early observations included a bill payment that was confirmed on screen but not recorded, and a profile update that failed with a server error.

### 2.2 ReqRes (API under test)

- **Base URL:** https://reqres.in/api

- **Purpose:** A hosted practice REST API that returns realistic demo responses.

- **Documentation:** reqres.in homepage, /docs, /api-docs and the published OpenAPI specification. The ReqRes API endpoint inventory (Deliverable 3) lists the base URL, endpoints, HTTP methods, required headers, request bodies and expected status codes.

- **Key characteristic:** Classic endpoints do not persist created, updated or deleted data, as documented.

## 3. Scope

### 3.1 In scope

**ParaBank, via Rova AI and manual verification**

- Registration and form validation

- Login, logout and session behaviour, including direct-URL access after logout

- Accounts Overview and account details

- Open New Account

- Transfer Funds: valid and invalid amounts

- Bill Pay: valid payment and validation

- Find Transactions

- Update Contact Info

- Request Loan

- Exploratory scenarios: interrupted and repeated actions, cross-screen consistency, unusual input, URL manipulation

- Two end-to-end workflows: account lifecycle and money movement

**ReqRes, via Scandium**

- GET /users (list, single, not found, delay)

- GET /unknown (list, not found)

- POST /users, PUT /users/{id}, PATCH /users/{id}, DELETE /users/{id}

- POST /register and POST /login (valid and missing-field cases)

- Header and API-key behaviour

- Negative and error handling: empty and malformed bodies, unknown IDs

- Assertions, one critical regression suite, and an execution report

### 3.2 Out of scope

- ParaBank: the SOAP/REST web services linked from the home page, the Admin Page, "Forgot login info?", the ATM services links, and other menu pages outside Account Services.

- ReqRes: project, collection, app-user, custom and /agent/v1 endpoints (these need a personal project key).

- Performance, load and stress testing beyond recording response times.

- Penetration or security testing beyond basic access-control and data-exposure checks.

- Cross-browser, mobile and accessibility testing (noted as a limitation).

- Any integration between ParaBank and ReqRes (none exists).

## 4. Features and workflows ranked by risk

| Rank | Feature / workflow                          | Risk         | Reason                                                                                             |
|------|---------------------------------------------|--------------|----------------------------------------------------------------------------------------------------|
| 1    | Transfer Funds                              | High         | Moves money between accounts; an incorrect amount or validation error directly affects balances    |
| 2    | Bill Pay                                    | High         | Moves money to external payees; Phase 1 showed a confirmation without a recorded transaction       |
| 3    | Login / logout / session control            | High         | Controls access to all financial data; a failure exposes accounts                                  |
| 4    | Accounts Overview and cross-screen balances | High         | Customers rely on balances to make decisions; mismatches cause financial errors                    |
| 5    | Open New Account                            | Medium       | Moves the ₦90 minimum deposit and creates accounts; lower frequency than transfers                 |
| 6    | Request Loan                                | Medium       | Creates loan accounts and deducts a down payment; slow response observed in Phase 1                |
| 7    | Update Contact Info                         | Medium       | Personal data integrity; Phase 1 showed an HTTP 500 error and the SSN sent in the URL query string |
| 8    | Registration and validation                 | Medium       | Entry point for every new user; bad validation creates bad data, but no money is involved          |
| 9    | Find Transactions                           | Low          | Read-only search; errors confuse but do not change data                                            |
| 10   | ReqRes authentication (/register, /login)   | High (API)   | Token issuance and missing credential handling are critical API contract points                    |
| 11   | ReqRes CRUD on /users                       | Medium (API) | Core contract; status codes and fields must match the docs even though data is not persisted       |
| 12   | ReqRes retrieval and error handling         | Medium (API) | 404 handling and schema correctness underpin client reliability                                    |

## 5. Autonomous testing objectives (Rova AI)

1.  Run eight functional goal prompts (F1 to F8) covering login, registration, transfers, bill pay, find transactions, contact info, open account and loan, and logout/session.

2.  Run three exploratory prompts (X1 to X3) for interrupted and repeated actions, cross-screen consistency, and unusual input and navigation.

3.  Run two end-to-end workflows (E2E-1 account lifecycle, E2E-2 money movement) and verify business outcomes (saved data, balances reconciled, access blocked), not just completed navigation.

4.  Capture each prompt, the steps Rova AI executed, its reported findings and result screenshots.

5.  Reproduced Rova AI finding manually and confirmed its classification.

6.  Specifically re-test the issues noted during Phase 1 exploration to see whether Rova AI detects them independently.

## 6. API testing objectives (Scandium)

1.  Create the collection "ReqRes API Capstone" with an environment (base_url, plus an API key variable if needed) and folders: Smoke, Retrieval, Create & Update, Delete, Authentication, Negative & Error Handling.

2.  Execute 21 planned test cases (API-01 to API-21) covering positive, negative and edge cases.

3.  Configure assertions on each request: status code; Content-Type: application/json; field existence and data types; specific values; response time under 2000 ms (API-06 checks the delay instead).

4.  Build the suite "ReqRes Critical Regression", run it and capture the execution report.

5.  Treat documented non-persistence as expected behaviour. Log deviations from the documented contract as proposed defects.

## 7. Test environment and tools

| Item               | Detail                                                                                                      |
|--------------------|-------------------------------------------------------------------------------------------------------------|
| OS                 | Windows 11 Pro                                                                                              |
| Browser            | Google Chrome                                                                                               |
| Frontend           | <https://parabank.parasoft.com/parabank/index.htm> |
| API                | <https://reqres.in/api>                                                       |
| Autonomous testing | Rova AI (<https://app.rova.qa/>)                                               |
| API testing        | Scandium API Testing (<https://getscandium.com/api-testing/>)  |
| Documentation      | Word documents and a spreadsheet for the defect log; Google Drive for submission                            |

## 8. Test data and account requirements

**ParaBank**

| Role           | Name           | Username used                            | Notes                                                                          |
|----------------|----------------|------------------------------------------|--------------------------------------------------------------------------------|
| Primary user   | Shade Adeyemi  | shadeadeyemi1116, registered 16 Nov 2026 | Accounts at end of Phase 1: 110802 (checking), 111024 (savings), 111135 (loan) |
| Secondary user | Kamil Nowak    | kamilnowak1116, planned for E2E-1        | Registered during E2E-1                                                        |
| Payee          | Chinedu Okafor | n/a                                      | Used for Bill Pay                                                              |

- ParaBank resets its demo data periodically. If a username is taken or an account disappears, the numeric suffix is incremented and the actual username is recorded.

- ParaBank's register form has no email field, so test data emails are not used.

**ReqRes**

- Create and update payloads: {"name":"Shade","job":"QA Analyst"}, {"name":"Shade","job":"Lead QA"}, {"job":"Test Manager"}.

- Auth: the documented public example email eve.holt@reqres.in with its documented example passwords (public demo values; to be verified in Phase 3).

- Negative data: an empty body, malformed JSON, nonexistent IDs (23, 9999), a missing password, an unregistered email.

## 9. Test execution approach

1.  **Phase 1:** Manual exploration of ParaBank; ReqRes documentation review; this plan.

2.  **Phase 2:** Enter each Rova AI prompt exactly as defined. Record the steps, findings and screenshots. Then reproduce every finding manually in the browser and propose a classification with severity and priority.

3.  **Phase 3:** Build and run the Scandium collection, assertions and suite. Record actual responses and pass/fail per assertion.

4.  **Phase 4:** Consolidate confirmed defects into the defect repository and write the final QA report and project documentation.

**Defect verification and reporting.** Each finding is reproduced and verified before it is recorded as a defect. Every defect is logged in this format:

- Bug ID

- Description

- Steps to reproduce

- Evidence

- Expected result, Actual result

- Severity and priority

- Status

**Severity scale:**

- **Critical:** data loss, security breach, money incorrectly moved, or the app is unusable.

- **High:** a major feature is broken with no workaround.

- **Medium:** a feature is partly broken and a workaround exists.

- **Low:** cosmetic, wording or minor UI.

**Priority scale:**

- **P1:** fix immediately.

- **P2:** fix before the next release.

- **P3:** fix when possible.

- **P4:** minor improvement or cosmetic issue.

## 10. Entry and exit criteria

**Entry criteria**

- ParaBank and ReqRes are reachable (confirmed 16 Nov 2026).

- The primary test user is registered (confirmed: shadeadeyemi1116).

- Logged in to Rova AI and Scandium.

- The test plan has been reviewed.

**Exit criteria**

- All planned Rova AI prompts (F1 to F8, X1 to X3, E2E-1, E2E-2) have been executed, or their blocked status has been documented.

- All 21 API test cases have been executed, or their blocked status has been documented.

- The suite has run at least once and its report has been captured.

- Every Rova AI finding has been reproduced and classified.

- Confirmed defects are logged with evidence.

- The final report and documentation are complete, with no credentials in any deliverable.

## 11. Risks and limitations

| Risk / limitation                                         | Impact                                                                           | Mitigation                                                                                                                  |
|-----------------------------------------------------------|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| ParaBank is a shared public demo that resets often        | Accounts and users may disappear mid-test; other users' activity can affect data | Record the account numbers and usernames used; re-register with an incremented suffix; capture before and after screenshots |
| ParaBank may be unstable (Phase 1 showed HTTP 500 errors) | Failures may come from the environment, not the application logic                | Retry, classify findings that cannot be reproduced consistently as "Inconclusive"                                           |
| No formal requirements for ParaBank                       | Expected results are partly judgement-based                                      | State each expectation and its basis explicitly                                                                             |
| ReqRes does not persist data                              | Create, update and delete cannot be verified via a follow-up GET                 | Treat as expected; document as a limitation                                                                                 |
| ReqRes keyless demo has a daily rate limit                | Suite and schedule runs may get HTTP 429                                         | Keep runs minimal; use a free key if needed                                                                                 |
| Rova AI coverage depends on how it interprets the prompts | Some conditions may be skipped or misread                                        | Review the executed steps against each prompt; note gaps                                                                    |
| Single browser and OS                                     | Cross-browser defects not covered                                                | Documented as out of scope                                                                                                  |

##

## 12. Milestones and deliverables

| Milestone                                       | Deliverable                            | Target date         |
|-------------------------------------------------|----------------------------------------|---------------------|
| M1: Exploration and test plan                   | Application Overview and Test Plan     | 16/11/26            |
| M2: Rova AI autonomous testing and verification | Rova AI Testing evidence               | 16/11/26            |
| M3: Scandium API collection, suite and reports  | Scandium API Testing                   | 16/11/26 - 17/11/26 |
| M4: Defect repository                           | Defect Repository                      | 17/11/26            |
| M5: Final QA report and documentation           | Final QA Report, Project Documentation | 26/11/26            |
| M6: Submission via the official form            | Google Drive folder link               | 27/11/26            |

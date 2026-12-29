# **Scandium Execution Report**

Every request was run through Scandium's Cloud Agent on 16 Nov 2026. This report covers the individually asserted requests and the suite run, each backed by a screenshot.

## Individual request executions with assertions

- API-01 List users page 2: 200 OK, about 330 ms. Assertions: status code 200, Content-Type application/json, duration under 2000 ms. All three passed.

- API-16 Register (valid): 200 OK, about 385 ms. Assertions: status code 200, duration under 2000 ms. Both passed.

- API-18 Login (valid): 200 OK, about 323 ms. Assertions: status code 200, duration under 2000 ms. Both passed.

The three Smoke requests carry real assertions and all pass. The remaining 18 cases were executed and checked against their ground-truth responses, with the statuses, bodies and assertions documented in the API Test Cases document.

### API-01 assertions in Scandium

![API-01 assertions in Scandium](images/image1.jpg)

*API-01 in Scandium with all three assertions passing: status code 200, Content-Type application/json, and duration under 2000 ms.*

## Suite

Suite name: ReqRes Critical Regression. It holds the critical requests, which are the three Smoke checks (API-01 list, API-16 register, API-18 login) carrying full assertions, together with a retrieval check. It is run from the suite runner.

## Suite run (actual result, 16 Nov 2026)

The suite ran from API Tests, then Suites, then run. The overall result was Passed. The members and their results:

- API-16 Register (valid): POST, 200, 195.31 ms

- API-01 List users page 2: GET, 200, 328.98 ms

- API-18 Login (valid): POST, 200, 326.68 ms

- API-01 GET users?page=2 (Retrieval): GET, 200, 197.26 ms

### Suite run: ReqRes Critical Regression (passed)

![Suite run: ReqRes Critical Regression (passed)](images/image2.jpg)

*The ReqRes Critical Regression suite running in Scandium and passing every member.*

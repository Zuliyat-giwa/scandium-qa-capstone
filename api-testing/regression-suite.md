# ReqRes Critical Regression Suite

**Tool:** Scandium API Testing (https://app.getscandium.com)

**Suite name:** ReqRes Critical Regression

## Member

The suite holds the critical positive requests. The three Smoke checks (list, register, login) carry full assertions on status code, response body type and response time, and the retrieval entry repeats the list check. API-01 appears twice because it belongs to both the Smoke and Retrieval groups.

| Test ID | Title                          | Method | Endpoint                  | What is checked                                                        |
|---------|--------------------------------|--------|---------------------------|------------------------------------------------------------------------|
| API-16  | Register (valid)               | POST   | {{base_url}}/register     | Status is 200, a token is returned, and it responds in under 2 seconds |
| API-01  | List users, page 2             | GET    | {{base_url}}/users?page=2 | Status is 200, the body is JSON, and it responds in under 2 seconds    |
| API-18  | Login (valid)                  | POST   | {{base_url}}/login        | Status is 200, a token is returned, and it responds in under 2 seconds |
| API-01  | List users, page 2 (retrieval) | GET    | {{base_url}}/users?page=2 | Status is 200                                                          |

## Result

The suite was run from the suite runner and passed. Every member returned 200, in roughly 195 to 329 ms. The run screenshot and the per-member timings are in the Execution Report.

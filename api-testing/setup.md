# API Documentation and Setup

## Part 1: ReqRes API endpoint inventory

**API:** ReqRes practice API, https://reqres.in/

**Sources reviewed (16 Nov 2026):** the ReqRes homepage, reqres.in/docs, reqres.in/api-docs and the published OpenAPI specification (reqres.in/openapi.json).

ReqRes is its own practice API. It is not related to ParaBank and does not support or serve the ParaBank frontend, so the two applications are tested separately.

### Base URL and headers

| Item                  | Value                                                                                                                                                                                                                                                                                                                                                                 |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Base URL              | https://reqres.in/api                                                                                                                                                                                                                                                                                                                                                 |
| Content-Type          | application/json for requests that carry a body (POST, PUT, PATCH)                                                                                                                                                                                                                                                                                                    |
| x-api-key             | Defined in the OpenAPI spec as the ApiKeyAuth scheme. For the classic endpoints used in this project the spec lists it as optional, and the docs say they work without a key. A spot check on 16 Nov 2026 confirmed that GET /users/2 returned 200 both with and without a key. Keyless responses include a \_meta notice that the shared demo has a low daily limit. |
| Authorization: Bearer | Used only by the newer per-user /app endpoints, which are out of scope.                                                                                                                                                                                                                                                                                               |
| X-Reqres-Env          | Optional (prod or dev). Only needed if environment errors appear.                                                                                                                                                                                                                                                                                                     |

### Classic endpoints in scope

| \#  | Method | Endpoint                        | Request body                                  | Documented status codes | Documented behaviour                                               |
|-----|--------|---------------------------------|-----------------------------------------------|-------------------------|--------------------------------------------------------------------|
| 1   | GET    | /users?page={n} (also per_page) | None                                          | 200, 400                | Paginated list of demo users                                       |
| 2   | GET    | /users?delay={seconds}          | None                                          | 200                     | Delayed response example (the docs use delay=2)                    |
| 3   | GET    | /users/{id}                     | None                                          | 200, 404                | A single demo user                                                 |
| 4   | POST   | /users                          | Any JSON object, for example a name and a job | 201, 400                | Returns the request payload plus id and createdAt                  |
| 5   | PUT    | /users/{id}                     | Any JSON object                               | 200, 400                | Returns the payload plus updatedAt                                 |
| 6   | PATCH  | /users/{id}                     | Any JSON object                               | 200, 400                | Returns the payload plus updatedAt                                 |
| 7   | DELETE | /users/{id}                     | None                                          | 204                     | No content                                                         |
| 8   | GET    | /unknown                        | None                                          | 200, 400                | Paginated list of demo "unknown" resources                         |
| 9   | GET    | /unknown/{id}                   | None                                          | 200, 404                | A single resource                                                  |
| 10  | POST   | /register                       | email and password, both required             | 200, 400                | Returns id and token; missing fields return 400 with an error body |
| 11  | POST   | /login                          | email and password, both required             | 200, 400                | Returns token; missing fields return 400                           |
| 12  | POST   | /logout                         | None                                          | 200                     | Returns an empty object                                            |

**Example credentials for /register and /login.** The current documentation pages do not show example credentials. The long-standing ReqRes examples use eve.holt@reqres.in (register password pistol, login password cityslicka). These were confirmed still valid . Both are public, documented demo values, not private credentials.

### Documented limitations

- **No persistence on classic endpoints.** The docs state that POST, PUT and DELETE on classic endpoints do not save anything, and the homepage says no data is stored for the anonymous demo. A created, updated or deleted record therefore will not show up in a later GET. This is expected behaviour, not a defect.

- **Rate limiting.** The anonymous demo is rate-limited per IP with an undisclosed daily limit. Scandium suite runs may be throttled (HTTP 429), so requests are kept to what is needed.

- **Loose request schema.** Create and update requests accept any JSON object, so empty or unusual bodies may be accepted with 201 or 200. Such results are recorded and assessed against the documented contract.

- **Status-code detail.** Error-body formats are not fully specified in the docs, so error checks are based on the observed responses and the spec's error schema.

## Part 2: Scandium testing setup

**Tool:** Scandium (https://app.getscandium.com),

**Workspace and project:** https://app.getscandium.com/projects/9e29b945-c80d-4406-b7ba-c09407e4338c/api-suites/automate?page=1

### Collection

- **Name:** ReqRes API Capstone.

- **How it was built:** authored as a Postman v2.1 collection and imported through API Tests, then Import, then "Upload a Postman Collection JSON File". Scandium confirmed the import with "Successfully imported collection".

- **Folders:** Smoke, Retrieval, Create & Update, Delete, Authentication, Negative & Error Handling.

### Environment variables

| Variable | Value                                   | Used for                                                                      |
|----------|-----------------------------------------|-------------------------------------------------------------------------------|
| base_url | https://reqres.in/api                   | Referenced as {{base_url}} in every request URL, so no base URL is hard-coded |
| api_key  | reqres-free-v1 (public shared demo key) | Referenced as {{api_key}} in the x-api-key header where included              |

### Assertions used

Scandium offers these built-in checks: status code, response header, response body type, response body content, request duration, and "check for field in JSON response". The suite requests use:

- Status code equals the expected value (200, 201, 204, 400 or 404).

- Response body type is application/json on JSON responses.

- Request duration under 2000 ms (except API-06, the deliberate delay case).

- A field check where a specific field matters (for example data.id or token).

### Execution model

- Requests run through Scandium's Cloud Agent.

- Each request was sent, and its response (status, time, size, body, headers) and the assertion result were captured.

### Suite

- **Name:** ReqRes Critical Regression.

- **Contents:** the critical requests spanning the groups (list, register and login, with a retrieval check).

- Executed from the suite runner; the execution report is in the Execution Reports folder.

### Evidence

- The Execution Reports folder holds the per-request assertion screenshots and the suite run report.

- The API Test Cases sheet lists all 21 cases with their actual results.

- The importable Postman collection is [ReqRes_API_Capstone.postman_collection.json](ReqRes_API_Capstone.postman_collection.json).

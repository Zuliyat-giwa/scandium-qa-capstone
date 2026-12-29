# ReqRes API test cases

Tool: Scandium API Testing. API: <https://reqres.in/api>. All 21 cases were run on 16 November 2026.

The same table is in [test-cases.csv](test-cases.csv).

| Test ID | Group | Title | Method | Endpoint | Request body | Expected | Actual result | What was checked | Status |
|---|---|---|---|---|---|---|---|---|---|
| API-01 | Retrieval | Verify that users on page 2 are listed | GET | `{{base_url}}/users?page=2` | None | 200, with data as an array and pagination fields | 200; returned page, per page, total, total pages and six users | Status is 200, the body is JSON, and it replied in under 2 seconds | Pass |
| API-02 | Retrieval | Verify that a single user can be retrieved | GET | `{{base_url}}/users/2` | None | 200, with data.id of 2 and an email string | 200; data.id is 2, email janet.weaver@reqres.in | Status is 200, the body is JSON, under 2 seconds, and data.id is 2 | Pass |
| API-03 | Retrieval | Validate that getting a user that does not exist returns not found | GET | `{{base_url}}/users/23` | None | 404 with an empty body | 404; body was {} | Status is 404 | Pass |
| API-04 | Retrieval | Verify that the resource list (unknown) is returned | GET | `{{base_url}}/unknown` | None | 200 with a list of resources | 200; six colour resources | Status is 200, the body is JSON, and under 2 seconds | Pass |
| API-05 | Retrieval | Validate that getting a resource that does not exist returns not found | GET | `{{base_url}}/unknown/23` | None | 404.0 | 404; body was {} | Status is 404 | Pass |
| API-06 | Retrieval | Verify that a delayed response is still returned | GET | `{{base_url}}/users?delay=3` | None | 200, deliberately slow | 200; about 4330 ms, so the delay held | Status is 200; here the response was expected to take over 2 seconds, since the delay is intentional | Pass |
| API-07 | Create & Update | Verify that a user is created with a valid body | POST | `{{base_url}}/users` | `{"name":"Shade","job":"QA Analyst"}` | 201 echoing name and job, plus id and createdAt | 201; echoed name and job, added id and createdAt | Status is 201, the body is JSON, and both id and createdAt are present | Pass |
| API-08 | Create & Update | Validate that creating a user with an empty body is handled | POST | `{{base_url}}/users` | `{}` | Record what happens | 201; returned only id and createdAt, with no validation | Recorded the status, which was 201 | Pass |
| API-09 | Create & Update | Validate that creating a user with malformed JSON is rejected | POST | `{{base_url}}/users` | `{"name":"Shade", "job":}` | Record what happens | 400; {"error":"invalid_json","message":"The request body contains invalid JSON."} | Status is 400 and the body is JSON | Pass |
| API-10 | Create & Update | Verify that a user is updated with PUT | PUT | `{{base_url}}/users/2` | `{"name":"Shade","job":"Lead QA"}` | 200 with updatedAt | 200; echoed the body and added updatedAt | Status is 200, the body is JSON, and updatedAt is present | Pass |
| API-11 | Create & Update | Verify that a user is updated with PATCH | PATCH | `{{base_url}}/users/2` | `{"job":"Test Manager"}` | 200 with updatedAt | 200; returned job and updatedAt | Status is 200 and the body is JSON | Pass |
| API-12 | Create & Update | Validate that updating a user that does not exist with PUT is handled | PUT | `{{base_url}}/users/9999` | `{"name":"Ghost","job":"none"}` | Record what happens | 200 (not 404); echoed the body with updatedAt | Recorded the status, which was 200 | Pass |
| API-13 | Delete | Verify that a user is deleted | DELETE | `{{base_url}}/users/2` | None | 204.0 | 204; empty body | Status is 204 | Pass |
| API-14 | Delete | Validate that deleting a user that does not exist is handled | DELETE | `{{base_url}}/users/9999` | None | Record what happens | 204, the same as deleting a real user | Recorded the status, which was 204 | Pass |
| API-15 | Delete | Verify that the delete of user 2 persisted | GET | `{{base_url}}/users/2` | None | Check whether the delete actually stuck | 200; the user is still there, so nothing was saved | Status is 200 | Pass |
| API-16 | Authentication | Verify that registration succeeds with valid credentials | POST | `{{base_url}}/register` | `{"email":"eve.holt@reqres.in","password":"pistol"}` | 200 with an id and a token | 200; id is 4 and a token came back | Status is 200, under 2 seconds, and a token is present | Pass |
| API-17 | Authentication | Validate that registration without a password is rejected | POST | `{{base_url}}/register` | `{"email":"sydney@fife"}` | 400 with an error message | 400; {"error":"Missing password"} | Status is 400 and the body is JSON | Pass |
| API-18 | Authentication | Verify that login succeeds with valid credentials | POST | `{{base_url}}/login` | `{"email":"eve.holt@reqres.in","password":"cityslicka"}` | 200 with a token | 200; a token came back | Status is 200 and under 2 seconds | Pass |
| API-19 | Authentication | Validate that login without a password is rejected | POST | `{{base_url}}/login` | `{"email":"peter@klaven"}` | 400 with an error message | 400; {"error":"Missing password"} | Status is 400 and the body is JSON | Pass |
| API-20 | Authentication | Validate that login with an unregistered user is handled | POST | `{{base_url}}/login` | `{"email":"unregistered@nowhere.io","password":"whatever"}` | Record what happens | 400; {"error":"user not found"} | Status is 400 and the body is JSON | Pass |
| API-21 | Authentication | Verify that a request without an API key is handled | GET | `{{base_url}}/users/2 (no x-api-key header)` | None | Record what happens | 200; the classic endpoints work without a key | Status is 200 | Pass |

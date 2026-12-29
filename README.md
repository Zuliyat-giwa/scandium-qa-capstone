# Scandium QA Fellowship 2026 capstone

My capstone for the Scandium QA Fellowship. I tested two public practice apps in November 2026: [ParaBank](https://parabank.parasoft.com/parabank/index.htm), a demo online bank, and [ReqRes](https://reqres.in/), a practice REST API. They are separate apps, and ReqRes does not serve ParaBank.

I used Rova AI to run goal-driven tests on ParaBank and Scandium to test the API. Every problem Rova AI reported was reproduced separately before it was logged.

## Results

| | ParaBank | ReqRes |
|---|---|---|
| Tested with | Rova AI, then checked in Chrome | Scandium |
| Tests | 13 scenarios over 16 runs | 21 API test cases |
| Outcome | 13 defects: 4 Critical, 3 High, 1 Medium, 5 Low | All 21 behaved as expected or as documented |
| Assessment | Not fit for release | Fine as a practice API |

The four Critical defects in ParaBank:

- Login accepts any non-empty username and password and opens another customer's account.
- Saving a change to contact info locks the user out at the next login.
- One customer can open another customer's account by changing the id in the URL.
- The Administration page opens without logging in.

Rova AI marked the login test and the negative bill payment test as passed, although both had serious defects. Checking its results separately is how the wrong passes were caught.

## What's in the repo

| Folder | Contents |
|---|---|
| [docs](docs) | [Test plan](docs/test-plan.md), [final QA report](docs/final-qa-report.md), [project documentation](docs/project-documentation.md) |
| [defects](defects) | [Bug report](defects/bug-report.md) with steps and screenshots, also as [CSV](defects/bug-report.csv) |
| [rova-ai](rova-ai) | [Prompts](rova-ai/prompts.md), [run evidence](rova-ai/run-evidence.md), [findings and verification](rova-ai/findings-and-verification.md), [end-to-end workflows](rova-ai/end-to-end-workflows.md) |
| [api-testing](api-testing) | [Setup](api-testing/setup.md), [test cases](api-testing/test-cases.md), [regression suite](api-testing/regression-suite.md), [execution report](api-testing/execution-report.md), [Postman collection](api-testing/ReqRes_API_Capstone.postman_collection.json) |

Start with the [final QA report](docs/final-qa-report.md) for the full picture, or the [bug report](defects/bug-report.md) for the defects.

## Running the API collection

Import [ReqRes_API_Capstone.postman_collection.json](api-testing/ReqRes_API_Capstone.postman_collection.json) into Postman or Scandium. `base_url` and `api_key` are already set, and the key is the public ReqRes demo key.

The file holds the requests only. The checks were added in Scandium, and the expected result for each request is in the [test cases](api-testing/test-cases.md).

## Limitations

ParaBank is a shared public demo. It was reset several times during testing and other people use it, so some defects may behave differently when you try them. Testing was done in Chrome on Windows 11 only.

All customer names, addresses and phone numbers are test data. Passwords and SSNs are masked.

## Author

Zuliyat Giwa, Quality Assurance Engineer. [LinkedIn](https://www.linkedin.com/in/zuliyat-giwa)

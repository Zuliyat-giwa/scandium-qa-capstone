# **Autonomous Execution Evidence (Rova AI)**

Each screenshot below is a Rova AI execution capture, its run summary, step list, and run history for a test executed against ParaBank. They are grouped by test and cover the functional tests (F1 to F7), the exploratory tests (X1 to X3) and the two end-to-end journeys (E2E-1 and E2E-2); F8 (logout and session) was verified manually and has no separate Rova AI run. Amounts are in Naira (N). Passwords and SSNs are masked across the submission. The ParaBank pages Rova AI acted on, and the independent manual reproductions, are evidenced in the Findings and Verification folder.

## 1. F1 - Login and authentication

### Rova AI results summary (part 1)

![Rova AI results summary (part 1)](images/runs/image16.jpg)

*Rova AI reports that a wrong password and an unknown username were both accepted and opened the Accounts Overview.*

### Rova AI results summary (part 2)

![Rova AI results summary (part 2)](images/runs/image10.jpg)

*Conclusion: only the empty-field case was blocked; the login does not validate credentials.*

## 2. F2 - Registration and validation

### Run 1 step list (goal not verified)

![Run 1 step list (goal not verified)](images/runs/image8.jpg)

*Step list for the first registration run, which ended before completing after reaching the empty-form and single-empty-field cases.*

### Run 1 browser-closed error

![Run 1 browser-closed error](images/runs/image2.jpg)

*Rova AI's own browser session closed mid-run. An execution failure on the tool side, not a ParaBank defect.*

### Run 2 blocked by Cloudflare

![Run 2 blocked by Cloudflare](images/runs/image7.jpg)

*The Register page presented Rova AI's cloud browser a Cloudflare 'verify you are human' challenge it could not pass.*

### Later run (PASS): execution summary

![Later run (PASS): execution summary](images/runs/image1.jpg)

*A subsequent registration run completed. It confirms required-field and duplicate-username validation work, but letters in the Zip and Phone fields and a very long address were accepted with no format validation.*

## 3. F3 - Transfer funds

### Run 1: login rejected after a demo reset

![Run 1: login rejected after a demo reset](images/runs/image21.jpg)

*The shared demo had reset and the test user no longer existed, so the user was re-registered under a new username.*

### Run 2: steps 14 to 17 (non-numeric and empty amounts)

![Run 2: steps 14 to 17 (non-numeric and empty amounts)](images/runs/image11.jpg)

*Non-numeric and empty transfer attempts and the resulting error pages, with balances checked afterwards.*

### Run 2: steps 21 to 23 (over-balance accepted)

![Run 2: steps 21 to 23 (over-balance accepted)](images/runs/image20.jpg)

*A N10,000 transfer from an under-funded account was accepted, driving the source balance negative.*

## 4. F4 - Bill pay

### Run report header (marked PASS)

![Run report header (marked PASS)](images/runs/image22.jpg)

*The Rova AI run report header for Bill Pay, marked PASS, with the step count and duration.*

### Findings summary (part 1)

![Findings summary (part 1)](images/runs/image6.jpg)

*Confirms the valid N25 payment was recorded, plus the validation checks for empty fields, mismatched account numbers and letters in numeric fields.*

### Findings summary (part 2)

![Findings summary (part 2)](images/runs/image5.jpg)

*Defect: a negative amount was accepted and produced a successful payment that credited money back to the payer.*

## 5. F5 - Find transactions

### Rova AI step detail

![Rova AI step detail](images/runs/image18.jpg)

*Search by amount, date and date range, and the handling of empty and invalid inputs.*

## 6. F6 - Update contact info

### Findings summary

![Findings summary](images/runs/image19.jpg)

*The update persisted, but the run did not detect the post-update lockout (confirmed later by manual testing).*

## 7. F7 - Open new account and request loan

### Execution summary

![Execution summary](images/runs/image15.jpg)

*Opening a savings account and the loan scenarios: a loan was denied for insufficient funds, and an empty loan amount returned a generic internal-error page (HTTP 400) instead of a field-validation message.*

## 8. X1 - Interrupted and repeated actions

### Execution summary

![Execution summary](images/runs/image4.jpg)

*A double-submit produced only one transfer, refreshing the confirmation created no extra debit, and balances reconciled. No duplication or loss.*

## 9. X2 - Cross-screen consistency

### Execution summary

![Execution summary](images/runs/image13.jpg)

*Each account's balance on the Accounts Overview matched its Account Details page and transaction history. No mismatches.*

## 10. X3 - Unusual input and navigation

### Execution summary

![Execution summary](images/runs/image3.jpg)

*The unauthenticated REST customer endpoint returned a full customer record (SSN masked here) for an arbitrary ID - broken access control. Missing and non-numeric IDs returned inconsistent status codes (400, 404 and 500).*

## 11. E2E-1 - Account lifecycle

### Execution summary

![Execution summary](images/runs/image14.jpg)

*End-to-end journey: register, log in, update the profile and confirm persistence, then log out; direct access to the Accounts Overview while logged out was blocked. SSN masked here.*

## 12. E2E-2 - Money movement journey

### Execution summary

![Execution summary](images/runs/image12.jpg)

*End-to-end journey opening an account and moving funds, with every balance reconciled against the starting total.*

## 13. Rova AI Run History

### Run History (16 runs, part 1)

![Run History (16 runs, part 1)](images/runs/image17.jpg)

*The Rova AI Runs page header showing 16 total runs, with the most recent runs (the passed F2 re-run, the two E2E runs, and X3 and X2).*

### Run History (16 runs, part 2)

![Run History (16 runs, part 2)](images/runs/image9.jpg)

*The remaining runs: X1, F7, F6, F5, F4, the two F3 runs, the two early F2 runs, and F1.*

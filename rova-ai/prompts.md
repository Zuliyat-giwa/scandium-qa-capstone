# Rova AI Prompt Log

Tool: Rova AI (<https://app.rova.qa>).

Workspace: Pomegranate. (<https://app.rova.qa/runs>)

Url: <https://parabank.parasoft.com/parabank/index.htm>

Passwords and SSNs (\*\*\*\*\*\*\*\* / XXX-XX-XXXX) are masked based on the capstone submission guidelines.

Amounts are in Naira (₦); ParaBank displays "$", so Rova AI enters the plain number.

**Note on usernames.** The ParaBank public demo reset several times during testing, and a profile update locks the account out. A fresh username in the shadeadeyemi111x series was registered for most tests; the username actually used is recorded for each run in the Rova AI Run Records.

This log sets out, for each feature, the **testing goal** and the **expected behaviour & relevant risk** (Phase Two, A.1 and A.2) and the **goal-driven prompt** that was given to Rova AI (A.3 / B). The supporting screenshots are stored in the Autonomous Execution Evidence and Findings and Verification folders; the independent reproduction, classification and severity/priority for each finding are in the Findings and Verification table (A.7, E); the end-to-end business-outcome checks are in the End-to-End Workflow Records (D); and coverage, obstacles and counts are in Coverage and Limitations.

**Risk key:** H = High, M = Medium, L = Low, judged by how badly the issue could affect the customer's money or data.

<table>
<thead>
<tr class="header">
<th>Test ID</th>
<th>Feature</th>
<th>Testing goal</th>
<th>Expected behaviour &amp; relevant risk</th>
<th>Rova AI outcome</th>
</tr>
<tr class="odd">
<th>F1</th>
<th>Login &amp; authentication</th>
<th>Verify the login form allows a valid customer in and firmly turns every invalid attempt away. A correct username and password should open the Accounts Overview, while a wrong password, an unknown username, blank fields and several failures in a row should each be refused and never grant access.</th>
<th><p>The application should check the password against the username, show a clear error on failure, and keep the user out until the credentials are correct. Login guards every page that shows balances and moves money, so a weakness here is the most serious kind of defect.</p>
<p>Risk: High.</p>
<p>A failure exposes all of a customer's financial data.</p></th>
<th>Completed and reported a serious problem. Both a wrong password and a completely unknown username were accepted and opened the Accounts Overview. The login does not really validate credentials; only empty fields were blocked.</th>
</tr>
<tr class="header">
<th>F2</th>
<th>Registration &amp; validation</th>
<th>Verify the Register form only creates an account when the data is complete and consistent, by trying an all-empty form, each required field left blank in turn, a mismatched password with an already registered username, and odd input such as letters in the phone and zip fields and very long text in the address.</th>
<th><p>Each invalid case should show a clear, field level message and create no account, and a duplicate username should be refused. No money is involved, but weak validation lets bad or duplicate customer records in.</p>
<p>Risk: Medium. Data quality and onboarding suffer.</p></th>
<th>Could not be fully verified by Rova AI. In the first run Rova AI's own browser session crashed partway through, and in the second the Register page showed Rova AI a Cloudflare "verify you are human" challenge it could not pass. The validation cases were instead confirmed by manual testing (see the Findings table).</th>
</tr>
<tr class="odd">
<th>F3</th>
<th>Transfer funds</th>
<th>Verify that moving money between the customer's own accounts is accurate and safe. A valid ₦100 transfer should change both balances by exactly ₦100, while negative, zero, non-numeric, empty, over the balance and more than two decimal amounts should all be rejected.</th>
<th><p>A valid transfer should debit one account and credit the other by the same amount, and every invalid amount should be refused with a message and leave balances untouched. This feature moves real money.</p>
<p>Risk: High. Money could be moved incorrectly or an account driven negative.</p></th>
<th>The first run was blocked by a demo reset; the second ran but could not be fully verified and exposed clear defects. Negative, zero and over-balance transfers were all accepted (one left an account at about -₦9,584), and an amount with more than two decimals was silently rounded instead of rejected.</th>
</tr>
<tr class="header">
<th>F4</th>
<th>Bill pay</th>
<th>Verify that paying an external payee works correctly and rejects bad input. A valid ₦25 payment should debit the account and show in activity, while empty required fields, a mismatched account and a verify-account with letters in numeric fields and a negative amount should all be refused.</th>
<th><p>A valid payment should reduce the paying account and be recorded; invalid input should be blocked with clear messages. Money leaves the account to a payee.</p>
<p>Risk: High. Money could be moved incorrectly.</p></th>
<th>Marked as passed, but in doing so it reported a genuine defect. A negative amount was accepted and produced a successful "Bill Payment" that credited money back to the payer instead of being rejected.</th>
</tr>
<tr class="odd">
<th>F5</th>
<th>Find transactions</th>
<th>Verify that transaction search returns the right results and handles bad input gracefully, by searching a known transfer by amount, by date and by date range, then searching with an empty field, an invalid date format, a future date and an amount that matches nothing.</th>
<th>Valid searches should list the matching transactions, and invalid or empty searches should show a clear message rather than an error or a broken row. This is read-only. Risk: Low. Mistakes confuse the user but change no data.</th>
<th>Completed with no defects found. Valid searches returned the expected transactions and invalid inputs produced appropriate messages.</th>
</tr>
<tr class="header">
<th>F6</th>
<th>Update contact info</th>
<th>Verify that a customer can update their contact details and that the change saves without breaking anything, by changing the address, city, zip and phone, confirming the change is still there after leaving and returning, and clearing each required field to check validation.</th>
<th><p>Valid changes should save and persist on return, cleared required fields should be refused, and editing a profile should never affect the ability to log in. It touches personal data and the account's own record.</p>
<p>Risk: High. Corrupting the record could even lock the customer out.</p></th>
<th>Reported as achieved, but the run reached the 200-step limit and, importantly, it did not notice that saving a profile update actually locks the account out at the next login. That defect was caught only by manual verification.</th>
</tr>
<tr class="odd">
<th>F7</th>
<th>Open account &amp; request loan</th>
<th>Verify that opening an account and requesting a loan behave correctly, by opening a savings account funded from an existing one and checking the funding account drops accordingly, then requesting a ₦5,000 loan with a ₦500 down payment, a loan whose down payment exceeds the balance, and a loan with an empty amount.</th>
<th>A new account should appear with the correct opening balance and the funding account should decrease; loans should be approved or denied with a clear, consistent message. Money and new accounts are involved. Risk: Medium.</th>
<th>Completed; the valid cases worked, and it usefully flagged that an empty loan amount returns a generic internal-error page instead of a clear validation message. That is an inconsistency in error handling.</th>
</tr>
<tr class="header">
<th>F8</th>
<th>Logout &amp; session</th>
<th>Verify that logging out truly ends the session. After logout, opening the Accounts Overview, Transfer Funds and Update Contact Info pages directly by URL, and using the browser Back button, should reveal no account information.</th>
<th><p>Once logged out, protected pages should require a fresh login and show no data. This guards access to accounts.</p>
<p>Risk: High.</p></th>
<th>Confirmed by manual verification (the scripted session was used for the other flows). After logout the protected pages showed no data, though they returned a generic internal-error page rather than redirecting to the login screen.</th>
</tr>
<tr class="odd">
<th>X1</th>
<th>Interrupted &amp; repeated actions</th>
<th>Explore what happens when a transfer is interrupted or repeated, by starting a transfer and navigating away before submitting, submitting the same transfer twice in quick succession, and refreshing the confirmation page, watching for any transfer that is duplicated, lost, or leaves balances inconsistent.</th>
<th><p>The application should not duplicate or lose a transfer, and balances should stay consistent however the user interrupts or repeats the action.</p>
<p>Risk: High. Duplicate processing of money movements.</p></th>
<th>Completed, and the behaviour was sound. No transfer was duplicated or lost, and the balances reconciled correctly.</th>
</tr>
<tr class="header">
<th>X2</th>
<th>Cross-screen consistency</th>
<th>Check that the same balance is shown everywhere, by comparing each account's balance on the Accounts Overview against the balance on its account-details page and its transaction history.</th>
<th><p>Every screen should show the same balance for an account, and the overview total should equal the sum of the accounts.</p>
<p>Risk: High. Inconsistent figures would mislead customers' financial decisions.</p></th>
<th>Completed with no mismatch. The balances agreed across the Overview, the account details page and the history.</th>
</tr>
<tr class="odd">
<th>X3</th>
<th>Unusual input &amp; navigation</th>
<th>Probe the application with unusual input and navigation, such as special characters, very long text, leading or trailing spaces and pasted values in forms, plus opening pages in new tabs, using Back after submitting, and editing the account ID in the URL, looking for error pages, inconsistent messages, or another customer's data becoming visible.</th>
<th>The app should handle odd input without raw error pages and must never let one customer see another customer's data. Risk: High. Broken access control or data exposure.</th>
<th>Reported that an unauthenticated ParaBank web-service endpoint returned a full customer record including an SSN, and that related error responses used inconsistent status codes, a broken access control problem. The same class of issue was confirmed manually via the account ID in the URL test.</th>
</tr>
<tr class="header">
<th>E2E-1</th>
<th>Account lifecycle</th>
<th>Walk a brand new customer through their whole early journey: register the secondary user (Kamil Nowak), verify the confirmation, log out and back in, update the address and confirm it persisted, log out again, and finally check the Accounts Overview is blocked when opened directly without logging in.</th>
<th><p>Every step should succeed and, crucially, the account should stay usable from start to finish. Risk: High.</p>
<p>A broken lifecycle or a lockout denies the customer access to their account.</p></th>
<th>Navigated the whole sequence and reported it achieved, but the real business outcome failed. After the profile update the account could no longer be logged into, so the lifecycle is actually broken (confirmed by a manual re-login).</th>
</tr>
<tr class="odd">
<th>E2E-2</th>
<th>Money movement</th>
<th>Follow a realistic money movement journey end to end: open a new checking account, transfer ₦75 into it, pay a ₦20 bill from it, locate each of those transactions via Find Transactions, and reconcile every final balance against the starting balances plus or minus each transaction.</th>
<th><p>Each step should post correctly and all balances should reconcile exactly, with every transaction findable afterwards.</p>
<p>Risk: High. Money mis-tracked across accounts.</p></th>
<th>Completed, and the business outcome was verified. The balances reconciled and the bill payment was persisted and findable (independently confirmed).</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

## Full prompt text (as entered)

**F1:** "Go to https://parabank.parasoft.com/parabank/index.htm. Test the login form. Log in with username shadeadeyemi1116 and password \*\*\*\*\*\*\*\* and confirm the Accounts Overview page loads. Then test: a wrong password, a username that does not exist, an empty username, an empty password, both fields empty, and five failed attempts in a row. Check that each failure shows a clear error message and never grants access. Report any unexpected behaviour with evidence."

**F2:** "On ParaBank, open the Register page. Test submitting the form with all fields empty, with each required field left empty one at a time, with mismatched password and confirm password, with an already-registered username, and with unusual input such as letters in the phone and zip code fields or very long text in the address field. Verify each case shows a clear validation message and does not create an account. Report any inconsistencies."

**F3:** "Log in to ParaBank as shadeadeyemi1117 / \*\*\*\*\*\*\*\*. Note all account balances on Accounts Overview. Transfer ₦100 between two of the user's accounts and verify both balances change by exactly ₦100. Then try transferring a negative amount, zero, a non-numeric value, an empty amount, an amount larger than the available balance, and an amount with more than two decimal places. Verify whether the application rejects invalid transfers and whether any balance changes incorrectly. Report any discrepancies with before-and-after evidence. (Amounts are given in Naira; ParaBank displays them with a $ sign, so ₦100 means entering 100.)"

**F4:** "Log in to ParaBank as shadeadeyemi1119 / \*\*\*\*\*\*\*\*. Open Bill Pay. Submit a valid payment of ₦25 to payee Chinedu Okafor, address 8 Awolowo Road, Ikoyi, city Lagos, state Lagos, zip 101233, phone 08023341987, and verify the confirmation and the balance change. Then test empty required fields, mismatched account number and verify account number, letters in numeric fields, and a negative amount. Verify validation messages are clear and no invalid payment is accepted. (Amounts are given in Naira.)"

**F5:** "Log in to ParaBank as shadeadeyemi1121 / \*\*\*\*\*\*\*\*. Make one transfer of ₦50, then use Find Transactions to search for it by amount, by date, and by date range. Then search with an empty field, an invalid date format, a future date, and an amount that matches nothing. Verify correct results appear for valid searches and clear messages appear for invalid ones. (Amounts are given in Naira.)"

**F6:** "Log in to ParaBank as shadeadeyemi1121 / \*\*\*\*\*\*\*\*. Open Update Contact Info. Change the address to 5 Obafemi Awolowo Way, the city to Ikeja, the zip code to 100271, and the phone to 08127734580, save, then leave the page and return to confirm the changes were kept. Then test clearing each required field and saving. Verify validation messages appear and that saved data matches what was entered."

**F7:** "Log in to ParaBank as shadeadeyemi1125 / \*\*\*\*\*\*\*\*. Open a new savings account funded from an existing account and verify it appears on Accounts Overview with a correct balance, and that the funding account decreased accordingly. Then request a loan of ₦5000 with a ₦500 down payment, and separately a loan with a down payment larger than the available balance, and an empty loan amount. Record the approval or denial messages and check they are clear and consistent. (Amounts are given in Naira.)"

**F8:** "Log in to ParaBank as shadeadeyemi1119 / \*\*\*\*\*\*\*\*, then log out. After logout, try opening the Accounts Overview, Transfer Funds, and Update Contact Info pages directly by URL, and use the browser back button. Verify that no account information is shown without logging in again." (Executed via manual verification; see Rova AI Run Records.)

**X1:** "Log in to ParaBank as shadeadeyemi1126 / \*\*\*\*\*\*\*\*. Start a funds transfer and navigate away before submitting, then return. Submit the same transfer twice quickly. Refresh the confirmation page. Check whether any action is duplicated, lost, or produces inconsistent balances. (Amounts are in Naira.)"

**X2:** "Log in to ParaBank as shadeadeyemi1127 / \*\*\*\*\*\*\*\*. Compare each account's balance on Accounts Overview with the balance shown on its account details page and the transaction history. Report any mismatch between related screens."

**X3:** "Explore ParaBank freely as shadeadeyemi1128 / \*\*\*\*\*\*\*\*. Try special characters, very long text, leading and trailing spaces, and copy-pasted values in forms. Try unexpected navigation such as opening pages in a new tab, using the back button after submitting forms, and editing account IDs in the URL. Report any error pages, inconsistent messages, or data from other accounts becoming visible."

**E2E-1:** "On ParaBank, register a new user with first name Kamil, last name Nowak, address 27 Aminu Kano Crescent, Wuse 2, city Abuja, state FCT, zip 904101, phone 09061528847, SSN XXX-XX-XXXX, username kamilnowak1116, password \*\*\*\*\*\*\*\*. Verify the registration confirmation. Log out and log in again with the same credentials. Update the address to 15 Allen Avenue, Ikeja, Lagos, zip 100271 and save. Leave the page, return, and verify the change was kept. Log out. Then open the Accounts Overview URL directly and verify access is blocked without logging in."

**E2E-2:** "Log in to ParaBank as shadeadeyemi1129 / \*\*\*\*\*\*\*\*. Record all balances. Open a new checking account funded from an existing account. Transfer ₦75 from the original account to the new account. Pay a ₦20 bill from the new account to payee Chinedu Okafor, 8 Awolowo Road, Ikoyi, Lagos, Lagos, zip 101233, phone 08023341987. Use Find Transactions to locate each of these transactions. Return to Accounts Overview and verify every final balance equals the starting balance plus or minus each transaction. Report any step where the numbers do not add up. (Amounts are in Naira.)"

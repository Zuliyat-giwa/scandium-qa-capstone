# ParaBank bug report

13 defects, found 16 to 27 November 2026 on the public ParaBank demo. Every one was reproduced before it was logged. All are open.

ParaBank shows a dollar sign on screen. Amounts in the reports are in Naira (N) with the same figures.

| Bug ID | Description | Severity | Priority |
|---|---|---|---|
| [PARA-001](#para-001) | Login accepts any non-empty credentials and grants access to another customer's account | Critical | P1 |
| [PARA-002](#para-002) | Updating Contact Info permanently locks the user out of the account | Critical | P1 |
| [PARA-003](#para-003) | Broken access control: one customer can view another customer's account via the URL (IDOR) | Critical | P1 |
| [PARA-004](#para-004) | Administration page is publicly accessible without authentication | Critical | P1 |
| [PARA-005](#para-005) | Funds transfer accepts a negative amount and reverses the transfer | High | P2 |
| [PARA-006](#para-006) | Funds transfer accepts an amount larger than the available balance (overdraft) | High | P2 |
| [PARA-007](#para-007) | Bill Pay accepts a negative amount and credits the payer | High | P2 |
| [PARA-008](#para-008) | Invalid input and post-logout access show a generic internal-error page | Medium | P2 |
| [PARA-009](#para-009) | Funds transfer accepts a zero amount with a success message | Low | P3 |
| [PARA-010](#para-010) | Funds transfer accepts more than two decimal places and silently rounds | Low | P3 |
| [PARA-011](#para-011) | Empty loan amount returns a generic internal error after a long delay | Low | P3 |
| [PARA-012](#para-012) | Customer Care form accepts an invalid email and letters in the phone field | Low | P4 |
| [PARA-013](#para-013) | Products and Locations menu links leave the banking site via insecure http URLs | Low | P4 |

## PARA-001

**Login accepts any non-empty credentials and grants access to another customer's account**

Severity: Critical. Priority: P1. Status: Open.

**Steps to reproduce**

1. Open ParaBank.
2. Enter any username with a wrong password, or a username that does not exist, plus any non-empty password.
3. Submit.

**Expected result:** Login is rejected with a clear error and no access is granted.

**Actual result:** The Accounts Overview opens, authenticated as a different customer (for example 'a a'), with real balances. Reproduced 5+ times.

![PARA-001 evidence](../rova-ai/images/findings/image10.jpg)

## PARA-002

**Updating Contact Info permanently locks the user out of the account**

Severity: Critical. Priority: P1. Status: Open.

**Steps to reproduce**

1. Register or log in.
2. Open Update Contact Info, change any field and save.
3. Log out.
4. Log in again with the same correct password.

**Expected result:** Login succeeds and the profile change persists.

**Actual result:** 'Error! The username and password could not be verified.' The update request sends empty username and password in the URL, overwriting the stored credentials. Reproduced cleanly and in the E2E-1 journey.

![PARA-002 evidence](../rova-ai/images/findings/image41.jpg)

## PARA-003

**Broken access control: one customer can view another customer's account via the URL (IDOR)**

Severity: Critical. Priority: P1. Status: Open.

**Steps to reproduce**

1. Log in as customer A.
2. Open activity.htm?id=&lt;an account number belonging to customer B&gt;.

**Expected result:** Access is denied and only the owner's accounts are visible.

**Actual result:** Customer B's account type, balance and activity are displayed to customer A.

![PARA-003 evidence](../rova-ai/images/findings/image59.jpg)

## PARA-004

**Administration page is publicly accessible without authentication**

Severity: Critical. Priority: P1. Status: Open.

**Steps to reproduce**

1. Without logging in, open https://parabank.parasoft.com/parabank/admin.htm (also linked as 'Admin Page' in the left menu).

**Expected result:** The admin page requires authentication and an admin role, and is not reachable by anonymous users.

**Actual result:** The Administration page opens for anyone with no login, exposing Database Initialize and Clean, JMS Service Shutdown, and the Data Access Mode controls.

![PARA-004 evidence](images/para-004.jpg)

## PARA-005

**Funds transfer accepts a negative amount and reverses the transfer**

Severity: High. Priority: P2. Status: Open.

**Steps to reproduce**

1. Log in.
2. Open Transfer Funds.
3. Enter amount -100 between two of your accounts.
4. Submit.

**Expected result:** The negative amount is rejected with a validation message.

**Actual result:** 'Transfer Complete! -$100.00 ...' is shown, and N100 is moved from the destination back to the source.

![PARA-005 evidence](../rova-ai/images/findings/image13.jpg)

## PARA-006

**Funds transfer accepts an amount larger than the available balance (overdraft)**

Severity: High. Priority: P2. Status: Open.

**Steps to reproduce**

1. Log in to an account holding N415.50.
2. Transfer 10000 to another of your accounts.
3. Submit.

**Expected result:** The transfer is rejected for insufficient funds and balances are unchanged.

**Actual result:** 'Transfer Complete!' is shown and the source balance becomes -N9,584.50.

![PARA-006 evidence](../rova-ai/images/findings/image21.jpg)

## PARA-007

**Bill Pay accepts a negative amount and credits the payer**

Severity: High. Priority: P2. Status: Open.

**Steps to reproduce**

1. Log in.
2. Open Bill Pay.
3. Enter payee details and amount -25.
4. Send Payment.

**Expected result:** The negative amount is rejected and no payment is made.

**Actual result:** 'Bill Payment ... $-25.00 ... successful' is shown; N25 is credited back to the paying account, with two -$25 rows in activity.

![PARA-007 evidence](../rova-ai/images/findings/image33.jpg)

## PARA-008

**Invalid input and post-logout access show a generic internal-error page**

Severity: Medium. Priority: P2. Status: Open.

**Steps to reproduce**

1. Submit a transfer or loan with an empty or non-numeric amount; or
2. after logging out, open overview.htm, transfer.htm or updateprofile.htm directly.

**Expected result:** Clear field validation is shown, and protected pages redirect to login.

**Actual result:** 'Error! An internal error has occurred and has been logged.' (HTTP 500 or 400). No data is exposed, but it is unhelpful and inconsistent.

![PARA-008 evidence](../rova-ai/images/findings/image48.jpg)

## PARA-009

**Funds transfer accepts a zero amount with a success message**

Severity: Low. Priority: P3. Status: Open.

**Steps to reproduce**

1. Log in.
2. Transfer amount 0.
3. Submit.

**Expected result:** The transfer is rejected, or is a no-op with a message.

**Actual result:** 'Transfer Complete! $0.00 ...' is shown as a success.

![PARA-009 evidence](../rova-ai/images/findings/image6.jpg)

## PARA-010

**Funds transfer accepts more than two decimal places and silently rounds**

Severity: Low. Priority: P3. Status: Open.

**Steps to reproduce**

1. Log in.
2. Transfer amount 100.555.
3. Submit.

**Expected result:** The amount is rejected with a 'two decimal places' validation message.

**Actual result:** The amount is accepted and silently rounded (for example to $100.56).

![PARA-010 evidence](../rova-ai/images/findings/image24.jpg)

## PARA-011

**Empty loan amount returns a generic internal error after a long delay**

Severity: Low. Priority: P3. Status: Open.

**Steps to reproduce**

1. Log in.
2. Open Request Loan with an empty amount and a down payment.
3. Apply.

**Expected result:** A clear field validation message is shown.

**Actual result:** After about 41 seconds: 'Error! An internal error has occurred and has been logged.' Loan requests are also slow (about 21 to 41 seconds).

![PARA-011 evidence](../rova-ai/images/findings/image17.jpg)

## PARA-012

**Customer Care form accepts an invalid email and letters in the phone field**

Severity: Low. Priority: P4. Status: Open.

**Steps to reproduce**

1. Open the Customer Care page (contact.htm).
2. Enter a name, an email with no @ such as notanemail, letters in Phone such as abcdefg, and a message.
3. Click Send to Customer Care.

**Expected result:** An invalid email and a non-numeric phone are rejected with a validation message.

**Actual result:** The form accepts the invalid values and returns 'Thank you ... a Customer Care Representative will be contacting you.' Only empty fields are validated, not formats.

![PARA-012 evidence](images/para-012.jpg)

## PARA-013

**Products and Locations menu links leave the banking site via insecure http URLs**

Severity: Low. Priority: P4. Status: Open.

**Steps to reproduce**

1. On any page, find the Products and Locations links in the left menu.
2. Click one, or inspect its href.

**Expected result:** Banking navigation stays within the app and uses HTTPS.

**Actual result:** Products links to http://www.parasoft.com/jsp/products.jsp and Locations to http://www.parasoft.com/jsp/pr/contacts.jsp, taking the user off the banking site over insecure http.

![PARA-013 evidence](images/para-013.jpg)

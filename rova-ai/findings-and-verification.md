# Findings and Verification Evidence (Rova AI)

Each screenshot below is an independent manual reproduction, carried out in a separate, isolated browser session, of a case that Rova AI reported or that was probed during testing. They are grouped by test. Amounts are in Naira (N); passwords and SSNs are masked. The classification, severity and priority for each finding are in the Findings and Verification table; the Rova AI run captures are in the Autonomous Execution Evidence document.

# F1: Login and authentication

### F1: Login and authentication: wrong password

![F1: Login and authentication: wrong password](images/findings/image10.jpg)

### F1: Login and authentication: nonexistent user

![F1: Login and authentication: nonexistent user](images/findings/image10.jpg)

### F1: Login and authentication: empty username

![F1: Login and authentication: empty username](images/findings/image7.jpg)

### F1: Login and authentication: empty password

![F1: Login and authentication: empty password](images/findings/image7.jpg)

### F1: Login and authentication: both empty

![F1: Login and authentication: both empty](images/findings/image26.jpg)

### F1: Login and authentication: valid login own accounts

![F1: Login and authentication: valid login own accounts](images/findings/image10.jpg)

### F1: Login and authentication: random user granted access

![F1: Login and authentication: random user granted access](images/findings/image10.jpg)

### F1: Login and authentication: reregister 1116 result

![F1: Login and authentication: reregister 1116 result](images/findings/image53.jpg)

### F1: Login and authentication: wrong password after reregister

![F1: Login and authentication: wrong password after reregister](images/findings/image55.jpg)

### F1: Login and authentication: random user after reregister

![F1: Login and authentication: random user after reregister](images/findings/image55.jpg)

### F1: Login and authentication: wrong password later state

![F1: Login and authentication: wrong password later state](images/findings/image11.jpg)

### F1: Login and authentication: random user later state

![F1: Login and authentication: random user later state](images/findings/image11.jpg)

# F2: Registration and validation

### F2: Registration and validation: all empty

![F2: Registration and validation: all empty](images/findings/image31.jpg)

### F2: Registration and validation: missing first name

![F2: Registration and validation: missing first name](images/findings/image4.jpg)

### F2: Registration and validation: missing ssn

![F2: Registration and validation: missing ssn](images/findings/image5.jpg)

### F2: Registration and validation: password mismatch

![F2: Registration and validation: password mismatch](images/findings/image12.jpg)

### F2: Registration and validation: duplicate username

![F2: Registration and validation: duplicate username](images/findings/image8.jpg)

### F2: Registration and validation: letters phone zip

![F2: Registration and validation: letters phone zip](images/findings/image2.jpg)

### F2: Registration and validation: long address

![F2: Registration and validation: long address](images/findings/image1.jpg)

### F2: Registration and validation: duplicate retry

![F2: Registration and validation: duplicate retry](images/findings/image16.jpg)

### F2: Registration and validation: unique retry

![F2: Registration and validation: unique retry](images/findings/image9.jpg)

### F2: Registration and validation: long address retry

![F2: Registration and validation: long address retry](images/findings/image15.jpg)

# F3: Transfer funds

### F3: Transfer funds: balances before

![F3: Transfer funds: balances before](images/findings/image14.jpg)

### F3: Transfer funds: primary login after reset

![F3: Transfer funds: primary login after reset](images/findings/image11.jpg)

### F3: Transfer funds: valid 100

![F3: Transfer funds: valid 100](images/findings/image3.jpg)

### F3: Transfer funds: negative

![F3: Transfer funds: negative](images/findings/image13.jpg)

### F3: Transfer funds: zero

![F3: Transfer funds: zero](images/findings/image6.jpg)

### F3: Transfer funds: non numeric

![F3: Transfer funds: non numeric](images/findings/image17.jpg)

### F3: Transfer funds: empty

![F3: Transfer funds: empty](images/findings/image17.jpg)

### F3: Transfer funds: over balance

![F3: Transfer funds: over balance](images/findings/image21.jpg)

### F3: Transfer funds: three decimals

![F3: Transfer funds: three decimals](images/findings/image24.jpg)

# F4: Bill pay

### F4: Bill pay: balance before

![F4: Bill pay: balance before](images/findings/image23.jpg)

### F4: Bill pay: valid 25

![F4: Bill pay: valid 25](images/findings/image18.jpg)

### F4: Bill pay: negative

![F4: Bill pay: negative](images/findings/image33.jpg)

### F4: Bill pay: mismatch account

![F4: Bill pay: mismatch account](images/findings/image25.jpg)

### F4: Bill pay: letters amount

![F4: Bill pay: letters amount](images/findings/image19.jpg)

### F4: Bill pay: empty payee name

![F4: Bill pay: empty payee name](images/findings/image30.jpg)

### F4: Bill pay: account activity

![F4: Bill pay: account activity](images/findings/image34.jpg)

# F5: Find transactions

### F5: Find transactions: by amount 25

![F5: Find transactions: by amount 25](images/findings/image27.jpg)

### F5: Find transactions: by date today

![F5: Find transactions: by date today](images/findings/image20.jpg)

### F5: Find transactions: by date range

![F5: Find transactions: by date range](images/findings/image20.jpg)

### F5: Find transactions: empty amount

![F5: Find transactions: empty amount](images/findings/image29.jpg)

### F5: Find transactions: empty date

![F5: Find transactions: empty date](images/findings/image22.jpg)

### F5: Find transactions: invalid date format

![F5: Find transactions: invalid date format](images/findings/image28.jpg)

### F5: Find transactions: future date

![F5: Find transactions: future date](images/findings/image32.jpg)

### F5: Find transactions: unmatched amount

![F5: Find transactions: unmatched amount](images/findings/image32.jpg)

# F6: Update contact info

### F6: Update contact info: lockout check, login before update

![F6: Update contact info: lockout check, login before update](images/findings/image36.jpg)

*Clean before and after login check showing that saving a profile update locks the account out.*

### F6: Update contact info: lockout check, login for update

![F6: Update contact info: lockout check, login for update](images/findings/image36.jpg)

### F6: Update contact info: lockout check, profile updated

![F6: Update contact info: lockout check, profile updated](images/findings/image39.jpg)

### F6: Update contact info: lockout check, login after update

![F6: Update contact info: lockout check, login after update](images/findings/image41.jpg)

### F6: Update contact info: valid update (second test user)

![F6: Update contact info: valid update (second test user)](images/findings/image39.jpg)

### F6: Update contact info: revisit after update (second test user)

![F6: Update contact info: revisit after update (second test user)](images/findings/image40.jpg)

### F6: Update contact info: empty first name (second test user)

![F6: Update contact info: empty first name (second test user)](images/findings/image37.jpg)

### F6: Update contact info: empty city (second test user)

![F6: Update contact info: empty city (second test user)](images/findings/image38.jpg)

### F6: Update contact info: empty zip code (second test user)

![F6: Update contact info: empty zip code (second test user)](images/findings/image35.jpg)

### F6: Update contact info: overview after profile update (second test user)

![F6: Update contact info: overview after profile update (second test user)](images/findings/image43.jpg)

### F6: Update contact info: valid update

![F6: Update contact info: valid update](images/findings/image39.jpg)

### F6: Update contact info: revisit after update

![F6: Update contact info: revisit after update](images/findings/image40.jpg)

### F6: Update contact info: empty first name

![F6: Update contact info: empty first name](images/findings/image37.jpg)

### F6: Update contact info: empty city

![F6: Update contact info: empty city](images/findings/image38.jpg)

### F6: Update contact info: empty zip code

![F6: Update contact info: empty zip code](images/findings/image35.jpg)

# F7: Open account and request loan

### F7: Open account and request loan: open savings

![F7: Open account and request loan: open savings](images/findings/image42.jpg)

### F7: Open account and request loan: overview after open

![F7: Open account and request loan: overview after open](images/findings/image56.jpg)

### F7: Open account and request loan: loan 5000 down payment 500

![F7: Open account and request loan: loan 5000 down payment 500](images/findings/image45.jpg)

### F7: Open account and request loan: loan down payment over balance

![F7: Open account and request loan: loan down payment over balance](images/findings/image54.jpg)

### F7: Open account and request loan: loan empty amount

![F7: Open account and request loan: loan empty amount](images/findings/image17.jpg)

### F7: Open account and request loan: rova user 1125 overview

![F7: Open account and request loan: rova user 1125 overview](images/findings/image44.jpg)

### F7: Open account and request loan: rova user 1125 activity 29883

![F7: Open account and request loan: rova user 1125 activity 29883](images/findings/image46.jpg)

# F8: Logout and session

### F8: Logout and session: after logout

![F8: Logout and session: after logout](images/findings/image47.jpg)

### F8: Logout and session: direct overview

![F8: Logout and session: direct overview](images/findings/image48.jpg)

### F8: Logout and session: direct transfer

![F8: Logout and session: direct transfer](images/findings/image48.jpg)

### F8: Logout and session: direct updateprofile

![F8: Logout and session: direct updateprofile](images/findings/image48.jpg)

### F8: Logout and session: direct activity

![F8: Logout and session: direct activity](images/findings/image50.jpg)

### F8: Logout and session: back button

![F8: Logout and session: back button](images/findings/image51.jpg)

# Account Overview HTTP 500 after a profile update

### Account Overview HTTP 500 check: shadeadeyemi1119

![Account Overview HTTP 500 check: shadeadeyemi1119](images/findings/image52.jpg)

*After a profile update, this user's Accounts Overview returns an internal error (HTTP 500). User shadeadeyemi1119.*

### Account Overview HTTP 500 check: shadeadeyemi1120

![Account Overview HTTP 500 check: shadeadeyemi1120](images/findings/image11.jpg)

*After a profile update, this user's Accounts Overview returns an internal error (HTTP 500). User shadeadeyemi1120.*

### Account Overview HTTP 500 check: shadeadeyemi1121

![Account Overview HTTP 500 check: shadeadeyemi1121](images/findings/image41.jpg)

*After a profile update, this user's Accounts Overview returns an internal error (HTTP 500). User shadeadeyemi1121.*

### Account Overview HTTP 500 check: shadeadeyemi1122

![Account Overview HTTP 500 check: shadeadeyemi1122](images/findings/image11.jpg)

*After a profile update, this user's Accounts Overview returns an internal error (HTTP 500). User shadeadeyemi1122.*

# X1: Interrupted and repeated actions

### X1: Interrupted and repeated actions: refresh confirmation

![X1: Interrupted and repeated actions: refresh confirmation](images/findings/image49.jpg)

# X2: Cross-screen consistency

### X2: Cross-screen consistency: account details

![X2: Cross-screen consistency: account details](images/findings/image58.jpg)

# X3: Unusual input and navigation

### X3: Unusual input and navigation: other customer account 29217

![X3: Unusual input and navigation: other customer account 29217](images/findings/image59.jpg)

### X3: Unusual input and navigation: other customer account 29883

![X3: Unusual input and navigation: other customer account 29883](images/findings/image57.jpg)

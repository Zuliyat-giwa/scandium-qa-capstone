# **End-to-End Workflow Records**

Amounts are in Naira (₦). ParaBank shows a dollar sign, so direct quotes keep the "$". Each workflow below shows the Rova AI run and an independent check of whether it actually worked, with screenshots.

## E2E-1: Account lifecycle (secondary user, Kamil Nowak)

**Goal:** Take a brand-new customer through their whole early journey and make sure the account stays usable the whole way. Register the user, confirm the registration, log out and back in, update an address and check it saved, log out again, and confirm that a protected page cannot be opened without logging in.

**Prompt given to Rova AI:**

> *"On ParaBank, register a new user with first name Kamil, last name Nowak, address 27 Aminu Kano Crescent, Wuse 2, city Abuja, state FCT, zip 904101, phone 09061528847, SSN XXX-XX-XXXX, username kamilnowak1116, password \*\*\*\*\*\*\*\*. Verify the registration confirmation. Log out and log in again with the same credentials. Update the address to 15 Allen Avenue, Ikeja, Lagos, zip 100271 and save. Leave the page, return, and verify the change was kept. Log out. Then open the Accounts Overview URL directly and verify access is blocked without logging in."*

**What Rova AI did** (goal achieved, 13 steps, 55.4 seconds): It registered kamilnowak1116 and opened account 31881 with a ₦5,000.00 balance, then logged out and back in without any trouble. It changed the address to 15 Allen Avenue, Ikeja, Lagos, 100271 and saw the "Profile Updated" confirmation, and the change was still there after it navigated away and came back. It then logged out and opened the Accounts Overview page directly, twice. Each time the page returned "Error! An internal error has occurred and has been logged" with no account data on show.

**What the independent check found:** Rova AI followed the order in the prompt, which had it log in before the update and never again afterwards, so from its point of view every step passed. The real test is logging back in after the update, and that is where it breaks. Signing in as kamilnowak1116 with the correct password after the profile change returns "Error! The username and password could not be verified." The account is locked out. This is the same defect seen in F6, where the update request sends empty username and password values in the query string and those overwrite the stored credentials.

**Business outcome:** Not met. Although Rova AI reported the goal as achieved, the account can no longer be used once the profile has been updated.

**Obstacles:** None with the navigation itself. The failure only shows up when you log in after the update, which the scripted step order never did.

### E2E-1 verification: login after the profile update

![E2E-1 verification: login after the profile update](images/end-to-end/image1.jpg)

*Signing in as kamilnowak1116 with the correct password after the update is rejected with "The username and password could not be verified", so the account is locked out.*

##

##

## E2E-2: Money movement journey (primary user, shadeadeyemi1129)

**Goal:** Follow a realistic money-movement journey from start to finish and confirm the figures reconcile. Log in, record the opening balances, open a new checking account, move ₦75 into it, pay a ₦20 bill from it, find each of those transactions again, and check that every closing balance matches the opening balance adjusted for each transaction.

**Prompt given to Rova AI:**

> *"Log in to ParaBank as shadeadeyemi1129 / \*\*\*\*\*\*\*\*. Record all balances. Open a new checking account funded from an existing account. Transfer ₦75 from the original account to the new account. Pay a ₦20 bill from the new account to payee Chinedu Okafor, 8 Awolowo Road, Ikoyi, Lagos, Lagos, zip 101233, phone 08023341987. Use Find Transactions to locate each of these transactions. Return to Accounts Overview and verify every final balance equals the starting balance plus or minus each transaction. Report any step where the numbers do not add up. (Amounts are in Naira.)"*

**What Rova AI did** (goal achieved, 65 steps, 426.1 seconds): Starting from account 13455 with ₦1,000.00, it opened new checking accounts and made several transfers. It opened more than one account and made extra transfers while it explored, then paid a ₦20 bill to Chinedu Okafor from a new account. It located the transactions through Find Transactions and reconciled every balance, ending with 13455 at ₦700.00, 14121 at ₦50.00, 14232 at ₦105.00 and 16008 at ₦105.00, a total of ₦960.00. It even showed the arithmetic for each account, for example 14232 as 0 + 50 + 75 - 20 = 105.

**What the independent check found:** The final Accounts Overview for shadeadeyemi1129 matched Rova AI exactly: 13455 at ₦700.00, 14121 at ₦50.00, 14232 at ₦105.00, 16008 at ₦105.00, total ₦960.00. The ₦20 bill payment had persisted, because a Find Transactions search on account 14232 by amount 20 returned "Bill Payment to Chinedu Okafor $20.00". One thing worth noting about Find Transactions is that a by-amount search only looks at the account chosen in the dropdown, so searching the wrong account returns an empty table with no message. That is a usability weakness, which also showed up in F5, rather than a data error.

**Business outcome:** Met. The balances reconcile and the bill payment is saved and easy to find again.

**Obstacles:** Rova AI opened extra accounts and made extra transfers beyond the scripted steps, which made the reconciliation more involved but did not break it. A transient network error happened once during manual verification, which was an environment issue rather than an application fault.

### E2E-2 verification: final Accounts Overview

![E2E-2 verification: final Accounts Overview](images/end-to-end/image2.jpg)

*The final Accounts Overview for shadeadeyemi1129 matches the balances Rova AI reported, totalling ₦960.00.*

###

###

###

###

###

### E2E-2 verification: bill payment found on account 14232

![E2E-2 verification: bill payment found on account 14232](images/end-to-end/image4.jpg)

*A Find Transactions search on account 14232 by amount 20 returns the ₦20 bill payment to Chinedu Okafor, so the payment persisted.*

### E2E-2 verification: bill payment search by amount

![E2E-2 verification: bill payment search by amount](images/end-to-end/image3.jpg)

*Finding the ₦20 bill payment by amount in Find Transactions.*

###

###

###

### E2E-2 verification: transfer found by amount

![E2E-2 verification: transfer found by amount](images/end-to-end/image3.jpg)

*Finding the ₦75 transfer by amount in Find Transactions.*

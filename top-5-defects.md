# Top 5 Defects — ParaBank Account Operations & Money Movement

---

## Defect 1 — Broken Authorization: Funds can be transferred using another account's context via API

**Severity:** Critical
**Priority:** P1 (Highest)

**Description**
The Transfer Funds endpoint does not verify that the authenticated session actually owns the source ("from") account specified in the request. By capturing a normal transfer request and replacing the source account ID with another user's account ID while keeping the current session/authentication, funds can be moved out of an account that does not belong to the logged-in user. This is a broken-authorization (IDOR) issue and represents the most severe risk identified, since it directly threatens fund integrity between customers.

**Preconditions**
- Two ParaBank accounts exist, belonging to two different users (Account A – attacker, Account B – victim).
- Attacker is authenticated as the owner of Account A.
- Attacker knows or has obtained Account B's account ID.

**Steps to Reproduce**
1. Log in as the owner of Account A.
2. Perform a normal transfer via the UI and capture the request via DevTools/Postman.
3. Modify the request so the source account ID is Account B's, while keeping Account A's session/authentication.
4. Send the modified request.
5. Check Account B's balance and transaction history.

**Expected Result**
The request is rejected (e.g. 403 Forbidden) since the authenticated user does not own the specified source account.

**Actual Result**
The request is accepted and processed; funds move out of an account the authenticated session does not own.

**Relevant Request/Response Details**
Endpoint pattern observed: `POST /parabank/services_proxy/bank/...` accepting the source account as a request parameter without cross-checking it against the authenticated session's owned accounts.

---

## Defect 2 — Broken Authorization: Another account's bill pay / transaction data can be viewed via API

**Severity:** Critical
**Priority:** P1

**Description**
Bill Pay and account-related data can be retrieved for an account that does not belong to the authenticated session, by directly calling the API with another account's ID. This is an information-disclosure counterpart to Defect 1 — read access is not scoped to the authenticated user's own accounts either, exposing another customer's financial activity.

**Preconditions**
- Two ParaBank accounts exist, belonging to two different users (Account A, Account B).
- Attacker is authenticated as the owner of Account A.
- Attacker knows or can guess Account B's account ID.

**Steps to Reproduce**
1. Log in as the owner of Account A.
2. Identify the API endpoint used to retrieve bill pay / account data (via DevTools while using the feature normally on Account A).
3. Replay the same request in Postman, substituting Account B's account ID, while authenticated as Account A.
4. Observe the response.

**Expected Result**
The request should be rejected, since the authenticated user does not own Account B.

**Actual Result**
Account B's bill pay / transaction data is returned to the session authenticated as Account A's owner.

**Relevant Request/Response Details**
API returns account/bill-pay data keyed only by the account ID passed in the request, with no server-side ownership check against the session.

---

## Defect 3 — Business logic: Transfers and bill payments accepted for invalid amounts (negative, zero, or exceeding balance)

**Severity:** High
**Priority:** P1

**Description**
Both the Transfer Funds and Bill Pay workflows accept amounts that should be rejected by basic banking business rules: amounts greater than the available balance, and negative or zero amounts. Accepting these can leave account balances in an inconsistent or negative state, and a negative-amount transfer effectively reverses the direction of a transaction without an explicit reversal flow.

**Preconditions**
- A registered account with a known balance.

**Steps to Reproduce**
1. Log in and open Transfer Funds (or Bill Pay).
2. Enter an amount greater than the current account balance and submit.
3. Repeat with an amount of 0.
4. Repeat with a negative amount (e.g. -100).
5. Check the resulting balance and transaction history after each attempt.

**Expected Result**
Each of these submissions should be rejected with a clear validation message, and the balance/history should remain unchanged.

**Actual Result**
One or more of these invalid amounts is accepted; the transaction is processed and reflected in the balance/history as if it were valid.

**Relevant Request/Response Details**
No server-side range/sign validation was observed on the amount field for these endpoints; UI-level validation (where present) can be bypassed by sending the request directly.

---

## Defect 4 — Data integrity: Bill Pay accepts invalid/incomplete payee data

**Severity:** Medium
**Priority:** P2

**Description**
The Bill Pay form's client-side validation does not consistently prevent invalid payee data (e.g. empty required fields or malformed values) from being submitted, and in some cases such payments are still processed. This risks creating payment records with unusable or incorrect payee information.

**Preconditions**
- A registered account eligible to use Bill Pay.

**Steps to Reproduce**
1. Open Bill Pay.
2. Leave one or more required payee fields empty, or enter malformed data (e.g. non-numeric account number).
3. Submit the payment.
4. Check whether the payment is processed and how it appears in transaction history.

**Expected Result**
The form should block submission until all payee fields are valid and complete.

**Actual Result**
The payment is submitted and/or processed despite invalid or incomplete payee data.

**Relevant Request/Response Details**
Validation gaps were observed both at the UI layer and were not consistently enforced when the request was sent directly to the backend.

---

## Defect 5 — Inconsistency between UI-reported result and actual backend state

**Severity:** Medium
**Priority:** P1

**Description**
In some cases, the UI displays an error message for a transfer or bill payment, but the operation is actually processed on the backend (balance and/or transaction history change) — or the reverse occurs. This is a serious trust and usability issue for a banking application: a customer relying on the UI's message could either believe a failed payment succeeded, or retry a payment that already went through (leading to a potential duplicate), such as when the Pay/Transfer button is double-clicked.

**Preconditions**
- A registered account with a known balance and access to transaction history.

**Steps to Reproduce**
1. Perform a transfer or bill payment through the UI.
2. Note the result message shown by the UI (success or error).
3. Independently check the account balance and transaction history (or query the backend directly) to confirm what actually happened.
4. Repeat with a rapid double-click/double-submission of the Pay/Transfer action.

**Expected Result**
The UI-reported result should always match the actual backend state; a double-submitted action should be processed at most once.

**Actual Result**
At least one case was observed where the UI result did not match the backend state, and/or a double-clicked action was not safely deduplicated.

**Relevant Request/Response Details**
Discrepancy identified by comparing the UI's displayed outcome against the account's actual balance/transaction history and/or the raw API response for the same action.

---

## Release Recommendation

Based on these findings — particularly the two broken-authorization (IDOR) issues in Defects 1 and 2, which allow one authenticated user to move funds from and view financial data belonging to another account — this module is **not recommended for release to production** in its current state. These authorization gaps represent a direct threat to customer fund safety and data confidentiality and should be treated as release blockers, alongside the business-logic validation gaps in Defect 3, until fixed and re-verified.

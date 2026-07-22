# Test Execution Summary — ParaBank Account Operations & Money Movement

A concise list of the key exploratory scenarios executed, organized by area, with their outcome.

## Fund Transfers

| # | Scenario | Result | Notes |
|---|---|---|---|
| 1 | Transfer an amount greater than the available balance | **Fail** | Transaction accepted; balance goes inconsistent/negative |
| 2 | Transfer a negative amount | **Fail** | Accepted, effectively reversing the transfer direction |
| 3 | Transfer to/from the same account | Fail | Processed with no meaningful validation or warning |
| 4 | Transfer using another account's ID as the source, while authenticated as a different user (via Postman/API tampering) | **Fail — Critical** | Broken authorization; funds moved from an account not owned by the session |
| 5 | Transfer to an external/arbitrary account ID via direct API call (bypassing UI) | **Fail — Critical** | Same authorization gap confirmed from a different angle |

## Bill Pay

| # | Scenario | Result | Notes |
|---|---|---|---|
| 6 | Pay a bill with an amount greater than the available balance | **Fail** | Accepted |
| 7 | Pay a bill with a negative amount | **Fail** | Accepted |
| 8 | Submit Bill Pay with missing/invalid payee data | Fail | Accepted despite broken field validation |
| 9 | Complete a bill payment without properly selecting a source account | Fail | Request is processed when it should not be sent/accepted at all |
| 10 | Double-click the Pay button (duplicate submission) | Fail | No reliable duplicate-submission protection observed |
| 11 | View another account's Bill Pay data via direct API call, authenticated as a different user | **Fail — Critical** | Broken authorization / data exposure (IDOR) |

## API / Backend Validation

| # | Scenario | Result | Notes |
|---|---|---|---|
| 12 | Replay a captured request with a tampered account ID (transfer/bill pay) | **Fail — Critical** | Backend does not verify account ownership against the session |
| 13 | Send a request with a valid, in-scope operation that should be accepted | Fail (opposite direction) | Some legitimate requests were rejected by the API (over-strict validation), affecting reliability |
| 14 | Compare UI-reported result vs. actual backend state (balance/history) after an action | **Fail** | At least one case where the UI displayed an error while the backend had processed the action (or vice versa) |

## Passed / Working as Expected

| # | Scenario | Result |
|---|---|---|
| 15 | Standard, valid fund transfer between two of the user's own accounts | Pass |
| 16 | Standard, valid bill payment with complete and correct payee data | Pass |
| 17 | Transaction history reflects a standard valid transfer/payment correctly | Pass |

## Summary

Out of the executed scenarios, the great majority of **invalid-input and authorization scenarios failed** (i.e., the system accepted operations it should have rejected, or failed to enforce ownership checks), while standard valid workflows performed as expected. The most critical failures are the authorization gaps (#4, #5, #11, #12), documented in full as Defects 1 and 2 in the Top 5 Defects report.

# Test Strategy — ParaBank Account Operations & Money Movement

## 1. Testing Approach

Given the 3–4 hour timebox on a live banking demo application, this assessment followed a **risk-based exploratory testing** approach rather than exhaustive scripted test-case coverage, executed in two escalating layers:

- **UI-level exploratory testing** of the core money-movement journeys (transfer funds, pay bill, view history), using boundary and invalid-input charters (e.g. amounts greater than balance, zero/negative amounts, malformed payee data). This layer surfaced concrete **business-logic gaps** — invalid amounts and incomplete payee data being accepted, and inconsistent handling of double-submitted actions (e.g. double-clicking Pay/Transfer).
- **Backend/API validation** via browser DevTools and Postman, replaying and deliberately tampering with captured requests (changing account IDs, amounts, and the account context of the request) once the UI layer indicated that server-side enforcement needed direct verification. This layer is what surfaced the most severe finding: **broken authorization**, where funds could be moved and account data viewed across accounts that did not belong to the authenticated session — an IDOR-class issue.
- **Cross-layer consistency checks**, comparing what the UI displayed after an action against the actual backend state (balance, transaction history) and against raw API responses. This was added specifically because testing surfaced cases where the **UI reported an error while the backend had already processed the action** (or vice versa) — a class of defect that only shows up by checking both layers together, not either one in isolation.

In practice, the API/backend layer ended up carrying more of the risk than initially expected: what started as a verification step for UI-observed business rules became the primary source of the most critical findings, since manipulating requests directly exposed authorization checks that the UI alone did not reveal.

## 2. Areas Prioritized and Why

Prioritization is driven by **financial impact and authorization risk**, adjusted from the original plan once findings started coming in:

| Priority | Area | Why |
|---|---|---|
| P1 | Authorization on money-movement APIs (transfer, bill pay) — can a session act on/view another account's data | Highest-impact category found: direct fund movement and data exposure across accounts, not just a UI restriction |
| P1 | Business-logic validation on amounts (negative, zero, over-balance) for both Transfers and Bill Pay | Confirmed accepted in multiple cases at both UI and/or API level; direct threat to balance integrity |
| P1 | UI-vs-backend result consistency (does a UI-reported outcome match the actual backend state) | Found mismatches where the displayed result did not reflect what the backend actually recorded |
| P2 | Payee/beneficiary data validation on Bill Pay | Confirmed some invalid payee data is accepted |
| P2 | Duplicate/double-submission handling (double-click on Pay/Transfer) | Confirmed as an operational gap, lower financial ceiling than P1 items but still a real risk |
| P3 | New account creation / account overview | Lower direct financial risk, mainly a precondition for the above |
| P3 (light) | Authentication/session handling beyond authorization checks above | Only checked opportunistically — full auth/security testing stayed out of scope |

Effort ended up weighted roughly 50% API/authorization testing, 35% business-logic/amount validation, 15% UI-backend consistency and housekeeping — shifted toward the API layer compared to the original plan, because that is where testing kept finding the most significant issues.

## 3. Assumptions

- ParaBank is a shared public demo instance — data may already be inconsistent from other testers' activity; findings are validated against a freshly registered account and its own transaction history where possible.
- No SLA/performance requirements are in scope; testing is functional and logic-focused, not load/performance testing.
- "Business rules" are inferred from observed UI behavior and general banking domain expectations (e.g. can't transfer more than available balance, can't transfer negative/zero amounts), since no formal spec was provided.
- The SOAP/REST services exposed (WSDL/WADL endpoints) are considered in-scope for backend validation since they represent the same account operations.

## 4. Areas Intentionally Left Untested

- **Non-transactional pages**: About Us, Services, Locations, Forum, Site Map — no business logic, cosmetic only.
- **Full authentication/security testing** (e.g. brute force, password policy, XSS/CSRF audits) — out of scope per assessment brief, which focuses on account operations and money movement; only opportunistic security observations are noted (e.g. session ID in URL) if encountered during functional testing.
- **Cross-browser/responsive/UI-cosmetic testing** — explicitly deprioritized per the brief's focus on meaningful product risk over cosmetic issues.
- **Full regression of every field on every form** — only fields relevant to financial correctness (amounts, account selection, payee data) are deeply tested; unrelated fields (e.g. address formatting) get a light pass only.

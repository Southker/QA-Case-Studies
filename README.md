# QA Bug Report Portfolio
Real bugs, clearly explained: what broke, why it matters, how to reproduce it and how to fix it.

## Findings

## Test summary

| # | Title | Type | Test case | Report   | Result | Severity |
|---|-------|------|-----------|-----------|--------|----------|
| 1 | Unpaid Stripe session does not upgrade the plan | Security, payment validation | [TC-001](test-cases/TC-001-payment-bypass.md) | [TR-001](test-results/TR-001-payment-bypass.md) | Passed | - |
| 2 | AI caption generation fails when a post has a link | Functional | [TC-002](test-cases/TC-002-send-to-ai.md) | [TR-002](test-results/TR-002-send-to-ai.md) | Failed | High |
| 3 | "Sign out of all devices" leaves other sessions logged in | Security, session management | [TC-003](test-cases/TC-003-sign-out-all-devices.md) | [TR-003](test-results/TR-003-sign-out-all-devices.md) | Failed | High |

## What you'll find

- **Test cases:** objective, preconditions, steps and expected result
- **Test results:** what actually happened and pass or fail status
- Impact and suggested fixes for the failures

## Note

Findings are shared only where disclosure is permitted, or recreated in a demo app and labelled as such.

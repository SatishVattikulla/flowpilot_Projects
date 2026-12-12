# flowpilot_Projects

IBM App Connect Enterprise (ACE) projects built from plain English prompts with GitHub Copilot and Claude Haiku 5.5 in the ACE Toolkit 13.0.9.0. They use the [ace-flowpilot](https://github.com/ot4i/ace-flowpilot) skills and the error handling skill from [draft pull request 31](https://github.com/ot4i/ace-flowpilot/pull/31).

| Folder | What it is |
|---|---|
| `PlaceOrder` | Online shop order API, `/placeOrder` |
| `CommonErrorHandling` | Shared library with the reusable error handler used by `PlaceOrder` |
| `CalculateRenewalPremium` | Insurance renewal API without error handling, `/calculateRenewalPremium` |
| `CalculateRenewalPremiumWithErrorHandling` | The same renewal API with error handling |
| `prompts` | The exact prompts used |
| `test-messages` | Test requests for the renewal API |

## PlaceOrder

The first commits show each step: the API from prompt 1, the error handler as the agent generated it from prompt 2, two wrong terminal names corrected in review, and two missing field checks added with prompt 3.

| Request | Without error handling | With error handling |
|---|---|---|
| Good order | 200, CONFIRMED | 200, CONFIRMED |
| Not enough stock | 200, OUT_OF_STOCK | 200, OUT_OF_STOCK |
| Quantity `"two"` | 200, CONFIRMED with quantity 0 | 400, clear message and reference |
| Broken JSON | 200, CONFIRMED | 400, clear message and reference |

## CalculateRenewalPremium

| Request | Without error handling | With error handling |
|---|---|---|
| No claims | 200, premium 16000 | 200, premium 16000 |
| Three claims | 200, premium 13800 | 200, premium 13800 |
| Claims `"two"` | 500, SOAP fault with internal details | 400, clear message and reference |
| Broken JSON | 500, SOAP fault with internal details | 400, clear message and reference |

## Try it

1. Import the projects: File > Import > Existing Projects into Workspace.
2. For the order API, deploy `CommonErrorHandling`, then `PlaceOrder`. The test messages are saved in the Flow Exerciser.
3. For the renewal API, deploy one version at a time, because both use the same HTTP path.

These are demos. AI output varies between runs, so review and test generated code before production.

Authored by Satish Vattikulla with AI assistance.

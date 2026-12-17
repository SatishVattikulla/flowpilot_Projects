# flowpilot_Projects

IBM App Connect Enterprise (ACE) projects built from plain English prompts with GitHub Copilot and Claude Haiku 5.5 in the ACE Toolkit 13.0.9.0. They use the [ace-flowpilot](https://github.com/ot4i/ace-flowpilot) skills and the error handling skill from [draft pull request 31](https://github.com/ot4i/ace-flowpilot/pull/31).

| Folder | What it is |
|---|---|
| `PlaceOrder` | Online shop order API, `/placeOrder` |
| `CommonErrorHandling` | Shared library with the reusable error handler, used by `PlaceOrder` (HTTP) and `ProcessShipmentNotice` (MQ) |
| `CalculateRenewalPremium` | Insurance renewal API without error handling, `/calculateRenewalPremium` |
| `CalculateRenewalPremiumWithErrorHandling` | The same renewal API with error handling |
| `ProcessShipmentNotice` | MQ flow: shipment notices from `SHIPMENT.IN` to `SHIPMENT.OUT` on queue manager `QM1` |
| `prompts` | The exact prompts used, and the issues found |
| `test-messages` | Test requests for the renewal API and the MQ flow |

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

## ProcessShipmentNotice (MQ)

Prompt 1 built the flow. Testing on queue manager QM1 found 5 issues, listed in [`prompts/ProcessShipmentNotice/issues-found.md`](prompts/ProcessShipmentNotice/issues-found.md). Each one became a rule in the error handling skill. Prompt 2 asked the agent to apply the skill, without naming the issues, and it fixed all 5.

| Message | Prompt 1 | Prompt 2 |
|---|---|---|
| Good notice | Flow did not start | DISPATCHED on `SHIPMENT.OUT` |
| Parcels `"three"` | Dead letter queue (after a manual fix) | Original message on `SHIPMENT.IN.ERROR`, with reference and reason |
| Broken JSON | Dead letter queue (after a manual fix) | Original message on `SHIPMENT.IN.ERROR`, with reference and reason |
| Missing orderId | Dead letter queue (after a manual fix) | Original message on `SHIPMENT.IN.ERROR`, with reference and reason |
| `SHIPMENT.OUT` unavailable | Not tested | Retried once, then moved to `SHIPMENT.IN.BACKOUT` |

## Try it

1. Import the projects: File > Import > Existing Projects into Workspace.
2. For the order API, deploy `CommonErrorHandling`, then `PlaceOrder`. The test messages are saved in the Flow Exerciser.
3. For the renewal API, deploy one version at a time, because both use the same HTTP path.
4. For the MQ flow, run `ProcessShipmentNotice/mqsc/ProcessShipmentNotice.mqsc` with `runmqsc QM1`, then deploy `CommonErrorHandling` and `ProcessShipmentNotice`. Put the test messages on `SHIPMENT.IN`, for example with `amqsput SHIPMENT.IN QM1`.

These are demos. AI output varies between runs, so review and test generated code before production.

Authored by Satish Vattikulla with AI assistance.

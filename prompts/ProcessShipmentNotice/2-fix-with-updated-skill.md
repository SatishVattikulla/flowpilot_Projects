# Prompt 2: fix the flow with the updated skill

Run in a new Copilot chat after the MQ rules were added to the error handling skill (commit 8ac5681 in [pull request 31](https://github.com/ot4i/ace-flowpilot/pull/31)). The prompt does not name any of the issues.

Use the ace-error-handling skill to review and fix the error handling of the existing ProcessShipmentNotice application in this workspace, so that it follows all the rules in the skill. Keep the business logic and the queue names SHIPMENT.IN and SHIPMENT.OUT unchanged.

## Result

The agent fixed all 5 issues on its own:

| # | Fix |
|---|---|
| 1 | MQ Output nodes connect with `destinationQueueManagerName` |
| 2 | `persistenceMode` is `yes` |
| 3 | `mqsc/ProcessShipmentNotice.mqsc` defines all 4 queues, with `BOTHRESH(2)` and backout queue `SHIPMENT.IN.BACKOUT` |
| 4 | `CommonErrorHandler` builds an HTTP reply only for HTTP input |
| 5 | The error queue gets the original message, with `errorReference`, `errorCode` and `errorReason` in MQRFH2 `usr` properties |

Tested on QM1 exactly as generated:

| Test | Result |
|---|---|
| Good notice | DISPATCHED on SHIPMENT.OUT |
| Parcels `"three"`, broken JSON, missing orderId | Original message on SHIPMENT.IN.ERROR with reference and reason; dead letter queue empty |
| SHIPMENT.OUT put-disabled (backend failure) | Retried once, then moved unchanged to SHIPMENT.IN.BACKOUT |
| PlaceOrder through the updated handler | 200, 400 and 400, unchanged |

One gap remained: `errorReason` held "User generated exception" for validation errors. The skill now requires the clear reason.

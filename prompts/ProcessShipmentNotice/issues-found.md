# Issues found in the flow from prompt 1

Tested on queue manager QM1 (IBM MQ 9.4.2) with the 4 messages in `test-messages/ProcessShipmentNotice`.

| # | Issue | Effect |
|---|---|---|
| 1 | MQ Output nodes used `queueManagerName` instead of `destinationQueueManagerName` | Flow did not start: requires MQEndpoint policy `Default` (BIP1361E) |
| 2 | `persistenceMode="Persistent"` (valid values: automatic, yes, no, asQdef) | Flow did not start (BIP2211E) |
| 3 | Error queue `SHIPMENT.IN.ERROR` used but never created; no BOTHRESH or BOQNAME | Every bad message went to the dead letter queue |
| 4 | The HTTP-only common error handler was reused in an MQ flow | Error message started with `Content-Type: application/json` and logged status 400 |
| 5 | The error queue message did not contain the original message | Support could not fix and replay the shipment notice |

With issues 1 and 2 fixed by hand, the good notice produced a DISPATCHED confirmation on SHIPMENT.OUT, and the 3 bad messages were logged with a reference.

Each issue became a rule in the error handling skill: commit 8ac5681 in [pull request 31](https://github.com/ot4i/ace-flowpilot/pull/31).

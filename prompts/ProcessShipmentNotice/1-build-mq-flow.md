# Prompt 1: build the MQ flow

Create a production-ready ACE application named ProcessShipmentNotice. It reads JSON shipment notices from the queue SHIPMENT.IN on the local queue manager QM1. Each notice has a shipmentId, an orderId, a carrier, the number of parcels and a dispatchDate. For every valid notice, put a JSON confirmation on the queue SHIPMENT.OUT with the shipmentId, the orderId and the status DISPATCHED. Include error handling.

Note: when this ran, the Toolkit had replaced the workspace skills with its own download at startup, so the error handling skill was most likely not available to the agent.

# Prompt 3: fix the gap found in review

Review found a gap: customerId and deliveryPostcode are not validated, so incomplete JSON is still confirmed. Check that both fields are present in PlaceOrder_Compute.esql, in the same way as productCode. Change nothing else.

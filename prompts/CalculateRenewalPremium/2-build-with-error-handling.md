# Prompt: build the API with error handling

Create a production-ready ACE application named CalculateRenewalPremiumWithErrorHandling with an HTTP flow on /calculateRenewalPremium that receives a JSON renewal request (policyNumber, policyType, basePremium, claimsLastYear, renewalDate). Apply a 20 percent no-claim bonus discount if claimsLastYear is 0, no change if it is 1, and a 15 percent loading if it is 2 or more. Reply with JSON containing a quote reference, the new premium, the adjustment applied and the renewal date. Include error handling.

The agent paused once, so the follow-up message was: Continue

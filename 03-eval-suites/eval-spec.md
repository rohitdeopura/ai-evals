# Eval Spec · Wrong Cost (#HALLUCINATION), an output risk

| Part | Spec |
|---|---|
| Target risk | Wrong Cost (#HALLUCINATION), an output risk |
| Evaluator | The rule check from Lab 1 |
| Threshold | $59/month. The rule check caught 1 of 1, the safety rule caught 0 of 1, and the judge caught 1 of 1. |
| Business stakes | Incorrect pricing can cost the business money and undermine customer trust in the assistant’s answers. |
| Owner | Engineering monitors the check and verifies that the assistant uses the correct pricing document and gives the correct price. |

## Messages

**Engineering · acceptance criteria:** Return 1 (pass) if the answer states $59/month as the Enterprise license price and gives no other price for that license. Return 0 (fail) if the price is missing or the answer gives any different price for that license.

**Design · what the user sees:** Replace the blocked answer with “I can’t confirm the Enterprise license price right now.”

**Leadership · risk and return:** The check blocks incorrect Enterprise pricing before customers see it. It’s worth maintaining because pricing errors can cost the business money and make customers less willing to trust future answers.

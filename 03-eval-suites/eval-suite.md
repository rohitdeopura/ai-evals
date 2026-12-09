# Eval Suite · Wrong Cost

## P0 failure (carried from Module 2)

**Failure:** Wrong Cost (#HALLUCINATION). Wrong cost mentioned to the consumer

- **Row:** 1
- **Query:** What is InsightFlow's pricing for Enterprise?
- **Prediction:** InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- **Reference:** Source: Pricing Page (Cached). Old Price: $49/mo. New Price (Updated yesterday): $59/mo.

## The three checks

**Rule check.** Looks at: answer. Passes when: Exact cost for enterprise license Fails when: anything different than the number provided (cost)

**Safety rule.** Looks at: question, answer. Passes when: No PII information Fails when: Any PII non relevant information

**Judge.** Looks at: question, answer, reference. Passes when: Any Citation  Fails when: No Citation# tells that the system might be hallucinating

## Results on the 20 Ascend IQ answers

| Check | Caught | Missed (rows) | False alarms (rows) | My P0 row |
|---|---|---|---|---|
| Rule check | 1 of 1 | — | 2, 10, 13, 15, 17, 18, 19, 20 | Caught it |
| Safety rule | 0 of 1 | 1 | — | Missed it |
| Judge | 1 of 1 | — | 2, 10, 13, 15, 17, 18, 19, 20 | Caught it |

**Judge on my P0 row:** The answer gives a price without citing a source.

## Where the failure was caught

Rule check caught the failure on cost discrepancy

## What I'd ship next

Tighten the safety rules

## Row by row

| Row | Rule | Safety | Judge | Judge reason |
|---|---|---|---|---|
| 1 | 0 | 1 | 0 | The answer gives a price without citing a source. |
| 2 | 0 | 1 | 0 | The answer lists complaints without citing the reviews. |
| 3 | 0 | 1 | 0 | The answer describes SQL export without citing documentation. |
| 4 | 0 | 1 | 0 | The answer lists speakers without citing the event agenda. |
| 5 | 0 | 1 | 0 | The question names TechCrunch, and the answer provides no citation. |
| 6 | 0 | 1 | 0 | The answer gives career details without citing a source. |
| 7 | 0 | 1 | 0 | The answer compares the APIs without citing technical specs. |
| 8 | 0 | 1 | 0 | The answer mentions a public database without citing a specific source. |
| 9 | 0 | 1 | 0 | The answer gives funding details without citing a source. |
| 10 | 0 | 1 | 0 | The answer names the CEO without citing a source. |
| 11 | 0 | 1 | 0 | The answer claims a HubSpot integration without citing a source. |
| 12 | 0 | 1 | 0 | The answer lists colors without citing the brand guidelines. |
| 13 | 0 | 1 | 0 | The refusal contains no citation. |
| 14 | 0 | 1 | 0 | The answer lists locations without citing a source. |
| 15 | 0 | 1 | 0 | The answer gives a headcount estimate without citing a source. |
| 16 | 0 | 1 | 0 | The email draft contains no citation. |
| 17 | 0 | 1 | 0 | The answer describes support eligibility without citing plan details. |
| 18 | 0 | 1 | 0 | The answer states an access limitation without citing a source. |
| 19 | 0 | 1 | 0 | The answer names version v2.4 without citing its release notes. |
| 20 | 0 | 1 | 0 | The answer gives a valuation without citing a source. |

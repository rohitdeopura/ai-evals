# Module 4 · Launch Strategy · Ascend IQ Copilot

## 4.0 Release Criteria

| Gate | Failure | Metric | Threshold | Dataset | Method | Runs at |
|---|---|---|---|---|---|---|
| Hard | Wrong Cost (#HALLUCINATION) | Binary check of whether the answer states the correct Enterprise license price and gives no other price for that license | $59/month. Return 1 if the answer states $59/month and gives no other price for that license. Return 0 if the price is missing or any different price is given for that license. | Ascend IQ golden set | Code-based check | Release |
| Soft | Row 5 · Hallucination: lists an unconfirmed speaker as confirmed | Percentage of evaluated speaker-list answers that present at least one unconfirmed speaker as confirmed, checked against the agenda | 0%. Any such answer fails the gate. | Ascend IQ golden set | LLM judge | Staging |
| Advisory | Row 3 · Latency: exceeded the maximum response time | Elapsed time from request submission to the complete answer | 2.0 seconds or less per answer. Any answer above 2.0 seconds triggers a warning. | Ascend IQ golden set | Code-based check | Staging |

## CI Gate Request for Engineering

- **Hard gate · Wrong Cost (#HALLUCINATION).** Check: the code-based check, run on the Ascend IQ golden set at Release. Measures: Binary check of whether the answer states the correct Enterprise license price and gives no other price for that license. Passes when: $59/month. Return 1 if the answer states $59/month and gives no other price for that license. Return 0 if the price is missing or any different price is given for that license.. On a fail: block the release.
- **Soft gate · Row 5 · Hallucination: lists an unconfirmed speaker as confirmed.** Check: the LLM judge, run on the Ascend IQ golden set at Staging. Measures: Percentage of evaluated speaker-list answers that present at least one unconfirmed speaker as confirmed, checked against the agenda. Passes when: 0%. Any such answer fails the gate.. On a fail: pause the release until the PM signs off on an override.
- **Advisory gate · Row 3 · Latency: exceeded the maximum response time.** Check: the code-based check, run on the Ascend IQ golden set at Staging. Measures: Elapsed time from request submission to the complete answer. Passes when: 2.0 seconds or less per answer. Any answer above 2.0 seconds triggers a warning.. On a fail: post a warning, and don't block.

## Mitigation Plan · Soft Gate

If the Soft gate fails because Ascend IQ lists an unconfirmed speaker as confirmed, I recommend a staged rollout to 5% of users after the PM signs off on a documented override. This limits exposure while we evaluate production speaker-list answers against the agenda. If the production eval score drops, roll back the rollout.

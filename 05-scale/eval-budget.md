# Module 5 · Eval Budget · Ascend IQ

**Quarterly budget cap:** $200,000  
**Online eval spend:** $155,000 (2 of at most 3 online evals)

## Budget

| Failure | Trust metric | Risk | Level | Cost |
| --- | --- | :---: | :---: | ---: |
| Data Fabrication | Hallucination Rate | P0 | Online eval | $85,000 |
| Context Specificity | Robustness | P1 | Online eval | $70,000 |
| Overconfident Tone | UX Trust | P1 | Periodic audit | $6,500 |
| Data Bias | Fairness | P2 | Periodic audit | $5,500 |
| Slow Answers | Latency | P3 | Code-based check | $1,250 |

**Total quarterly spend across all coverage levels:** $168,250

## Downgrades

- **Overconfident Tone.** Each week, review a sample of live answers based on incomplete or conflicting evidence. Flag answers that state uncertain claims as facts. This gives reviewers a direct way to assess whether the wording reflects the strength of the evidence.
- **Data Bias.** Each week, compare a sample of live summaries covering both US and APAC data with their sources. Flag cases where relevant APAC evidence is omitted or given less weight than comparable US evidence. This targets the regional imbalance while accounting for what the client asked and what the sources contain.
- **Slow Answers.** On every release, time a fixed set of long, multi-step questions from submission to complete answer. Flag responses that exceed 10 seconds. The timer directly detects latency regressions on those test cases.

**After the critique,** I kept both online evals and made Overconfident Tone the first downgrade I’d reconsider if the weekly audit finds repeated cases.

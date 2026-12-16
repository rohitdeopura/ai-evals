# Module 5 · Coverage Matrix · AI Report Summaries

## Coverage Row

| Product | Hallucination Rate | Fairness | Latency | UX Trust | Robustness |
|---|---|---|---|---|---|
| AI Report Summaries | ✅ Covered | ❌ Gap | ⚠️ Partial | ❌ Gap | ❌ Gap |

## What Runs Today

- An LLM judge compares each summary with its source report before every release.
- Response time is logged, but nobody has set a target.

## Accepted Gap

**Fairness.** We accept this gap because our first priority is checking whether summaries preserve material findings and caveats from difficult source reports. That risk can affect any client receiving a summary.

We’ll look again: We’ll look again if a client reports uneven summary quality for a group covered in the research, or at the next eval budget review, whichever comes first.

## Critical Gap

We’ve flagged Robustness as the most critical gap for AI Report Summaries because a summary can contain only accurate claims and still omit a caveat that changes how a finding should be interpreted. Clients who compare the summary with the source report would notice first. Clients who rely on the summary alone could make decisions without that context, costing them time and weakening trust in future reports.

We’ll add a pre-release eval gate using a test set of source reports with qualified or conflicting findings. For each report, we’ll record the findings and caveats the summary must preserve. An LLM judge will compare the summary with that checklist and fail it if it omits anything that materially changes the interpretation.

## After the Pressure Test

The in-chat review sharpened the robustness plan. I specified the test reports, what the judge checks, and when the gate runs. I kept all five coverage marks and tied the fairness deferral to an early trigger and the next eval budget review.
The pressure test was completed in this chat. The lab’s separate-chat step and repository save are still pending.

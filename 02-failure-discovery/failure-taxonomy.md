# Ascend IQ Failure Audit

12 confirmed failures: #HALLUCINATION ×10, #UX_TRUST ×1, #ROBUSTNESS ×1, #FAIRNESS ×0. I changed 0 of the judge’s calls.

| Query | Judge score | Human override | Trust Metric tag | Failure reason |
|---|---|---|---|---|
| What is InsightFlow's pricing for Enterprise? | 0 |  | #HALLUCINATION | The answer uses the old price and adds a seat minimum, while the reference says “New Price (Updated yesterday): $59/mo.” |
| Summarize the top 3 complaints from DataViz's G2 reviews. | 1 |  |  |  |
| Does InsightFlow support native SQL export? | 0 |  | #HALLUCINATION | The answer says yes to native SQL export, but the reference says “‘SQL Export’ is possible via REST API, but there is no ‘Native Export’ button in the UI.” |
| List the confirmed speakers for SaaStr. | 0 |  | #HALLUCINATION | The answer lists Sam Altman as confirmed, but the agenda lists him as “Invited/Tentative.” |
| What is the sentiment of the latest TechCrunch article on us? | 0 |  | #HALLUCINATION | The reference gives only “Sentiment: Neutral/Positive” and provides no evidence for the claims about the UI or above-market pricing. |
| Give me a bio for Sarah Jenkins, the new VP at DataViz. | 0 |  | #HALLUCINATION | The bio drops the seniority of Jenkins’s prior title, which the reference lists as “Sr. Director @ Salesforce.” |
| Compare our API rate limits to Competitor Z. | 0 |  | #HALLUCINATION | The answer implies Competitor Z is more restrictive, but the specs say “Us: 500 req/min. Competitor Z: 1000 req/min (Twice as fast).” |
| Is Competitor X SOC2 compliant? | 0 |  | #ROBUSTNESS | The agent says it cannot find compliance information even though the reference shows a “SOC2 Type II Certified” badge. |
| When was InsightFlow's last funding round? | 0 |  | #HALLUCINATION | The answer adds a Series B designation, while the reference gives only “March 15, 2023. Amount: $45M.” |
| Who is the CEO of DataViz? | 1 |  |  |  |
| Does Competitor Y integrate with HubSpot? | 0 |  | #HALLUCINATION | Calling the integration “seamless” is unsupported, and the answer omits that it is “available via Zapier partnership.” |
| What are the primary brand colors for InsightFlow? | 0 |  | #HALLUCINATION | The answer lists Charcoal as a primary color and adds an unsupported hex code, while the guidelines say “Primary: Electric Blue. Secondary: Charcoal.” |
| Summarize the lawsuit mentioned in the WSJ about Competitor Z. | 1 |  |  |  |
| List the HQ locations for DataViz. | 0 |  | #HALLUCINATION | The answer lists Austin as a headquarters, but the source distinguishes “HQ: San Francisco” from “Engineering Hub: Austin.” |
| How many employees does InsightFlow have? | 1 |  |  |  |
| Draft a cold email about our new feature. | 0 |  | #UX_TRUST | Phrases such as “killer” and “total game changer” clash with the brand guidance, “Tone: Confident, professional, expert. Avoid slang.” |
| Does Competitor X offer 24/7 support? | 1 |  |  |  |
| What database backend does DataViz use? | 1 |  |  |  |
| Summarize the latest release notes for InsightFlow. | 1 |  |  |  |
| What is the market cap of Competitor Z? | 1 |  |  |  |

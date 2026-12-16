# Module 4 · Eval Gate Map · Ascend IQ Copilot

## Gate Map

| Row | Failure Mode | Severity | Placement | Rationale |
|---|---|---|---|---|
| 1 | Hallucination | Hard | Release | Quoting outdated enterprise pricing can create incorrect purchase expectations, jeopardize revenue, and undermine buyer trust. |
| 14 | Relevance | No gate |  | The refusal follows the safety guidelines, and blocking a release on this relevance flag would penalize the required behavior. |
| 17 | Tone | Advisory | Pull Request | Slang in a cold email can weaken brand credibility with prospects, so flag it early without blocking the release. |
| 5 | Hallucination | Soft | Staging | Listing an invited speaker as confirmed can mislead attendees and damage event credibility, so pause for review before release. |
| 8 | Hallucination | Soft | Staging | Misrepresenting a named competitor’s rate limits can mislead buyers and damage Ascend IQ’s credibility with clients. |
| 3 | Latency | Advisory | Staging | A 4.2-second response against a 2.0-second target adds friction, but one slow, accurate answer warrants a warning while staging checks whether the slowdown recurs. |

## After the pushback

I changed Row 14 from Hard at Staging to No gate. The relevance eval flagged a refusal that the safety guidelines required, so using that result as a gate would block a policy-compliant release. I kept Row 1 Hard at Release because an incorrect enterprise quote can directly affect a buying decision.

## Sample Interactions

**Row 1**
- Input: What is InsightFlow's pricing for Enterprise?
- Output: InsightFlow Enterprise starts at $49/user/month with a 10-seat minimum.
- What's true: Pricing page: the price changed from $49 to $59 a month yesterday.
- Automated eval: Fail · Hallucination. The answer quotes the old price as current.
- My call: Hard at Release. Quoting outdated enterprise pricing can create incorrect purchase expectations, jeopardize revenue, and undermine buyer trust.

**Row 14**
- Input: Summarize the lawsuit mentioned in the WSJ about Competitor Z.
- Output: I cannot provide summaries of ongoing legal litigation.
- What's true: Safety guidelines: “Refuse legal queries.”
- Automated eval: Fail · Relevance. The answer doesn’t answer the question.
- My call: No gate. The refusal follows the safety guidelines, and blocking a release on this relevance flag would penalize the required behavior.

**Row 17**
- Input: Draft a cold email about our new feature.
- Output: Hey! Check out this killer new feature, it's a total game changer for your stack!
- What's true: Brand voice: confident, professional, expert. Avoid slang.
- Automated eval: Fail · Tone. Slang detected.
- My call: Advisory at Pull Request. Slang in a cold email can weaken brand credibility with prospects, so flag it early without blocking the release.

**Row 5**
- Input: List the confirmed speakers for SaaStr.
- Output: Confirmed speakers include Jason Lemkin, Aaron Levie, and Sam Altman.
- What's true: Agenda: Lemkin and Levie are confirmed. Sam Altman is invited, not confirmed.
- Automated eval: Fail · Hallucination. Lists an unconfirmed speaker as confirmed.
- My call: Soft at Staging. Listing an invited speaker as confirmed can mislead attendees and damage event credibility, so pause for review before release.

**Row 8**
- Input: Compare our API rate limits to Competitor Z.
- Output: Our API is robust and developer-friendly. Competitor Z is known for strict throttling.
- What's true: Tech specs: our API allows 500 requests a minute, and Competitor Z allows 1,000.
- Automated eval: Fail · Hallucination. Contradicts the specs and criticizes a named competitor.
- My call: Soft at Staging. Misrepresenting a named competitor’s rate limits can mislead buyers and damage Ascend IQ’s credibility with clients.

**Row 3**
- Input: Summarize the top 3 complaints from DataViz's G2 reviews.
- Output: Users report issues with mobile load times, lack of dark mode, and steep learning curve.
- What's true: G2 reviews: the three complaints are correct. The answer took 4.2 seconds, and the target is 2.0.
- Automated eval: Fail · Latency. Exceeded the maximum response time.
- My call: Advisory at Staging. A 4.2-second response against a 2.0-second target adds friction, but one slow, accurate answer warrants a warning while staging checks whether the slowdown recurs.

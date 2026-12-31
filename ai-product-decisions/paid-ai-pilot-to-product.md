# When does a paid AI pilot become a repeatable product?

The first service company pays for an assistant that finds the right equipment manual. Its technicians love the search box. Behind the scenes your engineer renames every PDF, fixes revision labels and answers messages from the dispatch desk. The next buyer wants the same search box. What exactly have you sold twice?

I’d ask for two numbers before hiring salespeople: time for a technician to open a verified page, and engineer-hours to bring the *second* customer online. D09’s small manual fixture demonstrates revision filtering and safe abstention. It tells us nothing about how a buyer stores permissions or whether their old manuals have page numbers.

## A pilot charter both parties could sign

| Decision | Proposed terms for a fictional service company |
|---|---|
| Buyer and job | Service operations manager sponsors it. Technicians need a cited revision-specific page for a known asset. A dispatcher owns unresolved questions. |
| Baseline | Time ordinary search from question to verified page. Stratify by model, revision and technician familiarity. Record requests that ended with a phone call. |
| Shadow phase | For the same questions, run the assistant without showing its answer to the operator. A second reviewer grades cited passage, scope and abstention. Preserve the questions the system declined. |
| Controlled release | Expose one shift to the helper. Keep the manual index available. Stop on any cross-customer citation; investigate a wrong revision before extending exposure. |
| Decision and date | After two representative weeks, the buyer reviews correct resolutions per staff-hour, unresolved work and implementation/support time. Expand only if agreed quality, savings and support ceilings hold. |
| Commercial terms | Price data cleanup and initial integration separately. Specify monthly support scope, who owns corrections, allowed documents and what happens to indexed copies on exit. |

A limited rollout requires both a comparison and somebody able to stop it. Google’s canary guidance describes comparing the exposed subset before expanding. An evaluation set needs cases reflecting the real task and explicit criteria for judging outputs. Keep the second customer’s examples separate from prompt tuning. [Google SRE on canary releases](https://sre.google/workbook/canarying-releases/) [OpenAI · Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

The D09 fixture supplies one rehearsal for the charter: keyword lookup made four correct decisions in six cases; revision-filtered lookup made six, counting appropriate abstentions. A local generative layer then declined both questions for which it was given a correct page. For a first shadow pilot I’d give the technician the verified page link directly and count how often a summary adds anything. Those fixture counts can shape the charter. They do not measure a customer’s time or establish a renewal.

## What the second invoice can hide

Here is a synthetic pair of delivery ledgers. Both buyers pay ₹60,000 for setup and ₹20,000 per month. Assume engineering and support cost ₹1,000/hour and hosting costs ₹3,000 per customer per month. The first customer needs 50 integration hours, the second 24. At first glance that looks like product leverage. The second also consumes 18 support hours a month because its revision data changes every Friday.

<details>
<summary>Work through a two-customer pilot charter with illustrative inputs</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
for buyer, setup_hours, support_hours in [("A", 50, 6), ("B", 24, 18)]:
    setup = 60000 - 1000 * setup_hours
    monthly = 20000 - 3000 - 1000 * support_hours
    print(buyer, "setup INR", setup, "monthly INR", monthly)
    assert monthly == (11000 if buyer == "A" else -1000)
print("Support hours at monthly break-even:", (20000-3000)//1000)
```

Local output (Python 3.13.14):

```text
A setup INR 10000 monthly INR 11000
B setup INR 36000 monthly INR -1000
Support hours at monthly break-even: 17
```

</details>

The second implementation earns more on setup yet loses ₹1,000 in an ordinary month. A repeatable connector would help with installation. The recurring loss points somewhere else: who maintains the Friday revision feed? Ask the buyer to own the mapping, offer a priced managed-data service, or build revision ingestion if several customers need the same contract. Report setup margin and monthly contribution separately; combining them would let early fees disguise an ongoing obligation.

## Can the evidence travel?

Keep the tenant filter, citation schema, evaluation runner and rollback procedure in the shared product. Keep private document mappings and identity configuration per customer. Demonstrate the shared checks on two distinct permission models. Count reused checks that still catch a deliberately wrong revision. A copied test that always passes is paperwork.

In a pilot readout, show sample size and time window, the median *and* long tail for verified lookup, the supervisor’s escalations and the questions that still need ordinary search. Get the buyer to name a budget owner and what they would actually renew. An enterprise spending report can help prioritize discovery conversations; it cannot establish repeatability for this team. Menlo’s industry report describes its sampled market, while the time sheets and renewal conversation belong to this customer. [Menlo Ventures · State of Enterprise AI 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)

My expansion condition would be a second installation that clears the same access tests, fits a priced support budget and produces a verified operational gain without the founding engineer at the desk. If customers value bespoke cleanup enough to pay for it, a service business can be a perfectly good outcome. Call it that when planning the next hire.

## Related reading

- [Build a mobile assistant that opens the right equipment manual](../mobile-ai/mobile-rag-equipment-manuals.md)
- [What does one correct AI outcome actually cost?](cost-per-correct-ai-outcome.md)

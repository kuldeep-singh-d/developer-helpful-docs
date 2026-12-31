# Why did the AI checkout convert subscribers who never came back?

A founder shows you forty paid trials for a voice-order assistant. The merchant who used it once to decode a difficult order has paid the same first invoice as the merchant who now opens it every morning. The renewal date separates two very different businesses.

RevenueCat’s 2026 report gives a reason to ask about that second invoice. In its dataset median trial-to-paid conversion was 8.5% for AI apps and 5.6% for other apps, while twelve-month retention on annual plans was 21.1% and 30.7%, respectively. These are category comparisons from a subscription-platform sample. The buyer, billing period and job the app performs vary across products. In a separate study RevenueCat examined 3,519 AI app configurations. Neither analysis establishes why one merchant cancelled your app. [RevenueCat · State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps) [RevenueCat · Retention across 3,519 AI apps](https://www.revenuecat.com/blog/growth/ai-app-retention-study)

## Follow a completed job through a billing cycle

Define first value as a **verified order accepted by the merchant**. Define repeat value as a second verified order on a later day. Opening a push notification is easy to count and weak evidence that the app solved another problem. Link paid access, cancellation requests, payment failures, renewals and refunds without double-counting reinstatements. Keep involuntary churn separate when diagnosing a billing issue.

Here is a constructed example. Both cohorts entered via the same channel on the same monthly offer. Each has 100 trial starts and at least 45 days of observation by the reporting date. For simplicity the trial ends on day seven, first renewal is due on day 37, and there are no grace periods or payment failures. Repeat value is counted among first payers before that renewal. Refunds here apply to initial charges only.

| Mature trial cohort | First verified basket | First payers | Repeat value among payers | Cancelled before renewal | Renewed | Initial refunds | Support minutes |
|---|---:|---:|---:|---:|---:|---:|---:|
| A, demo-led | 60 | 40 | 12 | 28 | 12 | 4 | 240 |
| B, workflow-led | 65 | 30 | 23 | 8 | 22 | 1 | 90 |

<details>
<summary>Check the renewal denominator and first-cycle contribution</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
# INR 200 per collected charge; INR 30 variable delivery per paid period.
# Support labor costs INR 300/hour. Refunds reverse initial revenue only.
for name, payers, renew, refunds, minutes in [("A",40,12,4,240),("B",30,22,1,90)]:
    revenue = (payers + renew - refunds) * 200
    cost = (payers + renew) * 30 + minutes * 300 / 60
    contribution = revenue - cost
    print(f"{name}: {payers}% trial-to-paid, {100*renew/payers:.1f}% renewed,"
          f" {renew}/100 trials renewed, INR {contribution:.0f} contribution")
    assert contribution == (6840 if name=="A" else 8190)
```

Local output (Python 3.13.14):

```text
A: 40% trial-to-paid, 30.0% renewed, 12/100 trials renewed, INR 6840 contribution
B: 30% trial-to-paid, 73.3% renewed, 22/100 trials renewed, INR 8190 contribution
```

</details>

A converts better. B has ten more renewed accounts per hundred trial starts and consumes much less support. At the assumed price and costs below, B also contributes more through the first renewal. These are constructed counts, so even the descriptive pattern is an illustration. The table has no information about whether explaining the workflow caused anything.

Ask for a cohort that has actually reached its renewal date. Yesterday’s subscribers belong in activation analysis. Putting them in a twelve-month renewal denominator would depress the rate mechanically. Split paid acquisition from organic and annual from monthly. Look at both renewed/eligible payers and renewed/original trial starts; they answer different questions about retention and acquisition.

## What would make me change the onboarding?

Interview a sample of repeat buyers, one-time users and refund requesters. Did order volume change? Did a correction take longer than the form? Did they expect a one-off service? Use these answers to design one change, such as saving a corrected alias for the next order. Assign eligible shops consistently to the existing and revised workflow. Keep price, renewal terms and acquisition channel comparable. Firebase documents variant assignment and goal measurement; for this decision retain cohort maturity and customer support costs alongside the selected goal. [Firebase · A/B testing](https://firebase.google.com/docs/ab-testing)

If a merchant needs the feature only once a quarter, try a per-job price and compare contribution and satisfaction over the same observation window. A better recurring job is one answer to low renewal. A billing model that fits the existing job is another.

## Related reading

- [Does this order form need AI?](does-this-feature-need-ai.md)
- [What does one correct AI outcome actually cost?](cost-per-correct-ai-outcome.md)

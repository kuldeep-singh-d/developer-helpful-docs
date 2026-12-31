# What does one correct AI outcome actually cost?

The invoice says the model call cost less than a rupee. The packer says someone spent two minutes correcting a crate of onions. Both can be right. To decide whether to sell unlimited assisted orders, I want the price of putting one *correct, confirmed basket* in the queue.

Start the ledger at the customer’s decision to create an order. Carry that identifier through transcription, extraction, retries, manual review and confirmation. For a month, sum the variable cost of **all attempts**, including timeouts and abandoned drafts. Divide by distinct orders verified correct. A missing verification gets an unresolved label. If you verify only a sample, show sampling coverage and estimate uncertainty separately. A success response from a model is a poor substitute for a correct weight.

FinOps guidance identifies cost, quality and performance as joint constraints. AWS shows how an agent session’s cost can span inference and the resources running the session. A provider’s per-token quote captures only one line of the ledger. Allocate shared infrastructure using a stated basis such as requests or compute time, and reconcile total allocations against the invoice so a retry cannot disappear between dashboards. [FinOps Foundation · AI workload costs](https://www.finops.org/wg/cost-estimation-of-ai-workloads/) [AWS · Cost per successful task](https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/)

## An unlimited plan with a very finite margin

Here’s a hypothetical ₹500 monthly subscription, with taxes, payment fees and fixed engineering excluded. One attempted order uses 1.2 calls on average at ₹0.60 each, consumes ₹0.18 of other variable infrastructure and has a 10% chance of needing two minutes of review at ₹300 per hour. Assume 90% of attempted orders end in verified correct baskets. Human review already sits in the cost of those attempts; don’t bill the spreadsheet for it twice.

<details>
<summary>Reprice a subscription when provider fees, accuracy or review rates change</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from decimal import Decimal as D

def unit(call_price="0.60", review="0.10", correct="0.90"):
    human = D(review) * 2 * 300 / 60
    attempt = D("1.2") * D(call_price) + D("0.18") + human
    return attempt, attempt / D(correct)

for name, args in [("base", {}), ("double provider", {"call_price":"1.20"}),
                   ("lower accuracy", {"correct":"0.75"}), ("more review", {"review":"0.20"})]:
    attempt, verified = unit(**args)
    print(f"{name}: INR {attempt:.2f}/attempt, {verified:.2f}/correct")
attempt, _ = unit()
for orders in [50, 200, 500]:
    print(orders, "attempts => INR", D(500) - orders * attempt, "contribution")
first_loss = int(D(500) // attempt) + 1
assert first_loss == 264
print("First loss-making volume:", first_loss)
```

Local output (Python 3.13.14):

```text
base: INR 1.90/attempt, 2.11/correct
double provider: INR 2.62/attempt, 2.91/correct
lower accuracy: INR 1.90/attempt, 2.53/correct
more review: INR 2.90/attempt, 3.22/correct
50 attempts => INR 405.000 contribution
200 attempts => INR 120.000 contribution
500 attempts => INR -450.000 contribution
First loss-making volume: 264
```

</details>

The base case costs ₹1.90 per attempt and about ₹2.11 per verified order. At 200 attempts the account contributes ₹120 before fixed costs. At 500 it loses ₹450. Under the same mix the first whole number of attempts with a negative contribution is 264. A lower verified fraction raises the cost of a correct outcome even if the provider invoice stays flat. Doubling the review rate is more expensive here than doubling the model-call price.

That suggests two different commercial responses. If heavy usage is genuinely valuable, try a disclosed allowance and an informed upgrade before the next paid action. If heavy usage comes from repeated failures, fix the retry path and credit affected users according to the product’s policy. Charging for each failed retry gives the product an incentive the buyer will dislike.

## What I would take to a pricing meeting

Bring light, typical and heavy cohorts, provider invoices, reviewed exception samples and the count of orders with unknown outcomes. Show the distribution within each cohort: one merchant sending long recordings can consume more than ten merchants entering short text. Test a cheaper model on held-out baskets including shop-specific units. Include additional corrections and refunds in its comparison. A cheaper provider that loses five percentage points of exact baskets may leave the business worse off.

Keep the monthly engineering payroll, integration work and acquisition costs on a separate line. They determine whether the company can live on its contribution. A positive variable margin establishes room to pay those bills; it does not establish profit. The sample ledger has no production spend or paying users. Replace each assumption with the buyer’s own measured mix before changing a price.

## Related reading

- [How to stop a mobile AI retry loop before the next app release](../mobile-ai/mobile-ai-cost-outage-controls.md)
- [Does this order form need AI?](does-this-feature-need-ai.md)

# Buy an AI API, run it on the phone, or host it yourself?

The CTO has three quotes for a language feature. One charges per request. One promises inference on the phone. The third rents accelerator capacity by the month. Ask what happens at 8:55 on Monday, when half the drivers open old phones at the depot. The cheapest line on a spreadsheet may serve the fewest people.

Start with a common acceptance task: extract item, quantity and unit, retain a usable manual path and never send a private message without the required permission. Test the same held-out orders, deadline and allowable error rate for each route. Compare only the options that meet those requirements. AWS’s selection guidance considers task fit and trade-offs; FinOps guidance includes quality and performance thresholds as well as spend. [AWS · Choosing models](https://docs.aws.amazon.com/prescriptive-guidance/latest/gen-ai-lifecycle-operational-excellence/dev-experimenting-model-selection.html) [FinOps Foundation · AI workload costs](https://www.finops.org/wg/cost-estimation-of-ai-workloads/)

## Normalize the units on the quotes

These are illustrative INR costs per month for the same attempted requests and a hypothetical common quality threshold. They assume even load within each capacity block, with no redundancy premium. Replace that simplifying assumption with peak arrival rates, latency targets and failover capacity before purchasing hardware.

| Path | Monthly fixed cost | Variable assumption | Operational exposure |
|---|---:|---|---|
| Managed API | ₹6,000 integration/support | ₹1.80 per request | Vendor outages, price or model changes, data-sharing eligibility |
| Device first | ₹24,000 device QA/support | 60% served locally, remaining 40% eligible and consented to the same API | Local model readiness, download size, older hardware, battery |
| Self-hosted | ₹35,000 operations plus ₹30,000 per 50,000-request capacity block | ₹0.15 per request for other delivery costs | On-call staffing, capacity steps, patching, failover |

<details>
<summary>Price three traffic levels and test a provider-response adapter swap</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from math import ceil
from decimal import Decimal as D
for traffic in (1000,50000,200000):
    api = 6000 + traffic*D("1.80")
    device = 24000 + traffic*D(".40")*D("1.80")
    host = 35000 + 30000*ceil(traffic/50000) + traffic*D(".15")
    print(f"{traffic:,} requests | API {api:.0f}, device first {device:.0f}, host {host:.0f} INR")
assert 24000+200000*D(".70")*D("1.80")==276000

def normalize(provider, raw):
    if provider == "A":
        item, grams = raw["sku"], raw["grams"]
    elif provider == "B":
        item, grams = raw["product"]["id"], raw["weight_g"]
    else:
        raise ValueError("unsupported provider")
    if not isinstance(item,str) or type(grams) is not int or grams <= 0:
        raise ValueError("invalid draft")
    return (item, grams)
a = normalize("A", {"sku":"onion","grams":500})
b = normalize("B", {"product":{"id":"onion"},"weight_g":500})
assert a == b == ("onion",500)
print("Both fixture adapters:", b)
```

Local output (Python 3.13.14):

```text
1,000 requests | API 7800, device first 24720, host 65150 INR
50,000 requests | API 96000, device first 60000, host 72500 INR
200,000 requests | API 366000, device first 168000, host 185000 INR
Both fixture adapters: ('onion', 500)
```

</details>

At low volume the API wins under these assumptions. At 50,000 the device-first option costs ₹60,000 and hosting ₹72,500. At 200,000 device-first costs ₹168,000 versus ₹185,000 for hosting. A model on a phone can avoid a provider bill while adding device support work. If only 30% qualify locally at 200,000 requests, the hybrid costs ₹276,000 and the ordering changes. If the remainder declines cloud processing, estimate manual completion and lost coverage separately.

Apple exposes model availability at runtime. Segment installed devices by readiness and language rather than multiplying total downloads by a flagship benchmark. Simulate the morning peak for a hosted service: if the queue exceeds its response deadline, cheap overnight idle capacity cannot rescue that checkout. [Apple · Model availability](https://developer.apple.com/documentation/foundationmodels/detecting-available-apple-foundation-models)

## Try leaving a provider before signing

Define a product-owned draft schema and validate it at the adapter boundary. The worksheet swaps two differently shaped synthetic responses and checks that both produce the same normalized item and weight. A complete migration also has to preserve streaming and cancellation behavior, error semantics, observability, data location and deletion. Run redacted production-shaped requests in shadow mode. Include unusual units, refusals and malformed output. Measure engineering hours and any quality deterioration. AWS describes using representative samples and evaluation criteria during migration. [AWS · Model migration and comparison](https://aws.amazon.com/blogs/machine-learning/aws-generative-ai-model-agility-solution-a-comprehensive-guide-to-migrating-llms-for-generative-ai-production/)

I’d choose managed inference for an early consented pilot under the low-volume assumptions, with manual fallback when cloud processing is unavailable. Reopen the decision when observed device coverage crosses the modeled threshold, peak traffic forces another capacity block, the provider changes its terms or the task moves into a more sensitive data class. A decision with a revisit trigger is easier to defend than a three-year prediction about model prices.

## Related reading

- [Route a mobile AI request when the local model might be unavailable](../mobile-ai/on-device-cloud-ai-routing.md)
- [What does one correct AI outcome actually cost?](cost-per-correct-ai-outcome.md)
- [If a rival bought the same model tomorrow, why would customers stay?](ai-defensibility-model-swap.md)

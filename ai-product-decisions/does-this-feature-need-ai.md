# Does this order form need AI?

A shopkeeper who enters the same six baskets every morning may need a **repeat yesterday’s order** button. Ask for three recent orders that were actually hard to enter before asking for an AI budget. A voice note with a mid-sentence correction might be one. Fifteen orders for the same crate probably aren’t.

The founder’s decision is which experiment deserves a week of the merchant’s time. In the [voice-order exercise](../mobile-ai/hinglish-voice-to-order.md), adding a few bilingual terms and a second word order recovered three additional clear requests. A two-item order still fell through. That gives a model a specific job to audition for. The product remains useful on days the model is unavailable.

## Put a price on the review screen

Consider four designs. A better form remembers units and recent products. Rules fill what they understand and hand the rest back. A model drafts every basket for confirmation. A fourth design sends only the rule parser’s unresolved messages to the model, subject to the merchant’s data-sharing choice. Each has a human cost. A blank form takes time to fill. A plausible wrong answer takes time to notice.

Here is my **illustrative decision memo** for 100 attempted orders per design. The data are assumptions constructed to make the decision inspectable. Active minutes include onboarding allocated to this batch, corrections and abandoned attempts. A verified order has the right item, quantity and unit. A person costs ₹300 per active hour. Figures exclude fixed product engineering.

| Design | Active minutes | Verified orders | Variable service cost |
|---|---:|---:|---:|
| Recent-items form | 100 | 98 | ₹0 |
| Rules and manual fallback | 75 | 98 | ₹0 |
| Model drafts everything | 80 | 96 | ₹120 |
| Rules, then model on misses | 70 | 98 | ₹45 |

<details>
<summary>Recalculate a four-way pilot decision with different correction times</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from decimal import Decimal as D

rows = [("form",100,98,0), ("rules",75,98,0),
        ("model",80,96,120), ("hybrid",70,98,45)]
for name, minutes, verified, service in rows:
    labor = D(minutes) * 300 / 60
    per_hour = D(verified) * 60 / minutes
    unit_cost = (labor + service) / verified
    print(f"{name:6} {per_hour:.1f} verified/hour  INR {unit_cost:.2f}/verified")
assert (75-70)*300/60 == 25
```

Local output (Python 3.13.14):

```text
form   58.8 verified/hour  INR 5.10/verified
rules  78.4 verified/hour  INR 3.83/verified
model  72.0 verified/hour  INR 5.42/verified
hybrid 84.0 verified/hour  INR 4.03/verified
```

</details>

In this scenario the hybrid buys back five minutes against rules. Those five minutes are worth ₹25 to the shop at the assumed rate. The service costs ₹45. The hybrid handles more orders per active hour, yet rules have the lower variable cost per verified basket. A queue at closing time could make those minutes worth more. Ask the merchant whether freeing that time changes sales or simply changes when someone takes a break.

On the separately run eight-message challenge in D06, rules alone gave two exact clear baskets and correctly withheld three unclear or cancelled requests. The local model gave two exact clear baskets and one appropriate withhold. If the rules' two complete baskets bypass the model and the other six messages go to it, the hybrid recovers one more complete basket but also proposes wrong weights for unclear requests. A merchant still has to intervene. This is measured component behavior on synthetic text; the minutes and rupees above remain assumptions. It makes the next field test quite specific: does the time saved on multi-item notes outweigh the time spent checking uncertain quantities?

## How I would run the decision past a buyer

Start with the merchant’s existing form and label yesterday’s difficult messages independently. In a first session, use synthetic equivalents and randomize the presentation order so a remembered basket doesn’t give the fourth design an easy win. In a later live pilot, assign whole shops or operators consistently where a shared packing desk would mix variants. Record every assignment, decline, timeout and abandonment. Compare the same languages, basket sizes and training period. Firebase describes assigning users to experiment variants and evaluating a chosen goal; choose confirmed, correct orders as that goal and audit a sample of apparently successful ones. [Firebase · A/B testing](https://firebase.google.com/docs/ab-testing)

Kakao Mobility describes a shipped delivery-entry feature that extracts fields from customer messages. Its setting gives a founder a concrete reference design, including how to handle requests that exceed the local path. Its adoption and savings cannot settle what a produce merchant will pay. [Android Developers · Kakao Mobility case study](https://developer.android.com/blog/posts/kakao-mobility-uses-gemini-nano-on-device-to-reduce-costs-and-boost-call-conversion-by-45)

My decision with this worksheet would be to ship recent items and trial the rules. Keep a redacted queue of unresolved cases with permission. Reopen the model decision when a held-out comparison shows enough *additional* correct orders or minutes saved to cover inference, corrections and support. Before any scale-up, ask one harder question: will the merchant keep using it when the trial team stops correcting drafts for them?

## Related reading

- [Turn Hindi-English voice notes into editable orders](../mobile-ai/hinglish-voice-to-order.md)
- [Would You Launch or Fund a Vibe-Coded MVP?](vibe-coded-mvp-due-diligence.md)

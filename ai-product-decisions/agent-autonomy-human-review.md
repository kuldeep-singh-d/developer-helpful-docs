# How much autonomy should a scheduling agent have?

A dispatcher asks the assistant to find a time, then leaves to answer the phone. Has the company authorized it to reserve a slot, email the customer or charge a deposit? Those are three different promises. Give the assistant the smallest one the dispatch team can price and reverse.

A draft can waste a minute. A confirmed booking can displace another customer. A cancellation can leave somebody waiting at a locked building. Define authority per action and account. Record what was approved, who approved it, which details were shown and when approval expires. OpenAI describes tool-level approval boundaries; NIST’s generative AI profile gives organizations a framework for documenting context, oversight and risk. Neither document can choose your dispatcher’s risk tolerance. [OpenAI · Guardrails and human review](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals) [NIST · Generative AI profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

| Action | Authority I’d grant in a pilot | Recovery owner |
|---|---|---|
| Find open times | Read permitted availability and draft a proposal | Dispatcher corrects suggestion |
| Hold one low-impact slot | Only under explicit standing authorization, a current available slot, an expiry and a per-account cap | Scheduling service releases expired hold |
| Confirm or change an appointment | Show exact revision and require explicit confirmation | Dispatcher reconciles service receipt |
| Cancel, charge or share customer details | Separate authority for the specific consequence | Named operations or billing owner |

## What does one fewer approval actually buy?

The tabletop below compares draft-only, approval for every execution, and bounded execution for reversible holds. Six incoming jobs include a draft for the wrong slot, an expired grant and a high-impact action. In the bounded case the wrong slot still lies within the customer's broad grant. The system is authorized to create a hold there, but it misunderstood the customer. Account permission and correct intent are separate checks.

The model assumes a reviewer catches every wrong proposal and handles expired grants outside the queue. Each review costs ₹10, each hold correction ₹60 and each automatically executed hold costs ₹1. These are illustrative staff and processing costs, not current vendor prices. Draft-only requires a person to complete each allowed action manually, at an assumed ₹15. All policies reject the expired grant.

<details>
<summary>Compare authority policies on the same six synthetic booking requests</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
# action, valid grant, intended slot correct
jobs = [("hold",True,True),("hold",True,True),("hold",True,False),
        ("book",True,True),("book",True,True),("hold",False,True)]
for policy in ("draft", "approve", "bounded"):
    manual = reviews = automatic = wrong = denied = 0
    for action, grant, correct in jobs:
        if not grant:
            denied += 1
        elif policy == "draft":
            manual += 1
        elif policy == "bounded" and action == "hold":
            automatic += 1
            wrong += int(not correct)
        else:
            reviews += 1
    cost = 15*manual + 10*reviews + automatic + 60*wrong
    assert denied == 1
    print(policy, "manual",manual,"reviews",reviews,"auto",automatic,
          "wrong holds corrected",wrong,"denied",denied,"cost INR",cost)
```

Local output (Python 3.13.14):

```text
draft manual 5 reviews 0 auto 0 wrong holds corrected 0 denied 1 cost INR 75
approve manual 0 reviews 5 auto 0 wrong holds corrected 0 denied 1 cost INR 50
bounded manual 0 reviews 2 auto 3 wrong holds corrected 1 denied 1 cost INR 83
```

</details>

The bounded service saved reviews but made one bad hold and spent more after correction. Reverse that assumption if recovery is cheap or human review is slow: the same code gives you a sensitivity test. In a real pilot sample *apparently successful* holds as well as escalations. Otherwise the cheapest policy can be the one that never discovers its mistakes. AWS describes tracing inference and execution costs by session; add reviewer minutes, exception handling and actual recovery to that ledger. [AWS · Cost per successful task](https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/)

Before increasing authority, deliberately change a draft after approval, replay a callback and remove a user’s grant while work is queued. Ask the operator to identify every resulting booking and reverse one in staging. Stop automatic execution immediately on an action outside its grant; preserve read-only status and manual recovery. A technically reversible hold still has a deadline: if the window closes before an operator sees the mistake, its nominal reversibility is meaningless.

For this workload I’d start with drafts or explicit confirmation, pick one genuinely low-cost class of hold and shadow it. Expand only when observed wrong actions, reviewer load, recovery time and cost per correctly completed job meet terms agreed with the customer. D10 shows the server transaction needed after approval.

## Related reading

- [Turn an AI booking suggestion into one approved appointment](../mobile-ai/mobile-agent-action-approval.md)
- [What does one correct AI outcome actually cost?](cost-per-correct-ai-outcome.md)

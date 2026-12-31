# How to stop a mobile AI retry loop before the next app release

At lunch a shopkeeper taps **Read voice note**. The transcription service times out. An old version of the app tries again. The merchant moves to the paper order book, but the phone keeps trying. Which switch can the on-call engineer flip without waiting for that phone to install an update?

Put the decision to spend money at the backend that holds the provider credentials. Authenticate the merchant, look up the feature policy, and reserve budget before starting work. A remote flag in the UI helps the merchant understand what happened. An old binary can ignore it, so the server has to enforce the same decision for every supported request path. Firebase’s production checklist discusses App Check, rate limits, monitoring and remote configuration. Each solves a different part of this problem. [Firebase AI Logic · Production checklist](https://firebase.google.com/docs/ai-logic/production-checklist)

## Decide how much can escape during an outage

Suppose a provider accepts the request and the response is lost. A timeout contains no proof the work was free. Record one operation ID per user action and one attempt ID per provider call. Bound attempts, output length, processing time, user quota and the total amount reserved across all users. Resolve duplicate client submissions against the stored operation. For an unknown outcome, reconcile with the provider if possible. Release a reservation only when you know what was consumed or its expiry policy has accounted for the risk.

Keep policy decisions off the fragile path. A safe default for an optional new inference is **manual entry** if the server cannot establish a fresh policy. Preserve saved drafts and receipts. Specify what happens to work already in flight: stopping new calls cannot recall a request already accepted.

## A six-second tabletop drill

The script advances a logical clock by one second per order. A deliberately old client sends three requests for each of six distinct actions. Every upstream attempt times out. At second two the operator disables new inference. At second four the configuration service becomes unavailable. The protected version allows at most one upstream attempt per action and two per user for the entire drill; a failed action routes to the form. For the comparison, the unprotected client has no manual fallback. The assumed ₹2 per attempt is an exposure estimate, including calls whose outcome we cannot see.

<details>
<summary>Replay a timeout storm against an old client and a server-side limit</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
def admit(policy, remaining, already_attempted):
    return policy is True and remaining > 0 and not already_attempted

def drill(protected):
    calls = 0
    manual_paths = 0
    attempted = set()
    for second in range(6):
        action = f"order-{second}"
        enabled = second < 2 if second < 4 else None
        for _ in range(3):
            if protected:
                if not admit(enabled, 2 - calls, action in attempted):
                    continue
                attempted.add(action)
            calls += 1  # Each provider attempt times out.
        if protected:
            manual_paths += 1
    return calls, manual_paths, calls * 2

assert drill(False) == (18, 0, 36)
assert drill(True) == (2, 6, 4)

# Test each guard on its own. In the timeline the switch and quota overlap.
assert admit(True, 1, False)
assert not admit(False, 1, False)   # Explicit stop, budget remains.
assert not admit(None, 1, False)    # Configuration unavailable, budget remains.
assert not admit(True, 0, False)    # Quota exhausted with a healthy control plane.
assert not admit(True, 1, True)     # Duplicate on an enabled route.
for mode in (False, True):
    print("protected", mode, "| attempts, manual paths, assumed INR:", drill(mode))
```

Local output (Python 3.13.14):

```text
protected False | attempts, manual paths, assumed INR: (18, 0, 36)
protected True | attempts, manual paths, assumed INR: (2, 6, 4)
```

</details>

The protected run forwarded two calls across six actions, compared with eighteen. The stop took effect at logical second two on the enforcing server, including for the old client. That is an immediate policy change in this simulation, **not a measured fleet propagation time**. The six manual paths count the opportunity to finish; actual merchant completion requires observing the form. One region with stale configuration could change the result.

## Make the exercise useful during an incident

Test across two service instances with the same user and operation ID before relying on a quota. The budget reservation and operation lookup need a shared atomic boundary. Have a second operator disable inference during a burst, then read the last accepted attempt time in each region. Track calls per distinct action, reserved and billed cost, verified manual completions and time from decision to last new call. Alert on a rising gap between attempts and completed drafts. A bill alert alone arrives too late to bound spending.

AWS’s agent cost breakdown attributes costs at the session and individual model-call level; a session can include several inference and tool steps. That is why I’d keep both operation and attempt identifiers in a cost ledger, while keeping customer speech out of it. Re-enable a small cohort after the provider recovers, keep the cap, and check that queued requests from yesterday still have a willing user before replaying them. [AWS · Cost per successful task](https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/)

## Related reading

- [React Native Network and API Debugging](../react-native/network-and-api-debugging.md)
- [Turn Hindi-English voice notes into editable orders](hinglish-voice-to-order.md)
- [What does one correct AI outcome actually cost?](../ai-product-decisions/cost-per-correct-ai-outcome.md) turns retries and review time into the cost per correct order.

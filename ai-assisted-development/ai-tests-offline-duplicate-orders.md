# Can AI-written tests catch a second order after a timeout?

Ask a coding assistant to “test retry” and it may faithfully check that the HTTP client is called twice. That assertion passes both when the shop receives one order and when it receives two. For a buyer ordering the same tomatoes twice on purpose, the opposite error is just as expensive. A server that silently merges two purchases can leave the shelves empty.

I’d put these two sentences in the brief: **one confirmed intent creates one order, regardless of delivery attempts; two confirmed intents create two orders even when their baskets match.** Tell the assistant where it may inject a timeout. Keep the assertions about stored orders and visible receipts under separate review.

## Find out what the tests can see

D01 drops a real loopback reply after the database commits. This smaller test models a service as a list of committed operation IDs and the receipt currently visible on the phone. Each column in its output is an independent acceptance case. Each broken version changes one decision. A flagged case means the check caught that version. The healthy version is a control for false alarms.

<details>
<summary>Run the mutation matrix and compare each case with the healthy implementation</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
def evaluate(fault):
    def count(intents, restarted=False, expired=False):
        rows = []
        for index, intent in enumerate(intents):
            if expired and fault != "ignore session": continue
            key = intent
            if fault == "new retry key": key = (intent, index)
            if fault == "lose pending" and restarted and index: key = (intent, "restart")
            if fault == "basket key": key = "same basket"
            if key not in rows: rows.append(key)
        return len(rows)
    active = "B"
    visible = active
    late_receipt = "A"
    if fault == "late overwrite" or late_receipt == active:
        visible = late_receipt
    return {"double tap/reconnect": count(["A","A"]) == 1,
            "restart": count(["A","A"], restarted=True) == 1,
            "second purchase": count(["A","B"]) == 2,
            "expired": count(["A"], expired=True) == 0,
            "late receipt": visible == active}

for fault in ["healthy","new retry key","lose pending","basket key","ignore session","late overwrite"]:
    failures = [name for name, passed in evaluate(fault).items() if not passed]
    assert bool(failures) == (fault != "healthy")
    for _ in range(50):
        repeated = [name for name, passed in evaluate(fault).items() if not passed]
        assert repeated == failures
    print(fault, "=>", ", ".join(failures) or "all pass")
```

Local output (Python 3.13.14):

```text
healthy => all pass
new retry key => double tap/reconnect, restart
lose pending => restart
basket key => second purchase
ignore session => expired
late overwrite => late receipt
```

</details>

The success-only submit would miss every defect here. The repeat-purchase case catches a tempting “fix” that deduplicates on basket contents. The expired-session check catches a request that should never have reached the store. The late-receipt check catches the client painting the previous order into the current screen even when the server’s counts are perfect.

A stable operation ID has to survive process recreation, belong to the authorized account and arrive at a server that actually honors it. Stripe’s documentation describes repeated-key behavior, retention and parameter comparison for its own API. For another service, request its contract, including what happens after expiry. React Native’s testing guide explains why component tests in JavaScript cannot exercise all native behavior. Keep an actual relaunch and a persisted database in your integration plan. [Stripe · Idempotent requests](https://docs.stripe.com/api/idempotent_requests) [React Native · Testing overview](https://reactnative.dev/docs/testing-overview)

## Write the acceptance cases before showing the implementation

Give an agent the checkout contract, a synthetic shop and a transport that can commit then lose the reply. Request separate tests for double tap, reconnect, process loss, sign-out and an old response arriving after account switching. Require the tests to examine both the order records and the active account’s screen. A timer stub that simply rejects before the commit is too easy.

For an independent evaluation, have a reviewer reserve one behavior (for example, a second deliberate purchase) before the agent sees the fixtures. Record which mutants each proposed suite catches, false alarms on the control, and repeat failures after shuffled delivery schedules. In this article the scenarios and mutants are visible together. The repeated deterministic runs below check consistency, not an agent’s blind generalization or a production flake rate. I’d accept the generated tests when I can point to the exact bad customer outcome that makes each one fail.

For a separate trial I gave a local text model the lost-reply contract and four candidate failure points, withholding the deliberate second purchase. The runtime declined the request and produced no test plan. That run supplied no cases to grade, and it would be misleading to assign it a mutant-kill score. The executable matrix above remains the reproducible engineering result. Record refusals and unusable test proposals as coverage gaps when evaluating a real coding tool.

## Related reading

- [Vibe Coding in Mobile Application Development](vibe-coding-react-native-mvp.md)
- [React Native Mobile Testing and CI Strategy](../react-native/mobile-testing-and-ci-strategy.md)

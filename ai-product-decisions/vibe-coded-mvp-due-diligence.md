# Would You Launch or Fund a Vibe-Coded MVP?

Imagine the owner of a vegetable shop has agreed to try your checkout on Monday. You enter two kilos of tomatoes, tap **Place order**, and show her the receipt. She asks a reasonable question. “When my packer sees two tickets for the same customer, how does he know whether to pack two kilos or four?”

I’d fund a small piece of work to answer that question if the shop has a real order-entry problem and the founder can get the packer involved. I’d also let the founder put the prototype in the shopkeeper’s hands today, using made-up orders. I’d keep the paper order book in charge of Monday’s deliveries. Those are three different decisions, and “the app works” gives me too little information for any of them.

The shop is fictional. Its checkout comes from [D01, Vibe Coding in Mobile Application Development](../ai-assisted-development/vibe-coding-react-native-mvp.md). D01 contains React Native components, a TypeScript sender and an executable test server. It’s an unusually good starting point for diligence because a prospective investor can reproduce a failure as well as a success.

## Follow the tomatoes past the success screen

In D01 the server saved an order for 2,000 grams, then dropped the connection before the phone received its receipt. I reran the published experiment. When the client retried with a fresh checkout identifier, the server returned success and held **two orders for 4 kg in total**. When it reused the original identifier, the server also returned success and held **one order for 2 kg**. Reusing that identifier with a changed quantity produced a conflict. Twelve concurrent requests sharing a fresh identifier for a separate purchase added one new order.

Now stand beside the packer. Even with one order in the database, a second service might accept a packing job and lose its acknowledgement. I tried that handoff separately with one saved order, two deliveries of the same job and a fresh database connection for each attempt. The plain version recorded **two packing tickets**. With a database rule allowing one ticket per order, it recorded **one**. The [short experiment](#reproduce-the-packing-ticket-check) runs without a phone, printer or cloud account.

Those are counts of database rows. Nobody packed or delivered tomatoes in either experiment. In a real shop a second ticket *could* reserve produce twice, distort available stock or send someone out on an unnecessary delivery. Even if the packer catches it, someone has to check what the buyer intended. If the buyer calls support, the useful answer is a receipt tied to the actual packing decision. A screenshot of a green tick won’t settle the bill.

The experiment assumes one whole delivery per order. A shop that splits deliveries needs a separate identity for each authorized shipment. I’d ask the shopkeeper about split deliveries before paying an engineer to enforce the wrong rule.

## What exactly are we approving?

| Decision | What the shop is allowed to do | Evidence I’d ask to see |
|---|---|---|
| Go for a demo | Try both quantity pickers with synthetic data. The packer receives nothing. | The founder can show the interaction, explain its limits and observe whether the merchant can enter 750 g unaided. |
| Conditional go for a live pilot | One named shop, agreed hours and a daily cap. A person reconciles every app order against the shop’s order book before release to packing. | A signed test build on the pilot devices, verified shop access, a durable order and receipt after restart, a successful stop drill, and an operator who can reach the merchant. Close the blockers below **before** enabling live orders. |
| No-go for broad production on today’s evidence | Additional shops could rely on the app during business hours without its author watching each order. | Evidence from the pilot, account isolation across shops, recovery from a failed release, capacity at the expected peak, cost per fulfilled order and staffed support. |

A non-technical founder can run the first session. Ask the merchant to enter an order from yesterday’s *type* of basket using fictional details. Watch where they hesitate and how they correct a mistake. This is where a prompt-built interface earns its keep. For the live pilot, bring in an experienced engineer **before** the first customer record or automated dispatch. A short independent engagement can be enough to examine a small app. Someone still needs continuing authority and time to stop it on Monday.

## A due diligence scorecard filled in for D01

I use three evidence labels. **Demonstrated** means someone can repeat the check at the stated boundary. **Partial** means some part worked and the missing part matters to this decision. **Open** means the evidence packet contains no demonstration. An open item that could expose a customer’s order or release unwanted goods blocks a live pilot. Several good scores elsewhere cannot cancel it. The owners below are proposed roles for the fictional team.

| Finding and evidence today | Exposure and severity | Accountable owner and next acceptance check |
|---|---|---|
| **Order identity · Demonstrated locally.** Stable identifiers survived retries in one running test server. A new identifier doubled the order. | High for a live pilot. A retry can become a second purchase. | Backend lead demonstrates the same invariant on the pilot database after a service restart, including an intentional second purchase. |
| **Packing · Partial.** A unique ticket worked in the local exercise. D01 has no fulfillment integration. | Critical before automatic dispatch. Two tickets can reach the same packer. | Operations lead reconciles order, ticket and packed weight in a shadow shift. Keep manual release until a repeated job produces one authorized dispatch end to end. |
| **Phone recovery · Partial.** D01 tested sender responses and callbacks with stand-ins. Native keyboard delivery, offline reopening and release performance are unverified. | High where a customer can order again after reopening. A missed keyboard tap is lower severity if the user can recover. | Mobile lead puts a signed build on each supported pilot platform, loses a reply, closes and reopens the app, then retrieves the original receipt. Record the build and devices. |
| **Account and data boundaries · Open on the server.** The sender checks the selected account and shop. The example server has one synthetic shop and no sign-in or status endpoint. | Critical before real customer data. The team cannot yet demonstrate who may read a receipt. | Backend lead demonstrates authorized receipt lookup and isolation with two synthetic shop accounts. Founder signs off on the data map and retention period. |
| **Handoff and rights · Open.** The repository supplies runnable examples. It contains no complete mobile build, company access inventory or contributor agreements for a startup. | High before onboarding. The founder may depend on one person to release a fix or establish distribution rights. | Founder and independent engineer perform the handoff below and record any missing grant, license or account owner. |
| **Recovery, capacity and cost · Open.** The checkout ran on loopback with an in-memory database. The 12 requests exercised one key in one process. | High before broader release. A restart, rush of distinct orders or support backlog could interrupt trading. | Service owner restores a disposable backup, times reconciliation and tests distinct orders at the merchant’s observed peak. Operations lead prices the resulting workload. |

D01 also proposed a timed comparison of prompt-led and checklist-led work. It hasn’t been run. Neither the table nor the local timings of a test script can tell an investor how many engineer-weeks AI saved.

## The hour I’d spend with the founder and a second engineer

Give the second engineer a clean checkout of the *candidate product*, a separate test account and a short runbook. Let the original developer watch quietly. D01 provides enough to rerun the local order experiment. For an investee claiming a deployable mobile product, ask for these four demonstrations as well.

1. **“Can someone else ship it?”** Build the agreed revision, install it on a pilot phone and identify which backend it contacts. Ask the engineer to deploy a harmless change to staging using their own access. If the build works only on the author’s laptop, record the missing dependency or permission, its owner and the next demonstration date.
2. **“What does the company control if the author leaves?”** Have the founder show the repository organization, cloud billing and admin roles, domain, database backups, store enrollment, signing arrangements and recovery contacts. Inspect redacted role screens. Keep credentials out of the diligence packet. GitHub recommends at least two organization owners. Apple gives its Account Holder specific duties, including accepting agreements. Ask who holds each role and how a successor would assume it. [GitHub ownership continuity](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/maintaining-ownership-continuity-for-your-organization) · [Apple Developer Program roles](https://developer.apple.com/help/account/access/roles/)
3. **“Can we change the shop’s rules?”** Add coconuts sold by the piece while an older tomato order is waiting to sync. Ask the second engineer to trace the change through pricing, storage, receipts and packing. Watch whether the old order still means 2,000 grams. A single well-tested units conversion is inexpensive debt. Repeated, inconsistent conversions across the phone, server and printer make the next product change hard to price.
4. **“Can the operator recover before the next delivery?”** Rehearse a bad release in staging. Pause new dispatches, keep receipts readable, restore a backup into an isolated environment and reconcile orders accepted since that backup. Record who made the decision, elapsed time and which orders need manual attention. The merchant sets the tolerable interruption and loss. A dated restore record is stronger evidence than a backup invoice. [AWS guidance on testing recovery](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel09-bp04.html)

Repository access answers only part of the ownership question. Request the contributor and contractor agreements, the dependency and asset license inventory, and the terms that applied to any code-generation service used. Ask who can use, modify, distribute or transfer each material component. Send gaps to counsel before relying on the company’s rights. Separately ask who can export merchant records when a shop leaves and who must delete which copies. A founder who can log into the database may still need to settle these questions with the merchant. [GitHub’s guide to open-source licensing](https://opensource.guide/legal/)

For privacy, trace one synthetic order from phone to receipt, crash report, backup and deletion. Does a delivery address appear in a support screenshot or coding-agent prompt? Why retain it after delivery? Who can see it and for how long? The synthetic D01 runs establish no customer-data practice. Before onboarding, ask for a sample redacted trace, a list of processors, a deletion check and an accountable contact. The FTC’s business guidance gives the founder a sensible first question for each field: do we need to collect it at all? [FTC, *Start with Security*](https://www.ftc.gov/business-guidance/resources/start-security-guide-business)

## How much work is hiding behind the demo?

Ask for an estimate against a named acceptance check. “Two weeks to production” tells me very little when the same team hasn’t shown that it can build the app. Here is an **illustrative review budget** for a candidate that already has a buildable app, staging access and a durable backend. These are proposed time boxes for one experienced engineer, not measurements from D01.

| Work to buy first | Allowance | What the founder receives |
|---|---:|---|
| Clean build, access inventory and tracing one checkout | 0.5–1 engineer-day | Repeatable install or a documented blocker, plus the people needed to resolve it |
| Exercise replay, account switching, app restart and one changed quantity rule | 1–2 engineer-days | Recordings, relevant order and ticket counts, and a ranked defect list |
| Rehearse pausing dispatch and restoring staging with the operator | 0.5–1 engineer-day | Recovery time, unresolved orders and a written pilot decision |

That’s **2–4 engineer-days of investigation**, plus the operator’s time. For a narrow fix in an otherwise working system, I’d provisionally allow another half to one engineer-day to change a local quantity parser and add regression tests, assuming the shop has settled the units and no stored record changes. Durable receipt recovery across accounts needs a different estimate: inspect authentication, storage, existing order IDs and supported app versions first. D01 supplies none of the deployable infrastructure assumed by the review budget. Quoting a total build cost from its snippets would hide most of the work.

**Improve** the existing app when the failure is local and a test can pin down the expected behavior. **Refactor** when several screens invent their own checkout identity but the installed clients and order history are worth preserving. Introduce a single order-submission path and compare old and new behavior in staging. **Rebuild a bounded piece** when the current backend cannot durably identify orders or separate merchants and a trial change shows that retrofitting it would touch every write. Before replacing it, price data migration, compatibility with old phones and a way back. For D01, keep the picker and the replay fixture as references. Commission the missing service when a merchant pilot justifies it. The fact that an agent wrote code settles none of those choices.

A separate operating budget helps put remediation in perspective. Suppose, purely for planning, a pilot verifies **200 fulfilled orders** in a month. Budget ₹2,000 for hosting, logs and backups. Assume 10 exceptions take 12 minutes each at ₹600 per staff-hour. That adds ₹1,200, or **₹16 per fulfilled order** including infrastructure. If exceptions double with order volume unchanged, the cost is **₹22 per order**. This excludes development, produce, delivery and refunds. The checkout example makes no model call when a customer orders. Track any coding-assistant subscription as development spend. Before expanding, replace these assumptions with invoices, exception-handling minutes and the merchant’s margin per fulfilled order.

## What would change an investment decision?

OpenAI reports shipping its Sora Android app in 28 days with four engineers. An instructive failure happened inside that successful launch: the team abandoned its first attempt to generate the app from the iOS code in one prompt. Engineers supplied architecture and working examples before delegating smaller features. For a founder quoting the headline, I’d ask, “Who on your team can recognize and discard the first attempt?” The company’s report describes its own team and starting assets. [OpenAI’s Android engineering account](https://openai.com/index/shipping-sora-for-android-with-codex/)

A different setting produced a different cost. In early 2025, METR randomized AI access across 246 real issues from 16 experienced open-source contributors. These engineers took 19% longer on average on the AI-allowed issues in repositories they knew well. In its February 2026 follow-up METR explained that, among other difficulties, developers reluctant to give up AI increasingly opted out. Neither study prices this shop’s maintenance work. I’d use the second-engineer change exercise to estimate it. [METR’s randomized study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) · [METR’s follow-up](https://metr.org/blog/2026-02-24-uplift-update/)

DORA’s 2025 industry report concluded that teams’ existing engineering practices shape what they get out of AI. One way for an investor to examine that claim at a particular startup is to ask for its last failed change: who noticed it, who could stop it and how did they know recovery was complete? A team that can show a failed trial and the subsequent fix has given you more to evaluate than a team that counts generated features. [DORA’s 2025 report](https://dora.dev/research/2025/dora-report/)

For this fictional shop, I’d record three decisions.

- **Go for discovery.** Let the merchant compare two ways to enter quantities. Ask how many orders need corrections today and whether the merchant will give staff time for a trial. A technically sound checkout still needs a buyer.
- **Conditional go for milestone funding.** An angel could finance the independent build, handoff and shadow shift with a fixed review date. Before releasing the next tranche, request the engineer’s findings, the merchant’s willingness to continue, a priced remediation plan and a named operator. If the only evidence returned is another demo video, keep the milestone open.
- **No-go today for live automatic fulfillment or broad launch.** For the first live pilot I’d propose one merchant and at most 20 manually reconciled orders per staffed day, subject to the shop’s capacity. Pause intake on the first unexplained duplicate, cross-shop receipt or failure to reconcile by packing time. The operator switches to the paper book and the engineer investigates using the original order references. Agree on the exit review with the merchant in advance. Broader release needs successful recovery, enough observed peak volume to staff support, and merchant agreement that the time saved is worth the cost. A new color scheme and additional payment methods can wait. [Google SRE on evaluating a limited rollout](https://sre.google/workbook/canarying-releases/)

I’d decline even the next funding milestone if the founder refuses an independent build or cannot establish authority to use the merchant’s data. An identified gap with an owner and a feasible remedy is something an investor can price. Refusal to produce the evidence leaves the size of the obligation unknown.

The most useful person at Monday’s demo might be the packer. Give him the two tickets and the order book. If he can show which ticket to release, who can stop the other one, and what the customer will hear when she calls, the founder has something concrete to take back to an investor.

## Reproduce the packing-ticket check

<details>
<summary>Run the two-attempt handoff with Python and SQLite</summary>

Save this as `packing.py` in a scratch directory. Run it with Python 3 and SQLite 3.24 or later. Each variant gets a fresh temporary database, one order and two attempts to record the same ticket. Closing and reopening the connection models the worker losing its acknowledgement after commit. The temporary files are removed when the script exits.

```python
import sqlite3
from pathlib import Path
from tempfile import TemporaryDirectory


def run(path, protect_ticket):
    db = sqlite3.connect(path)
    db.execute("CREATE TABLE orders (id INTEGER PRIMARY KEY, grams INTEGER)")
    db.execute("CREATE TABLE tickets (order_id INTEGER)")
    if protect_ticket:
        db.execute("CREATE UNIQUE INDEX one_ticket ON tickets(order_id)")
    db.execute("INSERT INTO orders VALUES (1, 2000)")
    db.commit()
    db.close()

    # The worker commits a ticket but loses its acknowledgement.
    # A replacement worker receives the same job on a fresh connection.
    for attempt in range(2):
        db = sqlite3.connect(path)
        if protect_ticket:
            db.execute("""INSERT INTO tickets VALUES (1)
                          ON CONFLICT(order_id) DO NOTHING""")
        else:
            db.execute("INSERT INTO tickets VALUES (1)")
        db.commit()
        db.close()

    db = sqlite3.connect(path)
    orders = db.execute("SELECT COUNT(*) FROM orders").fetchone()[0]
    tickets = db.execute("SELECT COUNT(*) FROM tickets").fetchone()[0]
    db.close()
    return orders, tickets


with TemporaryDirectory() as folder:
    for label, protected, expected in [("plain", False, 2), ("guarded", True, 1)]:
        orders, tickets = run(Path(folder) / label, protected)
        assert (orders, tickets) == (1, expected)
        print(f"{label}: {orders} order, {tickets} packing ticket(s)")
```

```bash
# Compare packing tickets recorded for one order after the same job runs twice.
python3 packing.py
```

Observed on macOS arm64 with Python 3.13.14 and SQLite 3.50.4:

```text
plain: 1 order, 2 packing ticket(s)
guarded: 1 order, 1 packing ticket(s)
```

D01’s separate HTTP run used Node.js 24.10.0 and SQLite 3.50.4 on the same Mac. The packing exercise covers a single sequential replay at the ticket database. A physical printer, independent dispatch service or payment provider has its own acknowledgement and recovery behavior. A signed mobile build, device restart, independent release handoff, restore drill, load test and customer pilot remain unverified for this sample.

</details>

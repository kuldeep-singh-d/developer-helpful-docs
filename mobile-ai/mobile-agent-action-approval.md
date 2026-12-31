# Turn an AI booking suggestion into one approved appointment

The assistant suggests Tuesday at ten. The dispatcher changes it to eleven and switches apps. Which appointment was approved? A system that interprets “looks good” without recording the exact draft cannot answer that question after a restart.

Give the model permission to propose structured values: service, time zone, resource and duration. Show the normalized local time and affected resource to the dispatcher. Have an authenticated server own the transition from proposed to approved. Store the actor, current draft revision, immutable approved fields and a stable operation ID. Editing the time invalidates earlier approval. OpenAI’s guidance on tool approvals describes putting review at a tool boundary where real side effects occur. A generic “let the assistant manage my calendar” prompt is a weak record for a disputed appointment. [OpenAI · Guardrails and human review](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals)

```mermaid
stateDiagram-v2
    Draft --> Draft: edit and increment revision
    Draft --> Rejected: decline
    Draft --> Approved: confirm exact revision
    Approved --> Booked: reserve available resource
    Approved --> NeedsReview: slot taken
    Booked --> Booked: replay same operation
```

## Test the transaction separately from the conversation

The example combines approval and slot reservation in one local transaction. It reopens a temporary file-backed database before every attempt, so the repeated approval must recover its result from storage. A single row represents one fixed-duration slot on one resource. A real calendar allowing overlapping intervals needs interval-aware conflict detection. A replay first looks up the stored booking for this approved revision. A different account cannot use it. The unique slot constraint gives two dispatchers competing for the same time a decisive result.

<details>
<summary>Exercise a booking ledger with edited drafts, replay and a taken slot</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from pathlib import Path
import sqlite3
from tempfile import TemporaryDirectory

workspace = TemporaryDirectory()
ledger = Path(workspace.name) / "bookings.sqlite"
db = sqlite3.connect(ledger)
db.executescript("""
CREATE TABLE drafts(id TEXT PRIMARY KEY, owner TEXT, rev INTEGER, slot TEXT, state TEXT);
CREATE TABLE bookings(draft TEXT, rev INTEGER, slot TEXT UNIQUE, PRIMARY KEY(draft,rev));
INSERT INTO drafts VALUES ('A','North',2,'11:00','draft'), ('B','South',1,'11:00','draft'),
                         ('C','North',1,'15:00','rejected');
""")
def confirm(actor, draft, revision):
    with db:
        row = db.execute("SELECT owner,rev,slot,state FROM drafts WHERE id=?", (draft,)).fetchone()
        if not row or row[0] != actor: return "unavailable"
        if row[1] != revision: return "review edited draft"
        if row[3] == "rejected": return "declined"
        saved = db.execute("SELECT slot FROM bookings WHERE draft=? AND rev=?", (draft,revision)).fetchone()
        if saved: return "booked " + saved[0]
        try:
            db.execute("INSERT INTO bookings VALUES (?,?,?)", (draft,revision,row[2]))
        except sqlite3.IntegrityError:
            return "slot taken"
        db.execute("UPDATE drafts SET state='booked' WHERE id=?", (draft,))
        return "booked " + row[2]

for actor,draft,rev,expected in [
    ("North","A",1,"review edited draft"), ("North","A",2,"booked 11:00"),
    ("North","A",2,"booked 11:00"), ("South","A",2,"unavailable"),
    ("South","B",1,"slot taken"), ("North","C",1,"declined")]:
    # Reopen the durable ledger for every attempt, including the duplicate.
    db.close()
    db = sqlite3.connect(ledger)
    result = confirm(actor,draft,rev)
    assert result == expected
    print(actor, draft, rev, result)
assert db.execute("SELECT COUNT(*) FROM bookings").fetchone()[0] == 1
db.close()
workspace.cleanup()
```

Local output (Python 3.13.14):

```text
North A 1 review edited draft
North A 2 booked 11:00
North A 2 booked 11:00
South A 2 unavailable
South B 1 slot taken
North C 1 declined
```

</details>

The resource conflict and the replay are distinct. A conflict invites a fresh proposal and new approval. A lost reply calls for a status lookup under the original operation ID. Stripe documents idempotent request reuse and retention for its own endpoints. Check the calendar provider’s actual guarantees before putting its API behind your adapter. [Stripe · Idempotent requests](https://docs.stripe.com/api/idempotent_requests)

What if booking also sends a message or charges a deposit? Commit the authorized booking and a pending delivery record together. Have a worker send using a provider-supported stable key and record the provider receipt. On timeout, reconcile with that provider before reissuing. A local database rollback after sending an external email cannot unsend it.

The phone may save an *unapproved* draft offline. Keep the displayed availability timestamp and refresh the slot before confirmation. If the user approved online and lost the response, restore the pending operation for the matching account and ask the server for its status. Keep ambiguous outcomes visible to the dispatcher. In a pilot, count unwanted bookings, recovery time, expired approvals and whether a real cancellation undid all consequences. The following check exercises the transaction boundary with synthetic sessions. It never sends a customer a calendar invite.

## Related reading

- [Can AI-written tests catch a second order after a timeout?](../ai-assisted-development/ai-tests-offline-duplicate-orders.md)
- [React Native Authentication and Session Troubleshooting](../react-native/authentication-and-session-troubleshooting.md)
- [How much autonomy should a scheduling agent have?](../ai-product-decisions/agent-autonomy-human-review.md) prices the dispatcher’s review and recovery work.

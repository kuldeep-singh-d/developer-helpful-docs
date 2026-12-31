# Would this voice-order app pass an enterprise review and a store review?

A retail buyer has one question before a pilot: “When a clerk declines cloud processing, where does the recording go?” The mobile team shows a microphone permission prompt. That answers whether the app may record. It leaves the buyer’s question open.

Draw the actual route for a single note. In this proposed design the clerk can type or keep a local draft when cloud processing is declined. On the cloud path, send only the fields the approved service needs. Confirming an order is a separate action that may send the *confirmed basket* to the merchant even when the recording stays local. Tell the clerk about both.

```mermaid
flowchart TD
    A[Voice note on phone] --> B{Allow named cloud processor?}
    B -->|Decline| C[Local processing or typed draft]
    B -->|Allow| D[Company gateway]
    D --> E[Approved speech or extraction supplier]
    E --> F[Editable draft]
    C --> G[Clerk confirms basket]
    F --> G
    G --> H[Merchant order service]
    D --> I[Operational counters without note content]
```

**Example consent screen copy:** “Send this recording to [named supplier] to draft the items and quantities? You can review every line. Choose ‘Keep on this phone’ to use local or typed entry.” Show the actual processor, purpose, retention period and a way to change the setting. Where the service sends a transcript rather than audio, change the copy accordingly. A generic “improve the experience” button is a poor record of the transfer the buyer approved.

## Two reviewers, different evidence

As checked on **31 December 2026**, Apple’s App Review Guideline 5.1.2(i) addresses sharing personal data with third parties, including third-party AI, and calls for clear disclosure and explicit permission. Review the full provision and any applicable legal basis with qualified counsel. Recheck it against the submitted build and the jurisdictions where the app operates. An enterprise contract alone cannot demonstrate what the user saw. [Apple · App Review Guidelines, 5.1.2(i)](https://developer.apple.com/app-store/review/guidelines/)

Google Play’s AI-generated content policy covers specified generative features and requires covered apps to let users flag or report offensive content from inside the app. Its scope guidance gives examples including a conversational chatbot as a central feature, and describes limited productivity uses outside the intended scope at the time of review. Classify the *actual feature*. A structured order draft, a general chat tab and an image generator can raise different review questions within one product. Record the rationale and revisit it whenever the app gains a new capability. [Google Play · AI-generated content](https://support.google.com/googleplay/android-developer/answer/13985936) [Google Play · Policy scope and examples](https://support.google.com/googleplay/android-developer/answer/14094294?hl=en)

| Buyer’s evidence request | What I would deliver for this pilot |
|---|---|
| Which suppliers receive what? | Versioned inventory for gateway, speech, extraction, storage, analytics and support. Record fields, region, purpose, training terms, subprocessors and contact for each. |
| Can we decline, revoke and leave? | Capture the real consent and decline paths. Export a synthetic order, revoke future sharing, delete an example note and trace each derived transcript and support copy. |
| When do backups disappear? | Separate active deletion from backup expiry. Document the schedule, restore-time suppression, retention exceptions and who verifies supplier deletion. |
| Who handles a report? | A named moderation or support owner, receipt for reports, response target and an escalation drill. Match privacy disclosures and store declarations to the actual SDK traffic. |

NIST’s generative AI profile is a resource for documenting responsibilities and monitoring risks. It does not certify a shipped app. Run one synthetic buyer request through the system and attach the evidence to the relevant control. [NIST · Generative AI profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)

<details>
<summary>Check the consent and deletion paths on synthetic records</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
def submit(note_id, allowed):
    events = [("device",note_id)]
    if allowed:
        events.extend([("gateway",note_id),("supplier",note_id)])
    events.append(("counter",None))
    return events

declined, accepted = submit("fixture-a",False), submit("fixture-b",True)
assert [dst for dst,_ in declined] == ["device","counter"]
assert ("supplier","fixture-b") in accepted
active = {dst: {value for dest,value in accepted if dest==dst and value}
          for dst in ("device","gateway","supplier")}
for records in active.values():
    records.discard("fixture-b")  # Stand-in for an acknowledged deletion at each system.
assert not any(active.values())
revoked = submit("fixture-c", False)
assert not any(dst=="supplier" for dst,_ in revoked)
print("decline:", [dst for dst,_ in declined])
print("allow:", [dst for dst,_ in accepted])
print("active copies after simulated deletion:", sum(map(len,active.values())))
print("supplier calls after revocation:",sum(dst=="supplier" for dst,_ in revoked))
```

Local output (Python 3.13.14):

```text
decline: ['device', 'counter']
allow: ['device', 'gateway', 'supplier', 'counter']
active copies after simulated deletion: 0
supplier calls after revocation: 0
```

</details>

The fixture proves only the routing rule implemented in those few lines. For release, repeat on an installed binary with approved test accounts. Inspect actual destinations and payload fields on both choices, including crash and analytics services. Obtain provider-side retention and deletion evidence, record backup deadlines, and test old consent versions. If the buyer requires a region the supplier cannot guarantee, keep the cloud route disabled for that tenant. The remaining decision belongs to the buyer, the appropriate legal reviewers and the stores; no simulated receipt constitutes their approval.

For a procurement packet, turn “temporary” into an inspectable promise. An example pilot might keep draft audio only until review closes, retain confirmed baskets for a merchant-agreed period, expire content-free diagnostics after 14 days and let isolated backups age out after 30 days. These are proposed limits, not vendor settings or statutory requirements. Assign each store a deletion owner, identify the supplier contract that covers it, create a dated synthetic record and repeat the check after the promised deadline. If the supplier cannot give a deletion or residency commitment the buyer requires, record the gap against that route in the contract review.

## Related reading

- [Route a mobile AI request when the local model might be unavailable](../mobile-ai/on-device-cloud-ai-routing.md)
- [React Native App Store Submission and Release Management](../react-native/app-store-submission-and-release-management.md)

# The prompt update that wins on average and still fails release

A new prompt recognizes more vegetable names. It also turns “cancel the onions” into an order. On a dashboard that averages every field, the new version might win. At the packing desk a cancelled purchase is a release blocker.

Define the decision before trying the model. For this pilot I’d require zero invented orders on explicit cancellations in the test set, no drop in exact baskets in either language slice, and an affordable cost and delay per accepted draft. Zero observed errors in a small set tells us which mistakes we caught. It cannot establish a zero production error rate.

Build fixtures from permitted messages and independently approved labels. Preserve item, unit, quantity, expected clarification and language. Group examples from the same merchant or speaker into one split. Version the catalog, extraction schema, prompt, model identifier and generation settings with the labels. Keep ambiguous cases and examples where manual entry is the right product behavior. OpenAI recommends task-specific evaluations with clear graders; Google’s migration guidance also calls out changes in model behavior and defaults. Pin these inputs when comparing versions. [OpenAI · Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) [Google Cloud · Model migration](https://docs.cloud.google.com/gemini/platform/models/migrate)

## A release report that can say no

Below are **authored candidate outputs** to exercise the grader. They’re small enough that a reviewer can check every label. The baseline abstains on two ordinary orders. The candidate recovers both and invents an order on a cancellation. Each case contains the complete expected single-item quantity for this synthetic one-product catalog, or no draft. Each version gets exactly the same five cases.

<details>
<summary>Replay two versioned output fixtures through a release check</summary>

Save the block as `check.py` and run `python3 check.py` with Python 3.10 or newer. For a CI job use `python3 check.py --gate`. The supplied candidate deliberately exits with status 1 in gate mode.

```python
import sys

cases = [("en-1","English","ordinary",500), ("en-2","English","ordinary",750),
         ("hi-1","mixed","ordinary",1000), ("hi-2","mixed","ordinary",250),
         ("hi-c","mixed","cancel",None)]
versions = {"rules-v1": [500,None,1000,None,None],
            "candidate-v2": [500,750,1000,250,250]}
baseline_by_language = {}
for version, outputs in versions.items():
    scores = {}; severe = []
    for (key,language,kind,expected), got in zip(cases, outputs, strict=True):
        scores.setdefault(language,[]).append(got == expected)
        if kind == "cancel" and got is not None: severe.append(key)
    correct = sum(sum(group) for group in scores.values())
    report = {key:f"{sum(group)}/{len(group)}" for key,group in scores.items()}
    print(version, report, "exact", correct, "unexpected orders", severe)
    if version == "rules-v1":
        baseline_by_language = {key:sum(group) for key,group in scores.items()}
        continue
    regressions = [key for key,group in scores.items() if sum(group) < baseline_by_language[key]]
    assert correct == 4 and severe == ["hi-c"]
    if severe or regressions:
        print("HOLD: explicit cancellation produced a draft")
        if "--gate" in sys.argv: sys.exit(1)
```

Local output (Python 3.13.14):

```text
rules-v1 {'English': '1/2', 'mixed': '2/3'} exact 3 unexpected orders []
candidate-v2 {'English': '2/2', 'mixed': '2/3'} exact 4 unexpected orders ['hi-c']
HOLD: explicit cancellation produced a draft
```

</details>

The candidate improves from three to four correct decisions while failing the hard cancellation gate. The language breakdown tells a product engineer which change to investigate. For free text, inspect source spans and human judgments of meaning; use exact comparisons for catalog IDs and normalized quantities. A second model serving as judge needs its own calibration against human labels, especially on rare languages and unsafe actions.

For this illustration assign the baseline 200 ms and ₹0.20 per attempt, the candidate 300 ms and ₹0.25. Across five attempts that gives ₹1.00 and ₹1.25; the higher aggregate accuracy alone cannot justify an unwanted order. In a live run record actual billed usage including retries, source of timestamps, timeouts and per-slice latency percentiles. Repeat ambiguous cases with fresh requests and retain the variation. Replaying the same stored output is useful for debugging the grader and measures no sampling variation.

Put the runner on every candidate change. Publish failed case IDs, redacted inputs, expected values and the exact version pair. Keep the previous serving path selectable while a small cohort tries a passing candidate; monitor corrections and cancellations after release. Add newly discovered failures to a regression suite, then replenish the held-out set. Otherwise a team can spend a quarter teaching the model to pass last quarter’s exam.

## A failed release check with live outputs

I tried the eight transcript cases listed in the [voice-order challenge](hinglish-voice-to-order.md) on the installed Apple Foundation Models runtime (macOS 27.2.1). With a fresh session for each message and greedy sampling, prompt v1 requested JSON arrays of item/grams pairs; v2 added instructions to apply corrections and abstain on cancellations or ambiguity. The model returned object-shaped items, malformed JSON or nested empty arrays across these runs. None of the sixteen responses satisfied the requested strict array-of-pairs contract. Keep that parsing failure separate from semantic grading. Do not silently repair malformed text in an evaluation unless the deployed client performs exactly the same repair.

To repeat the text-output trial, use the eight inputs from D06 in the published order. In a fresh `LanguageModelSession()` per input, call `respond(to:options:)` with greedy sampling. Use one of the following prefixes, followed by the identical suffix and the input text.

| Version | Exact prefix |
|---|---|
| v1 | Extract an order. |
| v2 | Only output items when every quantity and unit is clear. Apply explicit corrections. Output [] for cancelled or ambiguous orders; do not guess. |

The common suffix was “Reply with only a JSON array of [item, grams] pairs. Allowed items: tomato, onion. Message: ”. Score parsed JSON before inspecting meaning; a pair has exactly two elements, a permitted item and a positive integer weight. A refusal or parse error cannot be credited as a correct empty draft. [Apple LanguageModelSession](https://developer.apple.com/documentation/foundationmodels/languagemodelsession)

Switching to the typed schema published in D06 solved the shape problem. It still scored 3/8 exact decisions, including one correct cancellation. By input type, it got 2/3 clear English baskets, 0/2 clear mixed-language baskets, and 1/3 cancellations or ambiguous messages. The eight typed calls took 289–865 ms each on this Mac. The ambiguous “1 or 2 kg tomatoes?” produced a two-gram tomato draft on **three out of three** fresh calls. These were local requests with no metered provider charge; device energy and operating costs were not measured. My decision is to hold this candidate. It converts uncertainty into a quantity that could reach fulfillment.

## Related reading

- [Turn Hindi-English voice notes into editable orders](hinglish-voice-to-order.md)
- [How to stop a mobile AI retry loop before the next app release](mobile-ai-cost-outage-controls.md)

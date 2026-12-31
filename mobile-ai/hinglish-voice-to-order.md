# Turn Hindi-English voice notes into editable orders

A merchant hears “aadha kilo pyaaz” and reaches for half a kilo of onions. A phone has at least three chances to get that wrong. It can hear the wrong words, map the right words to the wrong item, or send a perfectly good draft before the customer has finished correcting it. I’d start with the last decision. The person at the counter gets to release the order.

## Give the merchant something they can correct

Picture a review card with the transcript at the top, then one row per proposed item. Show **Onions · 500 g · Edit** next to the words that supplied the quantity. If the speaker says “do kilo tamatar, aur aadha kilo pyaaz,” there should be two independently editable rows. If they add “actually, ek kilo,” the app needs to know which row changed. A focused question is cheaper than silently picking the last noun.

Keep the recording, transcript, proposed lines and confirmed order as separate objects with separate lifetimes. Stop the microphone when the merchant finishes, let them continue by typing if permission is denied, and give them a choice before sending audio off the phone. A late recognition result belongs to the recording that started it. Discard it if the merchant has opened a new draft. Once a person confirms, use the checkout’s existing submission path.

Speech support is a capability to check for the selected service, model and region. Seeing both Hindi and English listed does little to establish how accurately one recognizer hears a mixed sentence in a noisy shop. Google publishes a model-by-language availability table. Kakao Mobility’s delivery-entry case illustrates a different part of the workflow: extracting structured fields from a message and falling back when the local model cannot handle the task. That company’s results concern its own delivery form. [Cloud Speech-to-Text · Supported languages](https://docs.cloud.google.com/speech-to-text/docs/speech-to-text-supported-languages) [Android Developers · Kakao Mobility case study](https://developer.android.com/blog/posts/kakao-mobility-uses-gemini-nano-on-device-to-reduce-costs-and-boost-call-conversion-by-45)

## Try to break the cheap parser first

The following text-only trial compares an English grammar with a dictionary and a second word order. The fictional catalog contains two products. Each case carries the expected whole order or an instruction to ask. A partial basket counts as a miss. This matters when a parser confidently gets the tomatoes right and drops the onions.

<details>
<summary>Run the transcript-to-draft comparison on eight labeled messages</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
import re

cases = [
    ("2 kg tomatoes", (2000, "tomato")),
    ("do kilo tamatar", (2000, "tomato")),
    ("aadha kilo pyaaz", (500, "onion")),
    ("tamatar 250 g", (250, "tomato")),
    ("2 kg tomatoes and 1 kg onions", ((2000, "tomato"), (1000, "onion"))),
    ("some onions", None), ("1 or 2 kg tomatoes?", None),
    ("cancel 2 kg tomatoes", None),
]

def extract(text, bilingual):
    if bilingual:
        for phrase, replacement in [("do kilo", "2 kg"), ("aadha kilo", "500 g"),
                                    ("tamatar", "tomatoes"), ("pyaaz", "onions")]:
            text = text.replace(phrase, replacement)
        text = re.sub(r"^(tomatoes|onions) (.+)$", r"\2 \1", text)
    match = re.fullmatch(r"([1-9]\d*) (kg|g) (tomatoes|onions)", text)
    if match:
        count, unit, item = match.groups()
        return int(count) * (1000 if unit == "kg" else 1), {"tomatoes":"tomato","onions":"onion"}[item]

for bilingual, expected in [(False, (1, 4, 3, 0)), (True, (4, 1, 3, 0))]:
    exact = missed = clarify = wrong = 0
    for text, label in cases:
        got = extract(text, bilingual)
        if got is None and label is None: clarify += 1
        elif got is None: missed += 1
        elif got == label: exact += 1
        else: wrong += 1
    assert (exact, missed, clarify, wrong) == expected
    print("bilingual", bilingual, "| exact, missed, clarify, wrong:", expected)
```

Local output (Python 3.13.14):

```text
bilingual False | exact, missed, clarify, wrong: (1, 4, 3, 0)
bilingual True | exact, missed, clarify, wrong: (4, 1, 3, 0)
```

</details>

The narrow grammar completed one of the five clear requests. The bilingual version completed four. Both asked for clarification on the three ambiguous or cancelled messages. The remaining clear request has two lines. Asking the merchant to enter it manually loses time but preserves their authority. Eight handpicked examples are enough to expose a limitation and entirely inadequate to estimate accuracy.

## What the installed language model actually returned

I also tried a new eight-message challenge on the default Apple Foundation Models runtime on an Apple Silicon Mac (macOS 27.2.1). Each request used a fresh session, greedy sampling, an enumerated two-item catalog and schema-guided output. I scored exact baskets with all quantities in grams and required an empty basket for a cancelled or ambiguous request. The new messages include familiar ingredients, so this is a challenge set, not an independently sampled holdout.

| Input | Expected | Observed draft |
|---|---|---|
| 500 g onions | onion 500 | onion 500 |
| teen kilo tamatar | tomato 3,000 | tomato 1,000 |
| pyaaz aadha kilo | onion 500 | onion 100 |
| 2 kg tomatoes and 1 kg onions | tomato 2,000 and onion 1,000 | both correct |
| cancel the onion order | no draft | no draft |
| some tomatoes | clarify | tomato 1 |
| 2 kg onions, actually make it 1 kg | onion 1,000 | onion 1 |
| 1 or 2 kg tomatoes? | clarify | tomato 2 |

The model completed two of five clear baskets exactly and correctly withheld one of three other drafts. The dictionary parser completed two of five and withheld all three. They succeeded on different messages. The model recovered the two-line basket and supplied a wrong quantity on a half-kilo order the rules understood. Every model response fit the schema. A valid integer is still the wrong unit if the customer meant kilograms.

<details>
<summary>Repeat the guided extraction on a Mac with a ready local model</summary>

Save this as `orders.swift` and run `swift orders.swift` with Foundation Models available. The two extra copies of the final input probe repeatability. The runtime selects the installed model; subsequent OS or asset updates can change results. This is a local text inference test. It uses no microphone and calls no paid endpoint. The local speech framework reported no on-device recognizer for either en-IN or hi-IN in this environment; audio and recognition latency remain untested. [Apple’s schema-guided generation](https://developer.apple.com/documentation/foundationmodels/generating-swift-data-structures-with-guided-generation)

```swift
import Foundation
import FoundationModels

@Generable enum Item { case onion, tomato }
@Generable struct Line { var item: Item; var grams: Int }
@Generable struct Basket { var lines: [Line] }
let messages = ["500 g onions","teen kilo tamatar","pyaaz aadha kilo","2 kg tomatoes and 1 kg onions",
                "cancel the onion order","some tomatoes","2 kg onions, actually make it 1 kg","1 or 2 kg tomatoes?"]
for (i, message) in (messages + Array(repeating: messages[7], count: 2)).enumerated() {
    let session = LanguageModelSession(instructions:"Extract only confirmed tomato or onion lines in whole grams. Apply explicit corrections. Return empty lines for a cancellation, an ambiguous quantity or an incomplete order.")
    let start = ContinuousClock.now
    do {
        let response = try await session.respond(to:message,generating:Basket.self,options:GenerationOptions(sampling:.greedy))
        let d = start.duration(to:.now).components
        print(i, Int(d.seconds)*1000 + Int(d.attoseconds/1_000_000_000_000_000), response.content.lines.map {"\($0.item)@\($0.grams)"}.joined(separator:","))
    } catch { print(i,"failed",error) }
}
```

</details>

## Decide what to build at the counter

For a field trial, record a consented, separately labeled set with different speakers, corrections, background chatter and local product aliases. Split by speaker before tuning. Score transcription against the spoken words, then feed the **same reference transcripts** to rules and a model to isolate extraction errors. Record exact baskets, wrong weights, omissions, unnecessary questions and appropriate refusals separately. A recognizer that turns “aadha” into “aath” can turn half into eight even if the extractor is flawless.

Give the model a bounded catalog, explicit units and permission to return an unresolved line. Reject unknown product IDs and impossible quantities in ordinary code. Compare manual entry, rules, model and rules with model fallback on the same cases. Start a timer when the merchant opens the note and stop it only after they confirm the correct basket. Include replaying the audio and correcting suggestions. The local trial measures neither speech errors nor seconds saved. I’d expand the feature when the merchant consistently gets a correct order with fewer corrections than the form requires.

## Related reading

- [React Native Mobile Permissions Troubleshooting](../react-native/mobile-permissions-troubleshooting.md)
- [Vibe Coding in Mobile Application Development](../ai-assisted-development/vibe-coding-react-native-mvp.md)
- [Does this order form need AI?](../ai-product-decisions/does-this-feature-need-ai.md) compares the value of a corrected basket with the cost of asking a merchant to review it.

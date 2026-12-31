# Route a mobile AI request when the local model might be unavailable

The voice-order demo works on the founder’s newest phone. The merchant’s model is still downloading, the shop Wi-Fi has dropped, and the order is due now. A spinner is a poor fallback. The useful piece of the product is the editable basket; give the merchant access to it before starting inference.

I’d give React Native a small platform adapter. Ask what it can do **now**, start a cancellable request and return a typed draft or a reason to fall back. On Android, ML Kit’s Prompt API documents availability checks and preparation/download states. On Apple platforms, Foundation Models exposes availability and unavailability reasons. OS version alone doesn’t tell the app the model is ready. Recheck when the app resumes and when a download completes. [ML Kit · Android model status](https://developers.google.com/ml-kit/genai/prompt/android/get-started) [Apple · Model availability](https://developer.apple.com/documentation/foundationmodels/detecting-available-apple-foundation-models)

```ts
// Contract excerpt for a React Native native-module wrapper.
type Availability = 'ready' | 'download' | 'unavailable'
type Draft = { itemId: string; grams: number }
interface LocalExtractor {
  availability(): Promise<Availability>
  draft(text: string, signal: AbortSignal): Promise<ReadonlyArray<Draft>>
}
```

Cancellation in this interface is a contract to implement across the native boundary. When native cancellation is unavailable, discard a late result using the current draft generation. Cancel or retire the old generation on account switch, new input or consent change. Ask permission for **this data and purpose** before dispatching a cloud request; a permission change after transmission cannot recall the bytes.

## Decide whether a device failure permits sending data

The fixture gives each route a deliberately narrow meaning. A ready device is preferred unless thermal or battery policy defers local work. With permission and connectivity the service can extract remotely. Otherwise manual entry remains available. A failing local call can trigger a cloud attempt only after rechecking consent and connectivity. An offline user who expressly approved cloud use yesterday still needs a usable form today.

<details>
<summary>Exercise eight capability, connectivity and consent combinations</summary>

Save the block as `check.mjs` in a scratch directory and run `node check.mjs`. This example uses the standard library.

```javascript
import assert from 'node:assert/strict'

async function route(state, local) {
  if (state.ready && !state.conserve) {
    try { await local(); return 'device' } catch { /* choose an allowed fallback */ }
  }
  return state.consent && state.online ? 'cloud' : 'manual'
}
const rows = [
  ['ready offline',true,false,false,false,'ok','device'],
  ['ready online',true,false,true,true,'ok','device'],
  ['downloading',false,false,true,true,'ok','cloud'],
  ['unsupported, private',false,false,true,false,'ok','manual'],
  ['offline',false,false,false,true,'ok','manual'],
  ['low battery',true,true,true,true,'ok','cloud'],
  ['revoked while running',true,false,true,true,'revoke','manual'],
  ['download failed offline',false,false,false,false,'ok','manual'],
]
for (const [name,ready,conserve,online,consent,event,expected] of rows) {
  const state = {ready,conserve,online,consent}
  const actual = await route(state, async () => {
    if (event === 'revoke') { state.consent = false; throw Error('cancelled') }
  })
  assert.equal(actual,expected)
  console.log(name,'=>',actual)
}
```

Local output (v24.10.0):

```text
ready offline => device
ready online => device
downloading => cloud
unsupported, private => manual
offline => manual
low battery => cloud
revoked while running => manual
download failed offline => manual
```

</details>

The rows are capability scenarios, not phone models measured in a lab. Every row reaches a usable route in this model; that does not mean eight merchants completed their orders. Two rows issue cloud requests. Count calls *avoided* only against a stated baseline: compare with an all-cloud design only for cases that are online and consented. Never credit an unauthorized upload as a cost saving.

## Decide which route earns a place in the release

Collect a device matrix by installed OS, model readiness, language and memory class. For each route measure cold and warm time to editable draft, confirmed baskets per attempt, corrections, peak memory and battery impact using the same workload on the same device. Track model downloads separately from inference traffic. For the cloud path add round-trip time, data residency, provider costs and what happens after a deadline.

If the local model repeatedly guesses the wrong unit, cheap inference can be expensive for the packer. Prefer a smaller deterministic rule or the manual form for those inputs. Roll out one language and device tier at a time and retain the manual route when remote configuration cannot be read. These are acceptance tests for real hardware; a JS routing test can only establish which path the wrapper chose.

One local check illustrates why both availability and error handling are necessary. On the test Mac, `SystemLanguageModel.default.availability` reported available. Inside a restricted process an actual request failed. With local runtime access the same machine produced schema-guided drafts; the eight request durations in D06 ranged from 289 to 865 ms. No cloud inference call was made. This is one desktop environment and one observed runtime boundary, not a claim about iPhone coverage or battery life. [Apple’s guided generation documentation](https://developer.apple.com/documentation/foundationmodels/generating-swift-data-structures-with-guided-generation)

## Related reading

- [How to stop a mobile AI retry loop before the next app release](mobile-ai-cost-outage-controls.md)
- [React Native Device and OS Fragmentation Testing](../react-native/device-and-os-fragmentation-testing.md)
- [Buy an AI API, run it on the phone, or host it yourself?](../ai-product-decisions/build-buy-host-mobile-ai.md) prices device coverage and the cost of keeping a cloud fallback.
- [Would this voice-order app pass an enterprise review and a store review?](../ai-product-decisions/mobile-ai-enterprise-and-store-readiness.md) traces permission and data handling across both routes.

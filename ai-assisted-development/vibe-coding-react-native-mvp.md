# Vibe Coding in Mobile Application Development

*Two kilos of tomatoes, a React Native checkout and a very convincing success screen.*

Imagine getting this call from a customer.

> “I ordered two kilos. Why did you send me four?”
>
> “Did you tap Place order twice?”
>
> “No. I tapped it once. Then I tapped Try again.”
>
> “Why?”
>
> “Because your app told me to.”

You can disable the button while the request is running, write a test for double taps, pass code review and still send this customer four kilos of tomatoes.

This is the bit of vibe coding I find most interesting. Getting from a prompt to a working checkout screen can be surprisingly quick. Somewhere along the way, the coding agent has to answer a question that probably never appeared in the prompt.

**What does “Try again” mean when the phone has no idea whether the first order went through?**

I built a small local experiment around that question. Both retry strategies got a successful response. One created twice as many orders as it should have.

## How far would I take the first prompt?

Here’s a prompt I’d happily use on a fresh React Native project.

> Build an order screen for a vegetable shop. Use local sample data. Show the price per kilo, let me change the quantity, and put the total next to the review button. Give me one version with a numeric input and another with 250 g, 500 g and 1 kg shortcuts. Keep everything local so I can try both versions without placing an order.

Hand the phone to someone who takes orders and ask them to enter 750 grams with one hand.

For the shortcut version, does tapping **500 g** and then **250 g** give you 750 grams or 250 grams? Both implementations are reasonable. Watch what the person expects. You’ve just learned something useful about the product while changing it is still cheap.

The entire disagreement can fit on one line of React code.

```tsx
// A preset replaces the current weight.
const preset = (
  <Pressable onPress={() => setGrams(250)}><Text>250 g</Text></Pressable>
)

// An increment adds to the current weight.
const increment = (
  <Pressable onPress={() => setGrams(g => g + 250)}><Text>+250 g</Text></Pressable>
)
```

These are alternatives inside a component with `const [grams, setGrams] = useState(0)` and React Native’s `Pressable` and `Text` imports. I’d take the second one back to the shopkeeper with that little plus sign. It’s easier to settle the question with a working screen than in a meeting about the word “shortcut.”

When Andrej Karpathy coined *vibe coding* in February 2025, he described a particular habit. He’d tell the tool what he wanted, run the result and ask for changes, sometimes losing track of how the code worked. By March, Simon Willison was already seeing the term applied to developers who read every diff. That distinction matters for this shop. The same assistant can sketch a picker from a sentence or help an engineer test a carefully specified checkout. [Karpathy’s original account](https://simonwillison.net/2025/Feb/6/andrej-karpathy/) · [Willison on reviewing generated code](https://simonwillison.net/2025/Mar/19/vibe-coding/)

For a disposable prototype, I’m comfortable skimming the layout code. I’d even ask for a third version and throw two away. By the time a button can send a packing slip to the shop, I want to know exactly what runs when somebody presses it.

## The first bug looks like a slow phone

Here’s a failure to look for on the version with the numeric input. Type `750`. Leave the keyboard open. Tap **Review order**.

The keyboard disappears. The screen stays put. Tap again and the review screen opens.

Send an agent a bug report saying *“the button sometimes freezes on Android”* and you might get a patch full of memoized callbacks. Before changing a single dependency, I’d put a breakpoint on the first line of the press handler.

If the first tap never gets there, the API hasn’t had a chance to be slow.

One possible cause is the surrounding [React Native ScrollView](https://reactnative.dev/docs/scrollview#keyboardshouldpersisttaps). With `keyboardShouldPersistTaps="never"`, tapping outside a focused input can dismiss the keyboard and consume the tap. For this form, I want the button to receive the tap and dismiss the keyboard itself.

```tsx
import { Keyboard, Pressable, ScrollView, Text, TextInput } from 'react-native'

type Props = {
  quantity: string
  onChange: (value: string) => void
  onReview: () => void
}

export function QuantityForm({ quantity, onChange, onReview }: Props) {
  return (
    <ScrollView keyboardShouldPersistTaps="handled">
      <TextInput
        accessibilityLabel="Tomatoes in grams"
        keyboardType="number-pad"
        value={quantity}
        onChangeText={onChange}
      />
      <Pressable
        accessibilityRole="button"
        onPress={() => {
          Keyboard.dismiss()
          onReview()
        }}>
        <Text>Review order</Text>
      </Pressable>
    </ScrollView>
  )
}
```

The parent still needs to validate the quantity before showing the review screen. A number pad is a convenience. Someone can paste text into that field. This is where I’d give an agent one example it might otherwise miss. If a customer pastes `750g?`, the shop wants them to correct it. Quietly accepting the first three characters makes the screen appear to work.

Here are two candidate parsers for the same form. Both return a weight in grams or `null` to keep the customer on the form.

```ts
function readWithParseInt(text: string): number | null {
  const grams = Number.parseInt(text, 10)
  return Number.isSafeInteger(grams) && grams > 0 ? grams : null
}

function readWholeGrams(text: string): number | null {
  const digits = text.trim()
  if (!/^\d+$/.test(digits)) return null
  const grams = Number(digits)
  return Number.isSafeInteger(grams) && grams > 0 ? grams : null
}
```

I tried five inputs. Both accepted `750` and rejected an empty field and `0`. They disagreed on the other two. The first parser accepted `750g?` as 750 grams and `12.5` as 12 grams. The second rejected both, as the shop’s whole-gram rule requires. Those two strings make a better unit-test prompt than “add validation.” The server needs its own check even when the form gets this right.

Here’s the useful follow-up prompt.

> The first tap fails only while the keyboard is open. The press handler doesn’t fire. Find the scroll containers between this button and the screen root. Explain which one could consume the tap. Keep the change local to this form and leave the shared button alone.

Now the agent has evidence. If the breakpoint fires immediately and the modal still takes two seconds to open, that’s a different investigation. Record the render and the request timing before deciding which part to optimize.

A [JavaScript component test](https://reactnative.dev/docs/testing-overview) can check that the handler calls `onReview`. It can’t tell you whether the native keyboard let the tap reach that handler. Try it on both platforms with the software keyboard visible.

## The second bug gets a 200 OK

Back to the extra tomatoes. Suppose the app sends the order, the shop’s server saves it, and the connection drops before the receipt reaches the phone.

The app catches a network error and displays **“Order failed. Try again.”** That copy contains a claim the client can’t support.

Now imagine the next prompt.

> We’re getting duplicate orders. Add an idempotency key to the request.

An idempotency key lets a server recognize repeated attempts at the same operation. Here’s a plausible patch that follows the prompt perfectly and still fails. In this snippet, `makeId` generates a fresh identifier and `api` is the app’s HTTP client.

```ts
// Buggy example. Every press, including a retry, gets a new identity.
function placeOrder(grams: number) {
  return api.post('/orders', { grams }, {
    headers: { 'Idempotency-Key': makeId() },
  })
}
```

The header is present. The identifier is unique. A review that only checks those two things will approve the bug.

**The key belongs to the customer’s decision to buy.** The app may need several network attempts to carry out that one decision. Each attempt needs the same key and the same order details.

To see the difference, I ran a local HTTP server backed by SQLite. It saved the first order, closed the connection before sending a response, then accepted a retry. Each trial started with the same 2,000-gram request.

| Client behavior | Retry response | Orders added | Quantity to pack |
|---|---|---:|---:|
| Send key A, then generate B | 200 OK | 2 | 4 kg |
| Send key C, then reuse C | 200 OK | 1 | 2 kg |

I also changed the quantity to 3,000 grams and reused C. The test server returned `409 Conflict` and kept the original 2,000-gram order intact. That status code is a choice in this example’s API contract.

[Run the experiment yourself](#run-the-lost-response-experiment) with Node.js. It uses a real loopback connection and deliberately drops the reply. There’s no mobile network simulator or payment gateway involved.

So I’d change the prompt.

> Reproduce a lost reply after the server saves an order. Retry from the client. Assert that the shop received one order and the customer got the original receipt. Also prove that an intentional repeat purchase creates a second order. Show me the failing test before changing the implementation.

I like giving an agent the two cases together. Otherwise, a fix that simply refuses every identical basket could pass the test. A green confirmation screen would have passed in both runs.

## Where the fix actually lives

Moving `makeId()` out of the button handler is a start. Putting it in a React ref still leaves a question. What happens if the customer switches to a messaging app, then comes back to a fresh copy of your checkout screen?

[Android can reclaim the app’s process](https://developer.android.com/topic/libraries/architecture/saving-states) while the customer is away. [iOS can suspend the app](https://developer.apple.com/documentation/uikit/about-the-background-execution-sequence) as it moves into the background. Waiting until the app closes to save the order is a gamble.

I’d assign a unique ID to the checkout once, then save the customer’s final selection as pending **before the first request leaves the phone**. Two rapid confirmations of the same checkout must find the same saved record. A local database can enforce that with a unique constraint on the signed-in account, shop and checkout ID. If saving fails, keep the draft on screen and stop there.

For our one-product shop, the saved record only needs the IDs and the weight. A real basket also needs the exact items, units and any quote reference the server expects. Freeze those values once submission starts. Rebuilding the request from the current cart can silently change an order while it’s in flight.

The network function has a much smaller job now. It sends a saved order under the matching account. It has no way to mint a new checkout ID.

<details>
<summary>See the TypeScript client and its response handling</summary>

```ts
type PendingOrder = Readonly<{
  accountId: string
  shopId: string
  checkoutId: string
  grams: number
}>

type Session = { accountId: string; shopId: string; token: string }

export async function sendOrder(
  url: string,
  order: PendingOrder,
  session: Session,
  signal: AbortSignal,
) {
  if (order.accountId !== session.accountId || order.shopId !== session.shopId) {
    return { state: 'wrong-account-or-shop' } as const
  }

  try {
    const response = await fetch(url, {
      method: 'POST',
      signal,
      headers: {
        Authorization: `Bearer ${session.token}`,
        'Content-Type': 'application/json',
        'Idempotency-Key': order.checkoutId,
      },
      body: JSON.stringify({ grams: order.grams }),
    })

    if (response.status === 409) return { state: 'conflict' } as const
    if (response.status === 401) return { state: 'sign-in' } as const
    if (response.status === 403) return { state: 'forbidden' } as const
    if (response.status === 400) return { state: 'invalid' } as const
    if (response.status !== 200) return { state: 'unknown' } as const

    const receipt = await response.json()
    if (!Number.isSafeInteger(receipt?.id) || receipt.id < 1 ||
        receipt.grams !== order.grams) {
      return { state: 'unknown' } as const
    }
    return { state: 'confirmed', orderId: receipt.id } as const
  } catch {
    // Even an aborted request may already have reached the server.
    return { state: 'unknown' } as const
  }
}
```

This is a transport function. The caller supplies a trusted HTTPS endpoint, the current session and a cancellation signal with a deadline. The example API returns `200` with an order ID and weight on success, `400` for rejected input, `401` when sign-in is required, `403` when access is denied and `409` for conflicting details. Stop on an account mismatch or access denial. Adapt those branches to the actual backend contract.

</details>

The most important change on the screen is a new state. If the connection drops, we show the customer what we actually know.

> **We couldn’t confirm your order.**  
> It may already be with the shop.  
> **Check order status**

That button should look up the original checkout ID through an authenticated endpoint. If the order exists, show its receipt. If it’s still processing, keep the pending record. If the outcome is unresolved and the backend supports safe replay, offer a retry with the original key and saved request within the agreed retry window. Where status lookup or safe replay is unavailable, give the customer a reference and a way to contact the shop.

On reopening the app, recover pending checkouts for the signed-in account. If someone switches accounts while a response is in flight, keep that receipt out of the new account’s screen. Save the receipt and mark its pending record complete in one local transaction.

### A detail to settle with the backend developer

An API can ignore an `Idempotency-Key` header. Before relying on one, ask what the server guarantees when two copies arrive together. [HTTP’s retry guidance](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) is worth reading here.

In the experiment, the order row itself carries the key. A database constraint on `(shop, op)` allows one insert. A repeated request reads the existing row, checks the quantity and returns the original receipt. The real service must derive the permitted shop from the authenticated session and verify access to the order.

Why go to all this trouble when you could compare the contents of two baskets? A restaurant orders two kilos at 9 am, sells out during lunch and buys another two kilos at 3 pm. Same customer, same product, same quantity. The afternoon purchase needs a fresh ID.

Also agree on how long the server remembers keys. [Stripe’s API v1 documentation](https://docs.stripe.com/api/idempotent_requests) describes how a previously used key can create a new request after the server removes the old record. Your API may have a different policy. An offline queue that wakes up days later needs a way to reconcile old work before replaying it.

The database test below protects a single order row. If another service charges a card or prints a packing slip, give that operation its own duplicate protection and test it separately.

## What two mobile teams learned about working with agents

My favorite detail in [OpenAI’s write-up about building Sora for Android](https://openai.com/index/shipping-sora-for-android-with-codex/) is buried underneath the 28-day headline. The team tried asking Codex to build the app from the iOS code in one go. They abandoned that approach. They got better results after engineers established patterns, pointed the agent at working examples and reviewed its understanding of the data flow.

[Meta’s Forum team](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) ran into a familiar problem. An agent asked to change a group’s home screen would sometimes edit the main feed instead. They gave it a way to inspect the simulator’s actual view hierarchy and identify the screen before making changes.

On a React Native project with half a dozen shared list components, I’d borrow a little from each team and start with a read-only request.

> Trace a tap from the order row to the details modal. Show me the route, the component that owns the selected order, each API call and every screen that shares the row. Find one existing flow that handles retries correctly. Don’t edit anything yet.

That’s a cheap place to catch a misunderstanding. If the answer names the wrong screen, I’ve got a few paragraphs to correct. If I asked for the whole implementation first, I might have six files to untangle.

Both accounts come from the teams that built the apps. OpenAI had a working iOS product to consult. Meta invested in simulator tooling. When estimating a similar change for a client, I’d first ask whether we have either advantage.

## Where vibe coding saves time and where it costs you

Suppose the quantity picker saves an afternoon of design meetings. Then you open the pull request and find a new state management package for a screen with one number.

I look at changes to the lockfile, Android manifest, iOS project and database first. They tell me how much of the app I’m taking responsibility for. If the team can build the picker with existing components, I’d ask the agent to remove the package and explain any remaining native changes. Then I’d trace a single press all the way to the database. The colors can wait.

The other cost is harder to spot. An agent can generate five alternative screens faster than I can decide which one to keep. Once I’ve learned what I needed from the prototype, I close the experiment. I carry the interaction I liked into the existing app in a small, reviewable change.

So how much time did we actually save?

In a February 2025 paper, Cui and colleagues pooled three randomized company rollouts covering 4,867 developers. They estimated that developers induced to use code completion by the rollout completed about 26% more tasks per week (standard error about 10 percentage points). The unit of output was a completed pull request. That count tells you little about whether a checkout survived a lost reply. [Cui et al., three workplace experiments](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf)

METR asked a different question in early 2025. Sixteen experienced contributors brought 246 issues from open-source repositories they already knew. On randomly assigned issues where AI was allowed, contributors took 19% longer on average. Here the outcome was time per issue, and the human already knew the codebase. In its February 2026 follow-up, METR reported that developers reluctant to work without AI increasingly opted out. That makes the follow-up a poor basis for estimating how much time a team saves today. [METR’s original experiment](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) · [METR’s follow-up](https://metr.org/blog/2026-02-24-uplift-update/)

A September 2026 working paper followed more than 500,000 GitHub developers. It found a much larger increase in commits than in releases across successive generations of AI tools. The authors matched developers around adoption, so differences between people who adopt at different times could still matter. For the checkout team, I’d track the first release a merchant can use alongside the first demo an engineer can show. [Demirer, Musolff and Yang, *Writing Code vs. Shipping Code*](https://ideas.repec.org/p/nbr/nberwo/35275.html)

For a small team trial, give two developers the same starter screen, model, time budget and synthetic catalog. One gets the original prompt. The other also gets the shop’s acceptance checks: reject a pasted `750g?`, recover a pending order after reopening offline, and submit it once after two confirmations. Have someone else evaluate both diffs against those same checks. Then tell both developers that coconuts are sold by the piece. Record minutes to the first usable screen, minutes to pass all checks, reviewer minutes and any defects left over. Distinguish a mislabeled shortcut from a duplicate order that could reach fulfillment.

That comparison tests what writing down the rules buys you while using AI. To measure the assistant’s contribution, repeat across comparable tickets with the same written rules and alternate which developer works without AI. Keep both diffs, count rework for a week and rotate the order to reduce the advantage of seeing the problem twice. The local retry experiment below measures order counts. A team would have to run the timed trial to put hours against either workflow.

## The handoff from prototype to production

The easiest way to test a prototype’s maintainability is to change the brief. Ask the agent to add coconuts sold by the piece alongside tomatoes sold by weight. A hardcoded `grams` field was fine for the experiment. How many screens, storage records and API calls have to change now? Can an older pending order still sync after the upgrade?

I’d review the proposed data model before asking for UI changes. Then I’d give the agent a small job.

> Add a regression test for an old pending tomato order after the units change. The server saved it but the reply was lost. Relaunch the app, recover the saved checkout and retry. Assert that the shop still has one order for 2,000 grams. Show the failure on the broken implementation first. Leave the expected result and unrelated code alone.

Keep a few checks of your own. If the same agent writes the feature and all the tests, one mistaken assumption can make its way into both.

| Before shipping, try this | What I’d want to see |
|---|---|
| Enter a quantity with the software keyboard open. Try TalkBack and VoiceOver. | One activation opens review. The item, unit and quantity are announced clearly. |
| Tap confirm twice on a slow phone. Drop the first reply on a test server. | One order and one packing slip. The pending screen gives an honest status. |
| Close the app after the server saves the order. Reopen it, then switch accounts. | The original account can recover the receipt. The other account sees none of its data. |
| Place the same order again on purpose. | A second order with a different checkout ID. |
| Install the release candidate over the previous version with a pending order. | The old order retains its original quantity, unit and key. |

Use synthetic orders and redacted traces when sharing context with a coding tool. Keep privileged credentials out of the [mobile bundle](https://reactnative.dev/docs/security). Run the final checks on a release build, including an older Android phone and an iPhone. For the first rollout, track unresolved checkouts and duplicate fulfillment reports by app version. Have a way to pause automated retries while keeping status lookup available.

I’d still use that first prompt tomorrow. I’d put both quantity pickers in front of the shopkeeper before lunch.

For the last demo, I’d ask them to watch the packing queue. I’d let the server save the order, drop the reply and retry from the phone.

“How many kilos are we sending?”

Two.

## Run the lost-response experiment

<details>
<summary>Open the standalone Node.js example and expected output</summary>

Save the JavaScript block as `order-retry.mjs` in a scratch directory. Run it with Node.js 24. It uses built-in modules, binds to an ephemeral port on your computer’s loopback interface and stores the test orders in an in-memory [SQLite database](https://nodejs.org/api/sqlite.html). No packages, credentials or real orders are involved.

This is a deliberate fault injection for a single test shop. It has no authentication or order-status endpoint. The insert relies on [SQLite’s conflict handling](https://www.sqlite.org/lang_upsert.html). The two trials use different keys so they can share a database.

```javascript
import assert from 'node:assert/strict'
import { once } from 'node:events'
import { createServer } from 'node:http'
import { DatabaseSync } from 'node:sqlite'

const db = new DatabaseSync(':memory:')
db.exec(`
  CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    shop TEXT NOT NULL,
    op TEXT NOT NULL,
    grams INTEGER NOT NULL,
    UNIQUE (shop, op)
  )
`)
const insert = db.prepare(`
  INSERT INTO orders (shop, op, grams) VALUES (?, ?, ?)
  ON CONFLICT (shop, op) DO NOTHING
`)
const find = db.prepare('SELECT id, grams FROM orders WHERE shop = ? AND op = ?')
const count = () => db.prepare('SELECT count(*) AS n FROM orders').get().n

// One test shop selling one product. The only variable is its weight.
let dropNextReply = false
const server = createServer(async (req, res) => {
  const key = req.headers['idempotency-key']
  let body = ''
  for await (const chunk of req) body += chunk
  let grams
  try { grams = JSON.parse(body)?.grams } catch { /* invalid JSON */ }
  if (req.method !== 'POST' || !key || !Number.isSafeInteger(grams) || grams <= 0) {
    return res.writeHead(400).end()
  }

  insert.run('demo', key, grams)
  const order = find.get('demo', key)
  if (order.grams !== grams) return res.writeHead(409).end()

  if (dropNextReply) {
    dropNextReply = false
    res.destroy() // The insert has committed. No reply reaches the client.
    return
  }
  res.writeHead(200, { 'Content-Type': 'application/json' })
  res.end(JSON.stringify(order))
})

server.listen(0, '127.0.0.1')
await once(server, 'listening')
const url = 'http://127.0.0.1:' + server.address().port
const post = (key, grams = 2000) => fetch(url, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json', 'Idempotency-Key': key },
  body: JSON.stringify({ grams }),
})

async function trial(firstKey, retryKey, expectedRows) {
  const before = count()
  dropNextReply = true
  await assert.rejects(post(firstKey), TypeError)
  assert.equal(count() - before, 1)
  const original = find.get('demo', firstKey)

  const reply = await post(retryKey)
  assert.equal(reply.status, 200)
  const receipt = await reply.json()
  const added = count() - before
  assert.equal(added, expectedRows)
  assert.equal(receipt.id === original.id, firstKey === retryKey)
  console.log(firstKey, 'then', retryKey, '=>', added, 'new order(s)')
}

try {
  await trial('A', 'B', 2)
  await trial('C', 'C', 1)
  const changed = await post('C', 3000)
  assert.equal(changed.status, 409)
  assert.equal(find.get('demo', 'C').grams, 2000)
  assert.equal(count(), 3)
  console.log('C with a different quantity =>', changed.status)

  // A deliberate second purchase gets a fresh key. Its retries share that key.
  const replies = await Promise.all(Array.from({ length: 12 }, () => post('D')))
  const receipts = await Promise.all(replies.map(async reply => {
    assert.equal(reply.status, 200)
    return reply.json()
  }))
  assert.equal(new Set(receipts.map(receipt => receipt.id)).size, 1)
  assert.equal(receipts[0].id, find.get('demo', 'D').id)
  assert.notEqual(receipts[0].id, find.get('demo', 'C').id)
  assert.equal(count(), 4)
  console.log('12 requests for a new purchase => 1 new order')
} finally {
  server.close()
  db.close()
}
```

```bash
# Start the temporary server, run the assertions and close it.
node order-retry.mjs
```

A successful run prints these four lines. Some Node.js versions also print a runtime warning.

```text
A then B => 2 new order(s)
C then C => 1 new order(s)
C with a different quantity => 409
12 requests for a new purchase => 1 new order
```

The row count immediately after the dropped connection matters. It proves the server saved the order before the retry. Without it, a broken server that never received the first request could make the safe-retry test look successful.

</details>

**Test notes.** The published HTTP example ran on Apple Silicon with Node.js 24.10.0 and SQLite 3.50.4. The TypeScript sender also passed a separate loopback check for a lost reply, replay, a changed quantity and 12 simultaneous client requests sharing one key. The server used one process and one in-memory database. Isolated checks covered account and shop mismatches, error responses and malformed receipts. Both quantity parsers ran against the five inputs above. The React Native snippets were syntax-checked and their callbacks exercised with stand-ins. Native keyboard delivery, process recovery and release-build performance still need device testing. The shop and customer conversation are illustrative.

## Related guides

- [Would You Launch or Fund a Vibe-Coded MVP?](../ai-product-decisions/vibe-coded-mvp-due-diligence.md) follows the order to the packing desk and evaluates what a founder needs before a live pilot.
- [Offline mode and network retries](../react-native/offline-mode-and-network-retry-strategies.md)
- [React Native performance and memory debugging](../react-native/app-performance-and-memory-debugging.md)
- [Mobile testing and CI strategy](../react-native/mobile-testing-and-ci-strategy.md)

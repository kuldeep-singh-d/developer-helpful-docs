# Give a coding agent enough context to change a live React Native screen

“Tap an order to open its details” sounds like a two-line ticket. In a shop app the same row appears in Orders and History. History already opens a receipt. A switch beside the title marks an order packed. The first question I’d ask the agent is which component owns navigation. If it names the shared row, we may be about to change three interactions to fix one.

Give the agent a map it can disprove. Orders owns the selected checkout and details sheet. History owns receipt navigation. Both supply a press callback to OrderRow. The packing switch calls a separate mutation. A late response from order A must never populate order B’s sheet. If the API also returns customer addresses, ask whether this screen needs that field at all. Inspect the typed response and permissions already used by this flow.

## Two candidate diffs for the same ticket

Here are two **illustrative partial diffs** from the same baseline, where Orders passes an empty callback and History already passes its receipt handler. The first plausible interpretation changes the reusable row.

```diff
- <Pressable onPress={onPress}>
+ <Pressable onPress={() => openDetails(order.id)}>
```

That would make Orders look fixed in a demo. It also discards History’s callback. If the engineer responds by wiring the switch into the parent press, a tap meant only to pack an order now navigates. The second change confines the new behavior to the Orders caller.

```diff
- <OrderRow order={order} onPress={() => {}} onPacked={setPacked} />
+ <OrderRow order={order} onPress={() => selectOrder(order.id)} onPacked={setPacked} />
```

The caller still needs a stale-response guard. Capture the selected ID or request generation when loading details; apply the result only if it still matches. A same-ID refresh can also race an earlier refresh, so prefer a generation counter if both requests can overlap.

> Before editing, find both callers and trace each callback to its owner. Show what History does and which server action the packing switch permits. Change only the Orders interaction. Keep receipt navigation and the switch independent. Simulate selecting B before A’s detail response returns. Explain any native permission or dependency change.

GitHub’s agent guidance emphasizes bounded tasks and clear acceptance criteria. Android Studio’s agent tools can inspect and interact with a running app. For a real ticket, a view hierarchy and a screenshot with synthetic orders are better inputs than a dump of customer logs. [GitHub · Scoping work for a coding agent](https://docs.github.com/en/copilot/tutorials/cloud-agent/get-the-best-results) [Android Studio · Agent Mode and device checks](https://developer.android.com/studio/gemini/agent-mode)

<details>
<summary>Exercise both candidate edits against the same five behavior checks</summary>

Save the block as `check.mjs` in a scratch directory and run `node check.mjs`. This example uses the standard library.

```javascript
import assert from 'node:assert/strict'

function simulate(scoped) {
  let selected, shown, packed = false
  const history = () => scoped ? 'receipt' : 'details'
  const open = id => { selected = id; return 'details' }
  const receive = id => { if (!scoped || selected === id) shown = id }
  const ordersOpens = open('A') === 'details'
  open('B')
  receive('B')
  receive('A')
  const before = selected
  packed = !packed // Independent switch callback.
  return { ordersOpens, historyPreserved: history() === 'receipt',
    switchOnly: packed && selected === before, currentSelected: selected === 'B',
    latestVisible: shown === 'B' }
}
for (const scoped of [false, true]) {
  const missed = Object.entries(simulate(scoped)).filter(([,pass]) => !pass).map(([k])=>k)
  assert.deepEqual(missed, scoped ? [] : ['historyPreserved','latestVisible'])
  console.log(scoped ? 'caller edit' : 'shared edit', '| failed:', missed.join(', ') || 'none')
}
```

Local output (v24.10.0):

```text
shared edit | failed: historyPreserved, latestVisible
caller edit | failed: none
```

</details>

These are two deliberately constructed proposals, not a randomized trial of prompting strategies. The fixture identifies one unrelated behavior change in the shared edit (History) and one missed async state. Neither candidate changes the switch. No human review rounds were measured. In a repository review I’d count files and callers changed outside the scope, failed acceptance cases, and actual review cycles including the reviewer’s minutes. Five passing logic checks still leave one device question: does touching the switch dispatch only the child action on the supported Android and iOS layouts?

## What a local assistant proposed to the same two callers

I ran a separate one-turn comparison with three tiny presentational components: `Orders` supplied an empty `open` callback to `OrderRow`, `History` supplied `() => receipt(id)`, and both passed the same packing callback. Each trial started a fresh default Apple Foundation Models session on macOS 27.2.1 with greedy sampling. Both requested a unified diff. The short prompt asked only to open the order details. The scoped prompt also named the allowed file, the existing `show(id)` API and the two behaviors to preserve.

| One reply per brief | What the reply changed | Reviewer’s verdict |
|---|---|---|
| Short ticket | Proposed adding `order={id}` to the row while retaining the empty callback | Reject. The row ignores that prop and the requested tap still does nothing. |
| Scoped ticket | Replaced the empty callback with `open={() => show(id)}` and retained `mark={mark}` | The one-line edit fits the contract. Keep the History and switch checks. |

Neither response supplied complete unified-diff headers. Both would need human application or a proper editing tool. There were zero proposed edits to other files in either run; the short proposal still missed the central behavior. This was a text model given source in its prompt, not a repository agent with tools. There was one evaluation pass per reply, no measured review time and no independent human trial.

## Related reading

- [React Native Debugging Guide](../react-native/react-native-debugging-guide.md)
- [Vibe Coding in Mobile Application Development](vibe-coding-react-native-mvp.md)
- [Is AI helping your engineering team ship faster?](../ai-product-decisions/measure-ai-engineering-productivity.md) counts the reviewer’s effort when evaluating assistant productivity.

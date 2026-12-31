# Why does a tap take two seconds? Debug the gap before changing the button

“The order row freezes” could describe three entirely different afternoons of work. A keyboard might consume the tap. JavaScript might be occupied when the handler is ready. Or a handler might run immediately and wait for the server before showing anything. An assistant given only the adjective *slow* can generate plausible patches for all three.

Start with four timestamps on the same monotonic clock: input observed, handler entered, first useful local feedback and result available. Use one random interaction identifier to join events. A JavaScript log at the top of a handler cannot timestamp a native touch that never reached it. On Android use a native input or system trace, or a frame-by-frame recording, to establish that boundary. Strip customer and device identifiers before sharing.

React Native distinguishes the JS thread’s frame rate from the UI thread’s. Its performance guide also warns that development mode adds overhead. DevTools can help inspect React activity, but a JS profile alone cannot establish that a native gesture arrived or that a frame appeared on a physical screen. Use a release-like binary for the final comparison. [React Native · Performance overview](https://reactnative.dev/docs/performance) [React Native · DevTools](https://reactnative.dev/docs/react-native-devtools)

## Give the assistant competing explanations

> Here is the sanitized timeline from one press. Identify the longest observed interval, the intervals we cannot see and one measurement that would rule out each explanation. Keep the screen and network API unchanged until we can identify the first late event.

For a trace like `input 0 ms → handler 3 ms → reply 1,980 ms → modal 1,994 ms`, I’d open the sheet with cached item identity and show a loading state for the remote fields. For `input → no handler`, I’d inspect keyboard and responder ownership first. For a long gap before the handler, capture the JS sampling profile and the native main thread trace over that same interval. Moving network I/O will do little for synchronous parsing on the JS thread.

The script times real scheduled work on a **desktop Node process**. It deliberately delays input delivery with synchronous work, withholds delivery altogether, or delays a simulated response. The final case gives local feedback while that same response is pending. It uses 20 opens per case, nearest-rank percentiles, and reports missed handlers separately. Values vary with scheduling.

<details>
<summary>Collect a short trace for three intentionally different failures</summary>

Save the block as `check.mjs` in a scratch directory and run `node check.mjs` with Node.js 20 or newer. This example uses the standard library.

```javascript
import assert from 'node:assert/strict'
import {performance} from 'node:perf_hooks'
import {setTimeout as wait} from 'node:timers/promises'

async function trace(mode) {
  const input = performance.now()
  if (mode === 'missed') return null
  if (mode === 'js busy') {
    while (performance.now() - input < 8) { /* inject synchronous work */ }
  }
  await wait(0)
  const handler = performance.now() - input
  let feedback = handler
  await wait(mode === 'network' || mode === 'open early' ? 18 : 0)
  const result = performance.now() - input
  if (mode !== 'open early') feedback = result
  return [handler, feedback, result]
}
function percentile(values, p) {
  return values.toSorted((a,b)=>a-b)[Math.ceil(values.length*p)-1].toFixed(1)
}
for (const mode of ['js busy','network','missed','open early']) {
  const rows = []
  for (let i=0; i<20; i++) {
    const row = await trace(mode)
    if (row) rows.push(row)
  }
  assert.equal(rows.length, mode === 'missed' ? 0 : 20)
  const summary = [0,1,2].map(index => rows.length
    ? [0.5,0.95].map(p=>percentile(rows.map(r=>r[index]),p)).join('/')
    : 'n/a')
  console.log(mode, 'missed', 20-rows.length, 'handler, feedback, result p50/p95 ms:', ...summary)
}
```

Local output (v24.10.0):

```text
js busy missed 0 handler, feedback, result p50/p95 ms: 9.2/9.3 10.4/10.5 10.4/10.5
network missed 0 handler, feedback, result p50/p95 ms: 1.2/1.2 20.2/20.4 20.2/20.4
missed missed 20 handler, feedback, result p50/p95 ms: n/a n/a n/a
open early missed 0 handler, feedback, result p50/p95 ms: 1.2/1.3 1.2/1.3 20.4/20.7
```

</details>

Read the first feedback and the result columns together. In the early-feedback case, the user can see what they tapped sooner even though the result takes roughly as long. Avoid telling the user the order is confirmed while it is still pending. In the missed case there is no latency percentile: a chart that silently drops those taps would make the broken button look fast.

For the Android acceptance run, choose one affected phone and a comparison device, record model, OS, binary revision, thermal state and catalog size, then repeat the same opens before and after one change. Capture median and p95 input-to-visible times, dropped taps and process memory after the same number of open/close cycles and the same idle interval. Keep the raw trace for slow outliers. The desktop fixture isolates the intervals. The following emulator run checks which of those boundaries can be observed in a release binary.

## What actually arrived on Android

I ran a separate release-mode React Native 0.77.0 probe (template test signing) on an isolated Android 16/API 36 arm64 emulator, 720 × 1280, 2 virtual cores and 2 GB RAM. I tapped the same target 20 times per mode, about half a second apart. Each accepted press mounted a new panel. The app timed handler entry to the panel’s React Native `onLayout` callback. That callback is a measurable layout boundary, not the instant a pixel reached a physical display.

| Mode | Handlers / attempts | Layout p50 / p95 | Process PSS before / after, KiB |
|---|---:|---:|---:|
| Wait for the simulated reply before mounting | 20 / 20 | 134.9 / 143.3 ms | 49,933 / 37,419 |
| Mount immediately, receive the same simulated reply later | 20 / 20 | 17.2 / 20.0 ms | 40,410 / 41,083 |
| Inject 80 ms of synchronous JavaScript before mounting | 20 / 20 | 83.7 / 99.4 ms | 40,644 / 42,312 |
| Reopen numeric keyboard before each tap, scroll view set to consume the first tap | 0 / 20 | No panel mounted | 41,909 / 40,746 |

One redacted baseline trace read **handler → result at 112.6 ms → layout at 138.5 ms**. The median result callback arrived after 116.5 ms in both network modes. Opening the panel earlier moved visible work off the reply path. The 100 ms timer represented a network delay; no server was contacted. Read PSS (proportional set size) from `dumpsys meminfo` before each batch and two seconds after. Single snapshots and fixed run order cannot establish a leak or a memory saving.

<details>
<summary>Repeat the Android layout probe on a disposable React Native app</summary>

Use this as `App.tsx` in a scratch React Native 0.77.0 app, build it in release mode and install it on a test device. Select each mode and tap **Open panel** 20 times. In keyboard mode focus the input and wait for the keyboard before each attempt. Use separate attempts, allowing the timer and layout callback to finish first. Save `ReactNativeJS` log output and group the layout and result values by mode; the handler value is an attempt counter.

```tsx
import React, {useRef, useState} from 'react';
import {Pressable, ScrollView, Text, TextInput, View} from 'react-native';

export default function App() {
  const [mode, setMode] = useState('network');
  const [panel, setPanel] = useState(0);
  const next = useRef(0);
  const start = useRef(0);
  const report = (label: string, value: number) =>
    console.log('ROADMAP_PROBE', mode, label, value.toFixed(1));
  function tap() {
    const id = ++next.current;
    start.current = performance.now();
    report('handler', id);
    if (mode === 'busy') {
      while (performance.now() - start.current < 80) { /* injected work */ }
    }
    if (mode === 'early' || mode === 'busy' || mode === 'keyboard') setPanel(id);
    if (mode === 'early' || mode === 'network') {
      setTimeout(() => {
        report('result', performance.now() - start.current);
        if (mode === 'network') setPanel(id);
      }, 100);
    }
  }
  return <ScrollView keyboardShouldPersistTaps={mode === 'keyboard' ? 'never' : 'handled'}>
    {['network','early','busy','keyboard'].map(name =>
      <Pressable key={name} onPress={() => { setPanel(0); setMode(name); }}>
        <Text style={{height:52}}>{name}</Text>
      </Pressable>)}
    <TextInput accessibilityLabel="quantity" placeholder="quantity" keyboardType="number-pad"/>
    <Pressable onPress={tap}><Text style={{height:60}}>Open panel</Text></Pressable>
    {panel > 0 && <View key={panel} onLayout={() => report('layout',performance.now()-start.current)}>
      <Text>{mode} panel {panel}</Text>
    </View>}
  </ScrollView>;
}
```

</details>

## Related reading

- [React Native App Performance and Memory Debugging](../react-native/app-performance-and-memory-debugging.md)
- [Give a coding agent enough context to change a live React Native screen](coding-agent-existing-react-native-app.md)

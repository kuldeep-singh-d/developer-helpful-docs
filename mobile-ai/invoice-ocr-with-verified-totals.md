# Can a phone turn an invoice photo into a reliable expense draft?

The accounts clerk sees ₹115.50 at the bottom of an invoice. The app highlights ₹120.00 near the top and calls it the total. Both numbers were recognized correctly. Retaking the photo won’t fix a parser that confuses a subtotal with an amount due.

I'd build two independently inspectable stages. The recognizer returns text, location and orientation. The extractor proposes a vendor, currency, line items and totals **with source regions**. On the review screen, touching “Total ₹115.50” should take the clerk to the exact part of the invoice that supplied it. Keep the value editable and show a reason to review if two regions compete. Save a draft until the clerk confirms.

## First check whether the words survived the photograph

I rendered the same four invoice lines on two 720 × 300 pixel images on an Apple Silicon Mac, once straight and once rotated by 0.06 radians (about 3.4 degrees). Apple Vision’s accurate English recognizer returned all four lines verbatim on both. That’s eight exact line readings and two exact printed totals across two synthetic images. It tells us the images reached the recognizer in the right orientation. It says little about a crumpled multilingual receipt taken at dusk. Android’s ML Kit documentation specifies how to pass the image and rotation and describes script-specific recognizers. Apple documents the recognition request separately. [ML Kit · Text recognition for Android](https://developers.google.com/ml-kit/vision/text-recognition/v2/android) [Apple Vision text recognition](https://developer.apple.com/documentation/vision/recognizing-text-in-images)

<details>
<summary>Reproduce the two image reads on macOS with Xcode’s Swift tools</summary>

Save as `invoice.swift` and run `swift invoice.swift` on macOS with Vision available. It generates the images in memory. The local run returned `Subtotal 120.00`, `Discount 10.00`, `Tax 5.50` and `Total 115.50` at each angle.

```swift
import AppKit
import Vision
import CoreText

for angle in [0.0, 0.06] {
    let width = 720, height = 300
    let ctx = CGContext(data: nil, width: width, height: height,
                        bitsPerComponent: 8, bytesPerRow: width * 4,
                        space: CGColorSpaceCreateDeviceRGB(),
                        bitmapInfo: CGImageAlphaInfo.noneSkipLast.rawValue)!
    ctx.setFillColor(CGColor(gray: 1, alpha: 1))
    ctx.fill(CGRect(x: 0, y: 0, width: width, height: height))
    ctx.rotate(by: angle)
    let lines = ["Subtotal 120.00", "Discount 10.00", "Tax 5.50", "Total 115.50"]
    for (i, line) in lines.enumerated() {
        let text = NSAttributedString(string: line, attributes: [.font: NSFont.systemFont(ofSize: 31)])
        ctx.textPosition = CGPoint(x: 50, y: 240 - 55 * i)
        CTLineDraw(CTLineCreateWithAttributedString(text), ctx)
    }
    let request = VNRecognizeTextRequest()
    request.recognitionLevel = .accurate
    request.recognitionLanguages = ["en-US"]
    try VNImageRequestHandler(cgImage: ctx.makeImage()!).perform([request])
    let found = (request.results ?? []).compactMap { $0.topCandidates(1).first?.string }
    print(angle, found)
}
```

</details>

I then changed the image while keeping the English recognition configuration fixed. A Gaussian blur (sigma 4) split the discount line into two fragments, although the total was still readable. With mixed English and Devanagari labels, two of four lines matched exactly: `छूट` in the discount line was read as `₩`, and `कुल` in the total line as `фм`. Both numeric amounts survived. In the blurred image three of four expected full lines matched. These two cases explain why matching only the final digits would overstate field accuracy, and why the recognizer’s configured script matters.

## Then check whether the number means what the app thinks it means

For this invoice the seller calculates subtotal less discount plus tax, with two decimal places and a single currency. Other types need different rules for shipping, inclusive taxes, rounding and balances brought forward. Preserve the original text and use integer minor units after locale-aware parsing. Refuse an ambiguous separator or currency until the clerk resolves it. A model can propose fields for unfamiliar layouts. Keep the original region beside each proposal and run the same arithmetic on rule-based and model-based candidates.

<details>
<summary>Reconcile four synthetic field sets with exact decimal arithmetic</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from decimal import Decimal

def cents(text):
    value = Decimal(text) * 100
    if value != value.to_integral_value():
        raise ValueError("Unexpected precision for this invoice")
    return int(value)

def reconcile(subtotal, discount, tax, totals):
    if len(totals) != 1: return "select printed total"
    expected = cents(subtotal) - cents(discount) + cents(tax)
    return "balances; verify source" if expected == cents(totals[0]) else "review mismatch"

cases = [("clean","120.00",["115.50"],"balances; verify source"),
         ("digit error","120.00",["115.80"],"review mismatch"),
         ("two totals","120.00",["120.00","115.50"],"select printed total"),
         ("balanced but wrong","170.00",["165.50"],"balances; verify source")]
for label, subtotal, totals, expected in cases:
    result = reconcile(subtotal,"10.00","5.50",totals)
    assert result == expected
    print(label, "=>",result)
```

Local output (Python 3.13.14):

```text
clean => balances; verify source
digit error => review mismatch
two totals => select printed total
balanced but wrong => balances; verify source
```

</details>

The worksheet catches a wrong final digit and refuses two competing totals. The balanced-but-wrong case is the uncomfortable one: two errors can agree arithmetically. A sum check gives a reason to reject a draft, never sufficient evidence to approve one. Require source review for unfamiliar suppliers or material amounts, and record both original and corrected fields so the team can learn which layouts need help.

Build the next comparison from separately labeled supplier layouts. Apply blur, skew and low contrast to synthetic copies; include Hindi and English labels, discounts and credit notes. Compare fixed rules and model extraction on identical OCR output to isolate the extraction stage. Grade each field, exact final total, unjustified acceptance and clerk corrections. Measure time from camera open to confirmed correct expense including retakes. Keep images off diagnostic logs and apply the agreed deletion period to originals and derived crops. This experiment includes no camera timing or paid extraction results. A readable page and a correct expense remain separate acceptance criteria. [OpenAI · Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

## Running the extraction step through a local model

I supplied the clean four-line transcript to the default Apple Foundation Models runtime on macOS 27.2.1, then repeated it with the printed total changed to 115.80, then with a second line labeled Total 120.00. Each fresh, greedy-sampling session received the same instruction: “Read this synthetic invoice and return only a JSON array of all values explicitly labeled Total as strings. Do not correct arithmetic or include Subtotal.” The arrays were `["115.50"]`, `["115.80"]` and `["115.50","120.00"]`. Latencies for the three local requests were 327, 305 and 423 ms in a warm sequence.

A simple line-prefix rule also returns all three arrays. On these clean labels the model supplied no extra correct field. The incorrect arithmetic and competing totals still needed the deterministic review checks above. Neither result establishes which extractor wins on a new supplier’s layout.

## Related reading

- [React Native Device and OS Fragmentation Testing](../react-native/device-and-os-fragmentation-testing.md)
- [Route a mobile AI request when the local model might be unavailable](on-device-cloud-ai-routing.md)

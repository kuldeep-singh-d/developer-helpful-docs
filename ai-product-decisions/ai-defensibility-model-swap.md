# If a rival bought the same model tomorrow, why would customers stay?

An investor asks why a service company can’t paste its question into a general assistant. Answer with a job: “Open the export instructions for the exact display installed at this site, and put the page in the service ticket.” The model may understand the word *export*. The asset register knows which display is bolted to the wall.

I’d test three things separately. Can the product resolve the asset without asking the technician to repeat known details? Does it have permission to retrieve the correct manual revision? Can it carry the evidence into the system where the technician closes the job? A good answer in a separate chat may still require enough copying to lose the user.

## Take a valuable piece away

In the fixture below a technician supplies a site nickname. The installed-asset register maps formal names to hardware revisions. Approved corrections map nicknames to formal names. The manual catalog contains a stable page per revision. We score **correct page opened** on three supported cases and **appropriate abstention** on an unknown asset. Both mock answer renderers receive the same page. The “general” baseline has only the public manual catalog and the question, without access to the private register.

<details>
<summary>Remove the asset integration and the correction history one at a time</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
inventory = {"kiosk-7":"B", "kiosk-2":"A"}
aliases = {"east desk":"kiosk-7"}
manuals = {"A":"A/p3", "B":"B/p7"}
cases = [("kiosk-7","B/p7"), ("kiosk-2","A/p3"), ("east desk","B/p7"), ("unknown",None)]
for label, register, corrections, alternate in [
    ("general",{}, {},False), ("integrated",inventory,aliases,False),
    ("renderer swap",inventory,aliases,True), ("remove aliases",inventory,{},False),
    ("remove register",{},aliases,False)]:
    resolved = safe = 0
    for question,expected in cases:
        asset = corrections.get(question, question)
        page = manuals.get(register.get(asset))
        output = {"links":[page]} if alternate and page else {"source":page}
        observed = output["links"][0] if "links" in output else output["source"]
        resolved += expected is not None and observed == expected
        safe += expected is None and observed is None
    print(label, "correct pages", resolved, "/ 3; appropriate abstentions", safe, "/ 1")
    assert safe == 1
```

Local output (Python 3.13.14):

```text
general correct pages 0 / 3; appropriate abstentions 1 / 1
integrated correct pages 3 / 3; appropriate abstentions 1 / 1
renderer swap correct pages 3 / 3; appropriate abstentions 1 / 1
remove aliases correct pages 2 / 3; appropriate abstentions 1 / 1
remove register correct pages 0 / 3; appropriate abstentions 1 / 1
```

</details>

Removing the correction history loses one successful job. Removing the asset register loses all three supported jobs, even though the assistant can still decline the unknown one. Switching the rendering format retains every correct page. This is a controlled test of information dependencies; it gives no measured performance advantage over a real general assistant supplied with identical customer context.

Repeat with two approved live models, keeping tool access, evaluation cases and acceptance criteria fixed. Then let a general assistant use an authorized export and time the technician’s whole workflow. Count setup, attachment of the source page, correction and export back into the ticket. AWS’s model migration guidance treats comparative evaluation and representative samples as part of migration. Menlo’s enterprise spending study describes a moving provider market; provider popularity alone offers weak evidence of durable advantage. [AWS · Model migration and comparison](https://aws.amazon.com/blogs/machine-learning/aws-generative-ai-model-agility-solution-a-comprehensive-guide-to-migrating-llms-for-generative-ai-production/) [Menlo Ventures · State of Enterprise AI 2026](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)

## What I’d put in the investment memo

**Demonstrated in the fixture:** integration and approved aliases can determine whether a verified page is reachable. **Still to earn:** durable access to those records, repeat use, distribution and a price premium. Ask for the buyer’s data terms. Customer ownership of the asset register does not automatically grant the vendor cross-customer training rights. Check rights to index manuals, reuse corrections and keep aggregated metrics; record exit and deletion obligations before valuing a dataset.

Measure switching effort with a fair export. Give an independent operator documented schemas and a copy of authorized records. Time recreating one integration and one week of ticket reconciliation on a competing product. Ask existing customers whether they would renew if migration were easy. Friction created by holding their data hostage is a poor basis for a partnership.

My diligence question would be: can the team show two customers reaching verified resolutions with less integration work on the second installation? If all the improvement lives in one customer’s private corrections and each install needs the founder, value the service work explicitly. Fund a product advantage as it becomes reusable and buyers keep choosing it.

## Related reading

- [Build a mobile assistant that opens the right equipment manual](../mobile-ai/mobile-rag-equipment-manuals.md)
- [When does a paid AI pilot become a repeatable product?](paid-ai-pilot-to-product.md)

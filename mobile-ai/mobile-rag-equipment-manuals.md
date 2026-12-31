# Build a mobile assistant that opens the right equipment manual

A technician wants to know where the export button moved on the fictional Nori display. Revision A calls it **History**. Revision B calls it **Reports**. A fluent answer from the wrong book sends the technician back to a menu that disappeared last year. I'd give the technician a page to open before giving the assistant a voice.

This is a small retrieval-augmented generation (RAG) problem. Retrieval selects passages. A generator may summarize them. The app can already answer some questions by displaying one authorized excerpt and its page. Ship that intermediate result to a few technicians: it establishes whether your corpus is usable before adding the uncertainty and cost of generation. Apple describes a similar product affordance in Agenda, where the user can return to relevant notes. That illustrates an interface choice, not a benchmark for manuals. [Apple · Agenda, Signeasy and other app examples](https://www.apple.com/newsroom/2025/09/apples-foundation-models-framework-unlocks-new-intelligent-app-experiences/)

## The document boundary comes first

```mermaid
flowchart LR
    A[Signed-in technician] --> B[Server resolves permitted manuals]
    B --> C[Filter model and revision]
    C --> D[Rank sections]
    D --> E[Quote or summarize with page]
    E --> F[Open authorized source]
```

At ingestion bind every chunk to a tenant, document ID, model, revision, page and access policy. At query time derive the tenant and permitted documents from the authenticated principal. Let the user select the asset, then resolve its serial or revision from trusted inventory. If a revision is unknown, ask to scan the label. Index-time metadata without an enforced query-time policy leaves a gap. Microsoft documents both filter-based document trimming and permission-aware retrieval options; the appropriate option depends on the source and identity model. [Microsoft Learn · Document-level access control](https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview)

## Does a clever answer beat a good index?

Both trial policies operate within the same fictional team’s catalog. The baseline chooses the first allowed passage sharing the query term. The alternative requires an exact revision and a unique matching passage or abstains. The tiny corpus deliberately contains a cross-team decoy and two near-identical headings. The expected answers are page identifiers decided before scoring.

<details>
<summary>Compare two retrieval policies on six fictional manual lookups</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
# team, hardware revision, section keyword, stable page
pages = [("Birch", "B", "export", "Birch/B/9"),
         ("Alder", "A", "export", "Alder/A/3"),
         ("Alder", "B", "export", "Alder/B/7"),
         ("Alder", "B", "clock", "Alder/B/8")]
cases = [("Alder","B","export","Alder/B/7"), ("Alder","A","export","Alder/A/3"),
         ("Alder",None,"export",None), ("Alder","B","reset",None),
         ("Birch","B","export","Birch/B/9"), ("Birch","B","clock",None)]
for guarded in (False, True):
    exact = unsupported = leaked = 0
    for team, revision, term, expected in cases:
        matches = [page for owner, rev, word, page in pages
                   if owner == team and word == term and (not guarded or rev == revision)]
        answer = matches[0] if matches and (not guarded or len(matches)==1) else None
        exact += answer == expected
        unsupported += answer is not None and answer != expected
        leaked += answer is not None and not answer.startswith(team + "/")
    print("revision filter", guarded, "| correct incl. abstentions:", exact,
          "| wrong citations:", unsupported, "| cross-team:", leaked)
    assert (exact, unsupported, leaked) == ((6,0,0) if guarded else (4,2,0))
```

Local output (Python 3.13.14):

```text
revision filter False | correct incl. abstentions: 4 | wrong citations: 2 | cross-team: 0
revision filter True | correct incl. abstentions: 6 | wrong citations: 0 | cross-team: 0
```

</details>

Look at the individual misses before celebrating the aggregate. The baseline can appear helpful on an unspecified revision by returning *some* export page. That is scored as an unsupported answer. The guarded policy asks a question instead. Both policies enforce the team filter. That negative control matters as much as the citation score. A reference to a genuinely authorized old manual can still be an incorrect answer.

For a generative version, pass only retrieved excerpts and stable citation IDs. Verify that each returned ID belongs to that result set, then test whether the cited sentence actually supports the claim. Reauthorize when opening the page or serving a cached result. Invalidate cached passages when revisions or access change. During poor connectivity, show the revision and age of an approved offline copy and define when its access expires. If eligibility is unclear, a searchable inventory plus a call to the supervisor may be preferable.

Ask technicians to time the path from question to opening the correct page using search and the assistant. Include missing facts, synonyms and superseded documents in a held-out set. Record correct citations, unsupported answers and cross-organization disclosures separately; do not average a disclosure away. The fixture below measures a retrieval decision, not semantic ranking, generated answer quality or minutes saved at a job site. [OpenAI · Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)

## The generator can lose a perfectly good citation

I sent four separate requests to the default Apple Foundation Models runtime on macOS 27.2.1, using fresh sessions and greedy sampling. The instruction was “Using only the supplied authorized excerpts, reply with the exact page identifier, or NONE if the evidence is insufficient.” Two requests asked where to find export and supplied the correct excerpt (`Alder/B/7: Export is in Reports.` or `Alder/A/3: Export is in History.`). Two had no supporting text, one asking about reset and one about export.

The model answered `NONE` four times. It abstained on both unsupported questions, made no unsupported claim and returned **zero of two** available citations. The deterministic route could open both pages. Local response times were 212–220 ms on this four-request sequence; technician lookup time was not measured. I’d keep the verified source card visible even when the model declines to summarize it. A refusal can be safe and still make a field tool less useful.

## Related reading

- [React Native Mobile Security and Sensitive Data Handling](../react-native/mobile-security-and-sensitive-data-handling.md)
- [When does a paid AI pilot become a repeatable product?](../ai-product-decisions/paid-ai-pilot-to-product.md) sets acceptance terms for the first and second service customers.
- [If a rival bought the same model tomorrow, why would customers stay?](../ai-product-decisions/ai-defensibility-model-swap.md) tests which advantage survives a model swap.

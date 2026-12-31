# Is AI helping your engineering team ship faster?

Your mobile lead finishes a screen before lunch. A reviewer spends the afternoon removing an unnecessary dependency. The board slide calls it “twice as fast.” Whose clock did it measure?

Write down the decision first. If you are deciding whether to renew an assistant for layout work, measure releasable layout changes. If you are committing to a launch date, measure elapsed time to acceptance, including queues. Engineer-hours and calendar time can move in opposite directions. A shorter coding session can coexist with a longer review queue.

## What the published measurements bought

Cui and colleagues’ February 2025 paper pooled three randomized workplace rollouts with 4,867 developers. Their adoption-adjusted estimate was roughly 26% more completed tasks, measured with weekly pull requests; standard error was about ten percentage points. METR’s early-2025 experiment instead randomized access across issues brought by experienced contributors on familiar projects. Its later update explains how people unwilling to work without AI selected out of follow-up participation. Tool generation, self-selection and the unit of measurement change the interpretation. [MIT · Three randomized field experiments](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf) [METR · Why the 2026 productivity study changed](https://metr.org/blog/2026-02-24-uplift-update/)

A 2026 working paper matched adoption and activity for over 500,000 GitHub developers. It reported much larger changes in commits than in releases. This is observational evidence with residual selection risk. An executive who pays for shipped features should ask for both metrics and the work between them. [Demirer, Musolff and Yang, Writing Code vs. Shipping Code](https://ideas.repec.org/p/nbr/nberwo/35275.html)

## A trial the reviewer can live with

Before implementation, group tickets by category, size, owner familiarity and acceptance criteria. Randomize assistant access within matched pairs where feasible, rotate order, and keep deadlines and quality requirements identical. Record the actual model and tool versions, time in setup, corrections, review and waiting. Follow accepted changes through a fixed regression window. Include abandoned attempts and time to repair a regression against the arm that introduced it. A reviewer can judge outputs blind to tooling where the diff permits.

The worksheet has two tickets per category and condition. Every ticket was eventually accepted. Each tuple contains author minutes including rework, reviewer minutes, elapsed hours to acceptance and regressions found within seven days. The numbers are invented for a planning exercise. An all-in labor rate of ₹1,200 per hour and an allocated ₹50 per assisted ticket make costs explicit.

<details>
<summary>Compare ticket-level lead time with combined author and reviewer effort</summary>

Save the block as `check.py` in a scratch directory and run `python3 check.py`. This example uses the standard library.

```python
from statistics import median
tickets = {
 ("layout","manual"):[(80,15,5,0),(100,15,7,0)],
 ("layout","assisted"):[(45,20,4,0),(55,20,5,0)],
 ("native","manual"):[(180,30,12,0),(200,40,14,0)],
 ("native","assisted"):[(145,80,15,1),(150,85,17,0)],
}
for (kind,mode), rows in tickets.items():
    hours = sum(author+review for author,review,_,_ in rows)/60
    cost = hours*1200 + (50*len(rows) if mode=="assisted" else 0)
    print(kind, mode, f"n={len(rows)}, accepted/hour={len(rows)/hours:.2f},",
          f"median elapsed={median(x[2] for x in rows):g}h,",
          f"review={sum(x[1] for x in rows)}m, regressions={sum(x[3] for x in rows)},",
          f"INR/accepted={cost/len(rows):.0f}")
```

Local output (Python 3.13.14):

```text
layout manual n=2, accepted/hour=0.57, median elapsed=6h, review=30m, regressions=0, INR/accepted=2100
layout assisted n=2, accepted/hour=0.86, median elapsed=4.5h, review=40m, regressions=0, INR/accepted=1450
native manual n=2, accepted/hour=0.27, median elapsed=13h, review=70m, regressions=0, INR/accepted=4500
native assisted n=2, accepted/hour=0.26, median elapsed=16h, review=165m, regressions=1, INR/accepted=4650
```

</details>

In the layout examples the author saves enough time to pay for the extra review. On native upgrades the author is faster too, yet reviewer minutes more than double. The two assisted upgrades also have a longer median delivery time and a regression in the observation window. Averaging layout work and upgrades would invite the wrong procurement decision.

I’d initially approve the tool on the work where acceptance gets cheaper, instrument higher-risk categories and revisit after more matched pairs. Publish sample sizes, dispersion and the tails. Ask whether the same two reviewers are now the bottleneck and whether support absorbed costs outside the seven-day window. The worksheet demonstrates how to make that judgment. It supplies no estimate of the tool’s effect on your team.

## Related reading

- [Give a coding agent enough context to change a live React Native screen](../ai-assisted-development/coding-agent-existing-react-native-app.md)
- [What a coding agent should carry across a React Native upgrade](../ai-assisted-development/ai-assisted-react-native-upgrades.md)
- [Would You Launch or Fund a Vibe-Coded MVP?](vibe-coded-mvp-due-diligence.md)

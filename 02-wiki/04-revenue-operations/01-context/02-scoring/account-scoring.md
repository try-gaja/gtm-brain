---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-25
tags: [revops]
related: []
---

# Account scoring

> **What this page is for.** How well an account fits, from 0 to 100, and the band the number falls in. `icp-qualifier` reads it to score every list, and the band is the fit half of [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]].
>
> **How to fill it.** From the criteria of [[01-foundations/02-audience/01-icp/icp.md]]: one row per criterion that separates accounts which already passed [[01-foundations/02-audience/01-icp/exclusion-rules.md]], never a row the gate already decides. Every row is read from a list, a website, a professional profile or a job board, with nobody on a call. The weights are ours: the most points go to the row competitors do not read, usually the technographic tell of [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], and an adjacent value is about half its sweet spot. Then score three or four real accounts end to end, one that should fail included: if they all land within fifteen points of each other, a row is doing no work. Say in one line that the weights are our reading.
>
> **When the company departs from this guide.** A company whose segments differ on size, on the role that opens the door or on hiring writes those rows once per segment, one line per segment under the row.

*Replace this block with one bold sentence: how well an account fits, from 0 to 100, read from outside. Then one sentence: what the weights were built from, on which date, and after how many closed deals, won and lost, they are re-derived.*

## The rows

> The standard rows. Delete a row that separates nothing among the accounts that pass the gate, and add at most one, close to what the site shows. A row is named for what it reads: row 2 is Industry where the ICP's industries separate the accounts, Business model where the model does. The sweet spots add up to 100.

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | *the core market*, **10** | *reachable, harder*, **5** | *outside*, **0** |
| 2 | Industry or business model | *the industry or the model the ICP names*, **5** | *an adjacent one*, **3** | *unrelated*, **0** |
| 3 | Size | *the band that converts*, **25** | *one band out*, **13** | *too small or too large*, **0** |
| 4 | Their customers | *the profile that matches the wins*, **10** | *one step away*, **5** | *unrelated*, **0** |
| 5 | The role that opens the door | *present and recently arrived*, **10** | *present*, **5** | *absent*, **0** |
| 6 | The technographic tell | *the tool or signal only this company reads*, **20** | *the generic stack signals*, **10** | *none*, **0** |
| 7 | Funding or momentum | *a round in the last six months*, **10** | *in the last twelve*, **5** | *older or none*, **0** |
| 8 | Hiring into the function | *several roles open*, **10** | *one role*, **5** | *none*, **0** |

## Where each row is read

> One line per row: the source a list or a lookup reads it from, such as the LinkedIn headcount, the headquarters country, a job board, a funding database, a DNS lookup on the domain.

| Row | Read from |
|---|---|
| *[row]* | *[the source]* |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)

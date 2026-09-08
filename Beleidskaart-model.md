# Beleidskaart model

A beleidskaart (policy map) is an argued mapping from policy options to predicted outcomes on shared indicators, plus the record of every critique made against it and how each was resolved. This page is the full object model behind the summary table in the [README](https://github.com/atlasshb/ideomachy#readme).

## Object model

| Node | NL label | Fields | Notes |
|---|---|---|---|
| Question | **Vraagstuk** | `titel_nl`, `probleemanalyse_nl`, `afbakening_nl`, `kaartversie`, `redacteur`, `beheerdersgroep` | Root of one map; one per topic |
| Baseline | **Nulalternatief** | same fields as Beleidsvariant, `is_nulalternatief = true` | A reserved variant, criticisable like any other — this is the MKBA nulalternatief rule, not an invention |
| Option | **Beleidsvariant** | `label_nl`, `is_nulalternatief`, `beschrijving_nl`, `herkomst` | 1..n per map |
| Indicator | **Indicator** | `naam_nl`, `eenheid`, `populatie`, `horizon`, `effectdomein` | First-class node, not a text field — it is the matrix column |
| Prediction | **Voorspelde uitkomst** | `richting` (+/−/0), `omvang` (groot/matig/klein/onbekend), `bandbreedte`, `onzekerheid` | The join of one variant and one indicator — the matrix cell |
| Causal step | **Aanname** | `causale_stap_nl`, `falsifieerbaar`, `bewijsplafond` | One link of the beleidstheorie; a node, because most critiques target exactly this |
| Evidence | **Bron** | `url`, `alinea_anker`, `bewijssoort_E`, `contextafstand_R`, `opdrachtgever`, `herkomst` | `herkomst` is `officieel` (anchored into a real document) or `gereconstrueerd` (built here from public sources) |
| Critique | **Kritiek** | `soort`, `bewering_nl`, `auteur`, `status`, `betwist`, `is_onaf` | Attached to exactly one target node |
| Ruling | **Besluit** | `uitkomst`, `motivering_nl`, `kaartversie_na`, `besloten_door` | Always written, even for a rejection |

**Relationships:** a Vraagstuk contains 1..n Beleidsvarianten and measures on 1..n Indicatoren; a Beleidsvariant predicts 0..n Voorspelde uitkomsten; each Voorspelde uitkomst rests on 1..n Aannames, which may cite 0..n Bronnen (a Voorspelde uitkomst can also cite a Bron directly); a Kritiek targets exactly one of Vraagstuk / Beleidsvariant / Voorspelde uitkomst / Aanname and gets 0..1 Besluit, and carries a `herkomst` pointer back to the Discourse Post it came from. An accepted `alternatief` **becomes** a new Beleidsvariant — how the map grows. An accepted `herformulering` forks the Vraagstuk and keeps both maps linked.

Every node id is **stable and permanent**, and every map version is addressable (e.g. `/kaart/13/v4#A2`, "as it stood on 8-9-2026") — what makes a node quotable without the quote being silently edited out from under a reader later.

## The fenced JSON block

In tier A, the map lives entirely inside an ordinary Discourse wiki post (post #1 of the topic). Humans read Dutch headings; automation reads a fenced ` ```beleidskaart ` block at the end of the same post, holding the identical content in machine-readable shape:

```
## Vraagstuk
## Probleemanalyse
## Afbakening
## Indicatoren
## Nulalternatief
## Beleidsvariant 1..n
### Voorspelde uitkomsten
### Aannames
### Bronnen

```beleidskaart
{ "kaartversie": 4, "vraagstuk": { ... }, "varianten": [ ... ], "indicatoren": [ ... ] }
```
```

Because post #1 is a **wiki post**, editors other than the original author can maintain the map without needing full admin rights. Nothing about this format is throwaway: the same JSON contract is what a tier-B theme component would render as a matrix, and what a tier-C standalone viewer would ingest directly — see [[Roadmap]].

## Matrix rendering rules (niveau 0)

Level 0 of a beleidskaart is always the **uitkomstenmatrix**, not a list of options:

- **Rows** are beleidsvarianten, nulalternatief always shown first as the point of comparison.
- **Columns** are indicatoren, grouped by `effectdomein` (5–8 domains at level 0 on a real dossier; a small map shows every indicator).
- **Cells** are voorspelde uitkomsten: richting, omvang, a worded evidence chip (never a numeric bar — see [[Bewijs-en-relevantie]]), and an open-critique count.
- **An empty cell is a claim, not a blank.** If a variant predicts nothing on an indicator, the cell says so and offers the critique composer directly — silence about an effect is itself contestable.
- A separate **stand van het debat** counter (`3 open · 2 verwerkt · 1 afgewezen (1 betwist)`) sits beside the evidence chip, so "how well underpinned" and "how contested" are never one number.
- Deliberately **no vote count and no declared winner** — a vote on a claim is the echo-chamber signal the concept exists to counter.
- Contributions that don't reach the bar for a full entry — an option with no predicted outcome, "just do it like Finland" — are never blocked. They land in a visible **onaf** list at the bottom of level 0, open for anyone (including the AI jury) to complete later.

Navigation drills from level 0 (matrix) into level 1 (one beleidsvariant, all its uitkomsten) into level 2 (one aanname, its bronnen, its critiques) and back. Every node at every level carries the critique composer; a critique that cannot name a target node is not accepted.

## Mobile variant

Desktop renders the matrix as a table. Mobile renders **one card per beleidsvariant**, indicators as rows inside the card, swipe between cards. The nulalternatief is always card 1, labelled as the comparison point. Each indicator row leads with **wie het raakt** (populatie) and **hoe groot** (omvang) before the evidence chip. Node ids, `falsifieerbaar`, E/R codes and the version log sit behind a "meer details" disclosure rather than showing by default — a citizen with three minutes on a phone should never have to parse a node id to understand a predicted outcome.

See [[Kritiek-types]] for what a reader can do once they've read a cell, and [[Bewijs-en-relevantie]] for how the evidence chip's wording is derived.

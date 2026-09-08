# Bewijs en relevantie

A beleidskaart scores evidence on **two independent axes**, not one. This page explains why one axis was not enough, what each axis measures, the ceiling rule that combines them, and why the result is always shown as words, never as a bar.

## Why one axis fails

An evidence-based-medicine style ladder (RCT at the top, opinion at the bottom) rates **internal validity** — how well a study was identified — while a policy debate also needs to know **how relevant** that study is to the question actually being asked. Collapsing both into one number produces a specific, discrediting failure: a randomized cash-transfer trial from a low-income country can outrank a well-matched observational study from a comparable OECD economy, purely because RCTs sit higher on the validity ladder, even though the RCT's population and institutions have almost nothing to do with the question at hand. One example like that is enough to make a reader stop trusting the whole scoring system.

## Bewijssoort (E) — how well was it identified?

| Code | Meaning |
|---|---|
| **E0** | geen bron |
| **E1** | opinie, pleitbezorging, standpunt |
| **E2** | observationeel of beschrijvende statistiek, inclusief CBS-registerdata |
| **E3** | quasi-experimenteel, of doorgerekend model met expliciete aannames (CPB/PBL/SCP-doorrekening) |
| **E4** | RCT of systematische review |

## Contextafstand (R) — how far is it from here?

R counts **distance**, not quality. R0 is closest to the question at hand; R3 is furthest.

| Code | Meaning |
|---|---|
| **R0** | zelfde populatie en setting: dit land, deze doelgroep, deze periode |
| **R1** | vergelijkbaar land en institutionele context; andere periode of deelpopulatie |
| **R2** | ander land binnen dezelfde institutionele familie (OESO/EU); andere doelgroep |
| **R3** | ander continent en andere instituties |

## The ceiling rule

```
bewijsplafond = min(E, 4 − R)
```

Concretely: a randomized cash-transfer trial from a very different context (E4, R3) caps at **1** — the trial itself is strong, but it says little about the question being asked here. An observational study from a similar OECD country (E2, R2) caps at **2**. A CPB doorrekening of the actual Dutch policy being discussed (E3, R0) caps at **3**, above the foreign RCT. The failure mode described above disappears **arithmetically**, as a consequence of the formula, rather than depending on an editor's taste each time it comes up.

Both coordinates are always displayed **together with the source they came from** — never as a bare ceiling number floating on its own. A source's `Bron` record also carries `opdrachtgever` (who paid for it — usually the first question raised about any report in a Kamer debate) and `herkomst`, which is `officieel` when the source is a paragraph anchor into a real document (a memorie van toelichting, an IBO, a doorrekening) or `gereconstrueerd` when the map was built here from public sources without a matching official document to anchor into. Reconstruction, not original authoring, is treated as the realistic workflow — nobody in Den Haag is expected to write a beleidskaart from scratch first; the more valuable use is reconstructing an existing dossier and showing where its own sourcing is thin.

## Non-policy maps: Grond instead of Bron

Not every map on Ideomachy is a policy map — a philosophical thesis (e.g. a debate about religious authority) has no CPB doorrekening to cite. For those, `Bron` widens to **Grond**, typed as *empirisch*, *tekstueel*, or *logisch*, with the E ladder selected according to which ground type applies (a textual ground is never scored against an RCT ladder built for empirical claims). The R axis — distance from the tradition or context under discussion — applies unchanged.

## "Bewijs" chip vs. "stand van het debat"

These are two different numbers and the interface never merges them:

- The **bewijs chip** (`bewijs: zwak (E4 · R3)`) answers *how well underpinned is this specific prediction* — and is always a **worded** chip (zeer zwak / zwak / matig / sterk), never a filled bar. A filled bar reads as a quality score to anyone who has used the rest of the internet; a worded chip with a one-tap explainer does not:

  > **bewijs: zwak (E4 · R3)**
  > Dit zegt hoe goed deze voorspelling onderbouwd is — *niet* of het een goed plan is. Een goed onderzocht slecht plan krijgt een hoge score.

- The **stand van het debat** counter (`3 open · 2 verwerkt · 1 afgewezen (1 betwist)`) answers *how contested is this node right now* — a count of kritieken and their resolution states (see [[Kritiek-types]]), with no relation to the evidence chip at all. A node can be well-underpinned and heavily contested at the same time, or poorly-underpinned and uncontested simply because nobody has looked closely yet — the interface is built to let both be true and visible simultaneously, rather than collapsing them into one "trust score."

## What the AI jury does with these axes, and what it doesn't

The AI jury (see [[AI-jury]]) proposes E and R coordinates for each cited source, always with a one-line justification, and a human confirms or adjusts before the coordinates count. The two axes fix the RCT-outranks-CPB failure arithmetically, but they cannot catch someone citing a real, well-scored paper that simply does not support the specific claim drawn from it — no automated system does that reliably. That is why E and R are always AI **proposals**, always shown next to the source they describe, and never rendered as a bare, unexplained number.

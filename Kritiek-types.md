# Kritiek-types

Every reply to a beleidskaart is a typed **kritiek** (critique), attached to exactly one node. There are four types a citizen chooses from as buttons, and three more that only an editor (human or, as a proposal, the AI jury) may apply as a reclassification.

## The four citizen buttons

| Button (what the citizen sees) | Tag (system) | Meaning | Scored? |
|---|---|---|---|
| **Dit klopt niet** | `onjuist` | The node asserts something false — a wrong number, a causal step the cited source doesn't actually support, a misread source. | yes, on `validiteit` |
| **Hier mist iets** | `onvolledig` | The node omits something material — a risk, an affected group, a time horizon, a side effect. Claims nothing is *false*, just incomplete. | yes, on `validiteit` |
| **Ik zie een ander plan** | `alternatief` | A beleidsvariant (or, on a non-policy map, an interpretation) is missing from the map entirely. | yes, on `validiteit` |
| **Ik weeg dit anders** | `waardeverschil` | Accepts every prediction and assumption on the map, and still disagrees with the choice — because the indicators are traded off differently (e.g. weighing budgettary sustainability above poverty reduction, or the reverse). | **never** |

`waardeverschil` is the type that makes the other three honest. Without it, someone who accepts the facts but disagrees about the trade-off has nowhere to go except `onjuist` — laundering a value disagreement into a factual dispute, exactly the mechanism that turns policy debates into fights about who is lying. It renders in its **own lane**, never mixed into the factual bezwaren count, no validity number, no evidence asked. It resolves as *"opgenomen als expliciete weging"* — the map records that a trade-off is contested, and by whom, rather than pretending it can be settled.

### Example (from the UBI worked example)

> Post #3: *"Volledig UBI is fiscaal onhoudbaar."* — targets cell O1 × Begrotingssaldo, tagged `onjuist`.
> Same post, second sentence: *"Bovendien weegt budgettaire houdbaarheid zwaarder dan armoedereductie."* — targets the Begrotingssaldo indicator itself, tagged `waardeverschil`, unscored, its own lane.

One reply, two kritieken. This is the norm rather than the exception — the worked example in the design source finds twelve map actions across eight posts.

## The three editor-only reclassifications

A citizen never has to learn these — they exist as reclassifications an editor (or the AI jury, as an unconfirmed proposal) can apply to a critique already filed:

- **`onzekerheid`** — the map states a claim more precisely than the evidence actually allows. Resolving it widens the `bandbreedte` or sets an explicit `onzekerheid` flag on the outcome, rather than changing the score. This keeps a well-identified null result from landing on the same footing as an absent literature — strength lives in the evidence axes (see [[Bewijs-en-relevantie]]), uncertainty lives here.
- **`niet-ter-zake`** — the critique doesn't actually engage the node it targets. It is closed with a written reason; the original post stays visible, it just doesn't change the map.
- **`herformulering`** — the framing of the vraagstuk itself is contested (a housing-supply question reframed as a migration question, say). This is the one type allowed to target the **Vraagstuk node itself**. An accepted `herformulering` forks the map at the root and keeps both resulting maps linked, so neither framing simply wins by having been written first.

A fifth kind of contribution exists that is not a critique at all: **`bron toevoegen`** — adding an independent supporting source to any node, with no attack implied. Without an explicit non-adversarial path in, an arena that only accepts attacks selects for critics and nothing else.

## Resolution states

Every kritiek is always in exactly one state:

| State | Meaning |
|---|---|
| **open** | Filed, not yet ruled on |
| **geaccepteerd** | The map changed; `kaartversie` increments and the diff is recorded |
| **afgewezen** | Rejected, with a written `motivering` — rejection without a stated reason is not an available state |
| **samengevoegd** | Duplicate of an existing critique; original author still credited |
| **onaf** | Parked because it doesn't yet meet a completeness requirement (e.g. an `alternatief` with no predicted outcome) — visible, not discarded, and open for anyone (including the AI jury) to complete later |

An `afgewezen` critique can always be flagged **`betwist`** by any user — contested rejections stay visible on the node and on a site-wide *afgewezen kritieken* list rather than disappearing once an editor has ruled. On a single-editor map this is the countermeasure to editorial capture: refusals stay on the record as refusals, and *"the editor rejected these objections, and here is why"* becomes a publishable artefact in its own right rather than something only visible to whoever goes looking.

## The map is the object of record

If the thread and the map ever disagree — someone posted a strong new source three replies ago that the map hasn't absorbed yet — **the map is treated as stale, not wrong**, and staleness is itself a critique rather than something that silently overrides the map. The `jury` account automatically files an **open** critique of type `onvolledig` on the affected node ("deze knoop is niet bijgewerkt na post #N"), and the node shows a neutral chip: *"achterstand: 1 post nog niet verwerkt."* Nothing outside the map changes the map directly — the redacteur closes the gap by ruling on that critique like any other.

This is stated in the interface itself, in Dutch, directly on the map:

> **De kaart is de actuele stand. De thread laat zien hoe we er gekomen zijn.**
> Wijkt de thread af? Dan loopt de kaart achter — dat is een openstaand bezwaar, geen correctie.

See [[Beleidskaart-model]] for where each kritiek attaches in the object graph, and [[AI-jury]] for how the AI proposes classifications without ever writing to the map directly.

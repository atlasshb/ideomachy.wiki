# Roadmap

Ideomachy's beleidskaart redesign is planned in three tiers of increasing effort. The recommendation from the design source is explicit: **do tier A now, and only tier A** — with a handful of users and posts, the binding constraint is not rendering, it is that nobody has yet written a single structured map or typed critique. None of tier A is throwaway work: the fenced `beleidskaart` JSON contract it establishes is the exact input tier B renders and tier C consumes later.

## Tier A — this week, no new code beyond the workflow (effort S)

Uses what Discourse already has installed (`discourse-templates`, `discourse-solved`, tags, wiki posts) plus a rewritten n8n workflow:

1. A **beleidskaart-template** via `discourse-templates`: fixed Dutch headings (Vraagstuk, Probleemanalyse, Afbakening, Indicatoren, Nulalternatief, Beleidsvariant 1..n, Voorspelde uitkomsten, Aannames, Bronnen) plus a fenced ` ```beleidskaart ` JSON block with the same content in machine-readable shape, stable node ids, and a `kaartversie`. Post #1 is a wiki post so it can be maintained without handing out admin.
2. **Accounts and groups first**: the `jury` account and `kaartbeheerder` group, created by hand since every account starts at TL0.
3. **Tags**: the four citizen types, the three editor reclassifications, `ai-voorstel` on every jury post, `onaf`, and `kaart-v<N>` on the topic. The old `awaiting-score`/`completed` tags are retired — state derives from the open-critique count, never from a tag someone forgets to flip.
4. **Reply-templates**, one per citizen type, phrased as the button sentence — the tier-A stand-in for a real composer UI.
5. A **pinned guide**, "Hoe werkt een beleidskaart", in plain Dutch with the UBI matrix as a worked example.
6. **`discourse-solved` repurposed** as *bezwaar verwerkt*, for a free "accepted" affordance and filterable state — needs verifying it can actually be relabelled on the `arena` category before promising it.
7. **The n8n workflow rewritten**: webhook entry instead of manual trigger, Dutch prompt, seven-type classification, E/R evidence proposals, JSON output, replies posted from `jury` — full detail in [[AI-jury]].

## Tier B — weeks (effort M)

A Discourse theme component (JS/Glimmer) that finds the fenced `beleidskaart` block in post #1 and renders level 0 as an actual matrix: the desktop table, the mobile card variant, evidence chips with the tap-to-explain behaviour, the stand-van-het-debat counters, the waardelane, and the onaf list — plus the four-button composer bar. Everything still lives inside ordinary Discourse posts; the component only renders, it does not become a second store of truth.

**Risk to close first:** `docker-compose.yml` currently pins `discourse/discourse:latest`. An unattended weekly image pull (see [[Operations]]) can change Discourse's plugin API contract under a theme component with no warning. Pin a digest or dated tag before shipping tier B.

## Tier C — months (effort L)

A separate Open Policy viewer, with the map as the primary object and Discourse kept as the discussion and identity backend underneath it: cross-map search, an editor diff UI, versioned and individually citable node URLs, the officiële-kaart / annotatielagen split (one immutable ministry-owned map plus fractie/journalist/researcher annotation layers referencing the same stable node ids), a weekly "wat is er veranderd in dit dossier" digest, a public "afgewezen bezwaren met motivering" page, and JSON-LD export for embedding elsewhere.

## Gates

| Tier | Gate |
|---|---|
| A | No formal gate — ships this week; low enough cost that the JSON contract alone justifies it |
| B | Pin the Discourse image to a digest before shipping; otherwise gated on tier A actually being used |
| C | **n=1 qualitative gate:** one real, currently open or closed Dutch policy dossier, reconstructed here as a full uitkomstenmatrix, that a **named** journalist, fractiemedewerker or researcher states in writing beats the original source documents for their own purpose. If no such person can be found, or the answer is no, a renderer will not fix that — tier C does not proceed on Montijn's reading alone; an external reader with an actual job to do is the point of the gate, not a second opinion from the concept's own author. |

The earlier tier-B gate design ("3 maps, ≥10 typed critiques, ≥3 distinct humans in six weeks") was replaced because it measured distribution on a very small site rather than whether the concept itself works for anyone with a real use for it.

## Ronde-2 vragen voor Montijn

Open questions carried forward from the design review, still awaiting the concept's originator:

1. De uitkomstenmatrix dwingt af dat varianten op dezelfde indicatoren voorspellen. Wat moet er gebeuren als een variant bewust een indicator toevoegt die de andere varianten niet hebben — nieuwe kolom voor iedereen (met lege cellen als zichtbaar bezwaar), of een kolom die alleen bij die variant hoort?
2. Een leeg vak in de matrix behandelen wij als een claim: "hier is niets voorspeld". Is dat streng genoeg, of moet een variant pas als volwaardig tellen wanneer alle indicatoren zijn ingevuld?
3. Waardeverschil wordt niet gescoord en niet verworpen. Wat is dan de juiste afsluiting: opnemen als expliciete weging in de kaart, of eeuwig open laten staan als zichtbaar meningsverschil?
4. Bij herformulering splitsen wij de kaart aan de wortel en houden we de takken gekoppeld. Wie is redacteur van de nieuwe tak — de indiener van de herformulering, of dezelfde redacteur?
5. De contextafstand R telt afstand, niet kwaliteit (R0 = hier, R3 = ander continent). Is dat plafond `min(E, 4 − R)` verdedigbaar, of wil je dat de redacteur R per vraagstuk anders kan wegen?
6. Wat is de n=1 testcase: welk lopend of afgesloten Nederlands dossier reconstrueren wij, en welke concrete lezer — journalist, fractiemedewerker, onderzoeker — mag beslissen of de kaart de brondocumenten verslaat?

See [[Beleidskaart-model]] and [[Kritiek-types]] for the object model these questions refer to, and [[Audit-2026-09-08]] for what the roadmap is a response to.

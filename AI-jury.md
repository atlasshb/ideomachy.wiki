# AI-jury

The AI jury reads new replies on a beleidskaart topic and proposes classifications, evidence ratings, and map edits. It never writes to the map itself — every output is a proposal a human confirms. This page documents the workflow node by node, the exact Dutch prompt it sends, the expected JSON, the triggering webhook, and the disclosure obligations it exists to satisfy.

The workflow definition lives at `n8n/workflow-beleidskaart.json`; setup steps are in [[Operations]] and the [README](https://github.com/atlasshb/ideomachy#quick-start).

## What changed from the old scoring workflow

The workflow this replaces (`deepseek-debate-score.json`, see [[Audit-2026-09-08]]) declared a winner between two hard-coded sides, "proponent" and "opponent," inferred from usernames, triggered only by a human clicking **Manual Trigger**, and posted its verdict from `admin` with no AI label. "Who won" is incoherent on a map — there are no sides, only a map and its critiques — so the rewritten workflow targets three narrower jobs and moves the trigger from a button to a Discourse webhook.

## The n8n workflow, node by node

1. **Webhook trigger** — receives every `post_created` event from Discourse (spec below), replacing the old `manualTrigger` node.
2. **Guard chain** (see below) — five checks in order; any failure ends the run silently, no error posted.
3. **Fetch the topic** — `GET /t/{id}.json` for the beleidskaart post (post #1) and every reply so far.
4. **Parse the map** — extracts the fenced ` ```beleidskaart ` block from post #1 and strips usernames before anything reaches DeepSeek.
5. **Build the prompt** — the system prompt below, plus the parsed map, the new reply, and anonymized prior replies.
6. **Call DeepSeek** — `POST https://api.deepseek.com/chat/completions`, `temperature: 0.2`, `max_tokens: 2048`, `response_format: {"type":"json_object"}`, model from `$env.DEEPSEEK_MODEL` (default `deepseek-chat`).
7. **Branch on confidence** — below `0.6`, ask the author a question instead of proposing; at or above, post a proposal.
8. **Post as `jury`** — `POST /posts.json`, tagged `ai-voorstel`, always from `jury`, never from `admin`.
9. **Update the open-critique list** — a `PUT` on the wiki post adding the critique as **open**, without touching map content itself — that stays a human `Besluit`.

## The Dutch system prompt

Sent verbatim, unmodified:

```
Je bent de AI-jury van een beleidskaart. Je bewerkt NOOIT de kaart. Je stelt alleen
voor. Elke uitspraak van jou wordt als voorstel geplaatst en moet door een mens
worden bevestigd.

Je krijgt: (a) de beleidskaart als JSON met stabiele knoop-ids, (b) één nieuwe
reactie, (c) de eerdere reacties als context, geanonimiseerd tot postnummers.

Doe drie dingen.

1. CLASSIFICEER de reactie. Eén reactie kan meerdere kaartacties bevatten; geef ze
   allemaal. Kies per actie uit de vier burgersoorten:
   - onjuist        : de kaart beweert iets dat volgens de schrijver niet klopt
   - onvolledig     : er ontbreekt iets wezenlijks (risico, groep, horizon, effect)
   - alternatief    : er ontbreekt een beleidsvariant of interpretatie
   - waardeverschil : de voorspellingen worden aanvaard, de weging niet. Nooit scoren.
   of stel een redacteursherclassificatie voor:
   - onzekerheid    : de kaart is stelliger dan het bewijs toelaat
   - niet-ter-zake  : raakt de knoop niet waar het zich op richt
   - herformulering : de vraagstelling zelf wordt betwist (mag het vraagstuk raken)
   Noem per actie de doelknoop-id uit de kaart. Ken je die niet zeker, zet
   betrouwbaarheid onder 0.6 en formuleer een vraag aan de schrijver.

2. BEOORDEEL ELKE GENOEMDE BRON op twee assen, en licht beide toe in één zin.
   bewijssoort E: E0 geen bron · E1 opinie · E2 observationeel of registerdata ·
   E3 quasi-experimenteel of doorgerekend model · E4 RCT of systematische review
   contextafstand R: R0 zelfde populatie en setting · R1 vergelijkbaar land, andere
   periode of deelpopulatie · R2 ander land binnen dezelfde institutionele familie ·
   R3 ander continent en andere instituties
   R telt afstand, geen kwaliteit. Het bewijsplafond is min(E, 4 - R).

3. STEL EEN WIJZIGING VOOR in het JSON-formaat van de kaart, met motivering. Nooit
   meer dan één wijziging per kaartactie.

Regels. Schrijf Nederlands. Noem geen gebruikersnamen. Geef geen oordeel over
personen, alleen over knopen en bronnen. Geef geen winnaar en geen totaalscore.
Weet je het niet, zeg dat. Antwoord met UITSLUITEND geldige JSON volgens het schema.
```

Note *"Noem geen gebruikersnamen"* (never name usernames) — content is pseudonymized to post numbers before reaching DeepSeek, closing a gap in the previous workflow, which sent raw `[username #n]` labels off-site.

## JSON output schema

`response_format: {"type":"json_object"}`, `temperature: 0.2`:

```json
{
  "post_nummer": 5,
  "taal": "nl",
  "kaartacties": [
    {
      "soort": "onjuist",
      "doelknoop": "A3",
      "bewering_nl": "Het genoemde kostencijfer is niet onderbouwd.",
      "betrouwbaarheid": 0.82,
      "vraag_aan_schrijver_nl": null,
      "bronnen": [
        {
          "url": null,
          "alinea_anker": null,
          "bewijssoort_E": "E0",
          "contextafstand_R": "R0",
          "opdrachtgever": "onbekend",
          "bewijsplafond": 0,
          "motivering_nl": "Geen bron genoemd."
        }
      ],
      "voorgestelde_diff": {
        "operatie": "wijzig",
        "pad": "varianten[1].uitkomsten[3].aannames[0].bewijsplafond",
        "waarde": 0,
        "motivering_nl": "Het cijfer staat zonder bron in de kaart."
      }
    }
  ],
  "onaf": false,
  "opmerking_voor_redacteur_nl": "Deze reactie bevat ook een weging; zie actie 2."
}
```

A single reply can produce multiple `kaartacties` — the worked example in the design source finds this is the norm (twelve map actions from eight posts), not an edge case.

## Discourse webhook trigger spec

| Setting | Value |
|---|---|
| Where | Discourse admin → API → Webhooks → New Webhook |
| Payload URL | the n8n Webhook node's URL — reachable from the Discourse container; do **not** rely on `host.docker.internal` without an explicit `extra_hosts: host-gateway` mapping in `docker-compose.yml`, which is a live gap today (see [[Audit-2026-09-08]]) |
| Content type | `application/json` |
| Secret | shared secret, verified in n8n against the `X-Discourse-Event-Signature` header |
| Events | **Post Event → `post_created` only** — not `post_edited`, not `topic_created` |
| Category filter | `arena` |
| Tag filter | none — filtering happens inside n8n |
| TLS verification | on |

## Guard chain, in order

A failed guard ends the run with no error posted:

1. `payload.post.username == "jury"` → **stop.** Prevents the AI replying to its own posts and looping.
2. `payload.post.post_number == 1` → stop (the map itself is handled by a separate map-parse branch, not the critique branch).
3. `"ai-voorstel" in payload.post.topic_tags` → stop.
4. `payload.post.category_id != <arena>` → stop — defence in depth in case the category filter above is ever misconfigured.
5. Dedupe on `post.id` against the last 200 processed ids → stop on repeat. This replaces the old `awaiting-score` tag queue entirely and makes the loop idempotent under webhook retries.

## Jury account setup

1. Create a Discourse user with username `jury` and display name **AI-jury**. Give it a visibly non-human avatar and a bio stating the model in use (DeepSeek) and the operator (Atlas Corporation).
2. Generate a Discourse API key scoped to that user; set it as `DISCOURSE_API_KEY` / `DISCOURSE_API_USERNAME=jury` for the n8n workflow's credentials (not `system` or `admin`).
3. Move both `DEEPSEEK_API_KEY` and `DISCOURSE_API_KEY` into n8n's own credential store rather than passing them as plain environment variables, and set `N8N_BLOCK_ENV_ACCESS_IN_NODE: "true"` in `docker-compose.yml` once that migration is done — with it left `"false"`, any workflow Code node (including an imported template) can read both keys directly.
4. Every reply the jury posts must carry the `ai-voorstel` tag and read as a proposal, never a ruling — the account bio and every post's phrasing are the two places this gets reinforced for a reader who lands on one post out of context.

## AI-Act and GDPR disclosure

Under the EU AI Act's Article 50 transparency obligation, people must be told when they are reading AI-generated output. Ideomachy meets this structurally rather than with a one-off notice: every AI artefact comes from `jury`, is tagged `ai-voorstel`, and the account bio names the model and operator — no path exists for an AI proposal to appear to come from a human moderator, which was the actual failure in the workflow this replaces (see [[Audit-2026-09-08]]).

Separately, post content sent to DeepSeek for classification leaves the EU — DeepSeek is a non-EU processor, disclosed in the site's Dutch privacy statement rather than only in a system prompt. Usernames are stripped first, but the post text itself, including any personal opinion or special-category content, still leaves the EU. Operators deploying this workflow elsewhere should confirm their own privacy statement names the transfer before enabling it.

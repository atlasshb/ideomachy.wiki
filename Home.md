# Ideomachy Wiki

Ideomachy is a self-hosted, Dutch-language debate arena: Discourse for the community, n8n + DeepSeek for an AI jury, and a **beleidskaart** (policy map) as the object every debate is actually about. This wiki goes deeper than the [README](https://github.com/atlasshb/ideomachy#readme) on the concept, the deployment, and the design decisions behind it.

**Orientation, in five lines:**

1. A debate is not a thread — it is a **beleidskaart**: a map from policy options to predicted outcomes on shared indicators.
2. A reply is not a comment — it is a **typed kritiek**: `onjuist`, `onvolledig`, `alternatief`, or `waardeverschil`.
3. Evidence is scored on **two axes** (how well-identified, how far from here), never as a single bar.
4. An **AI-jury** account classifies critiques and proposes edits from DeepSeek — it never writes to the map itself; a human always rules.
5. The stack is plain Discourse + n8n + Postgres/Redis behind Caddy, deployed in three tiers of effort (A/B/C), starting from no new code at all.

## Pages

- **[[Beleidskaart-model]]** — the full object model, the fenced JSON block spec, matrix rendering rules, and the mobile card variant.
- **[[Kritiek-types]]** — the four citizen critique types and three editor-only reclassifications, Dutch button copy, resolution states, and the "map is the object of record" rule.
- **[[Bewijs-en-relevantie]]** — the two evidence axes (bewijssoort E0–E4, contextafstand R0–R3), the ceiling rule, and why evidence is a chip, never a bar.
- **[[AI-jury]]** — what the n8n workflow does, node by node, the Dutch system prompt, the JSON output schema, the webhook spec, and the AI-Act disclosure.
- **[[Architecture]]** — containers, ports, volumes, the real-IP overlay, and the backup/update scripts.
- **[[Operations]]** — deploying, running the fix scripts, backups, updates, CrowdSec, and rollback.
- **[[Roadmap]]** — the tier A/B/C plan, its gates, and the open questions still waiting on Montijn.
- **[[Audit-2026-09-08]]** — the findings from the 2026-09-08 design and systems audit, and what has and has not been fixed.
- **[[FAQ-NL]]** — a Dutch FAQ for people actually using the site to debate.

## A note on sourcing

Everything in this wiki traces back to the repository (`docker-compose.yml`, the Caddy and nginx configs, the deployment scripts), the two design documents (`ideomachy-openpolicy-design-v2.md` and the round-1 review that shaped it), and the 2026-09-08 audit. No user counts, testimonials, or outcomes are invented — where a number or a claim could not be verified, the relevant page says so rather than guessing.

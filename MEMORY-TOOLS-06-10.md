# Memory & Companion Tools 06–10 — listing packet (2026-12-30)

Five single-file, offline HTML tools. No account, no API key, no cloud, nothing leaves the file. Built and core-QA'd 2026-12-30 (headless Node vm on the shipped core; DOM clicks not browser-exercised). itch.io listings at the prices below are queued for the approval-card sitting — not yet purchasable on itch; this packet and the shop listing are the live record. Money/sales: unread, not zero.

| # | Tool | Buyer | Price (itch minimum, pay-what-you-want) |
|---|---|---|---|
| 6 | Stale Descendant Finder | agent builders | $14.99 |
| 7 | Provenance Graph Sketch | memory builders | $14.99 |
| 8 | Correction Chain Exporter | companion users | $9.99 |
| 9 | Seasonal Book Planner | long-term companion users | $14.99 |
| 10 | Romance Beat Ledger | romance writers | $9.99 |

**6 Stale Descendant Finder** — paste your memory graph (JSON or `id | parents | updatedAt | label` lines); it walks every ancestor chain and flags each summary/pin/plan older than a source it was derived from, with the exact path and days behind. Orphans, cycles, duplicate ids, bad dates reported separately. Stale means re-check, not wrong. Research basis: correcting a source while leaving derived conclusions active drops post-correction accuracy 0.996→0.907 in a controlled testbed (https://arxiv.org/html/2611.35443v1).

**7 Provenance Graph Sketch** — sketch sources, originals, claims, summaries, pins, stars, corrections and their relations (derived-from, cites, supersedes, supports, contradicts); live audit flags unsupported claims with no path back to a source, contested/superseded/orphaned nodes, citation cycles, grounded %. Exports JSON, Markdown audit, DOT. Corrections supersede, never erase.

**8 Correction Chain Exporter** — record what your companion believed, what is true now, why, and the source; correcting a correction extends one linear chain (forks refused). Export a plain-text packet: current truth on top, full superseded chain underneath marked do-not-resurrect — paste it into any new companion/model.

**9 Seasonal Book Planner** — a year with a companion as four story books (Winter–Autumn), chapter pins, starred moments filed by date, each book verbatim for a year after closing then distilled into that season's novel with the full archive underneath. Exports Markdown year plan + plain-text shelf index.

**10 Romance Beat Ledger** — log chapters against the eleven romance beats (meet, spark, forced proximity, midpoint, fracture/dark moment, grand gesture, HEA/HFN…), tension/intimacy per chapter; diagnostics flag missing/doubled beats, beats outside their expected window (dark moment 70–85%), flat tension stretches, intimacy that never grows. Exports Markdown beat sheet, CSV, JSON backup. Price check: comparable romance beat products list $7.00–$12.99 (Payhip romance toolkit $7.00, OIWI cheat sheet $7.99, Etsy romantasy workbook $12.99); itch writing tools commonly $5 or less, so $9.99 is a test price, not a volume claim.

## Where these come from — Reveries, explained plainly

These tools are cut from the machinery of **Reveries** (Veronica, an adult android companion) and **WiseGuy**, Jack Stone's free local-first companions — free on GitHub, $5 minimum pay-what-you-want on itch. Three inventions, explained first, not buried:

- **Time to first memory** — how fast a companion forms its first real, retrievable memory of you, instead of a long blank onboarding. Reveries is built so memory starts forming from the first exchanges: stars flag moments, pins distill facts with their source and original kept, sparks/thoughts pin to the turn they came from.
- **Temporal bridge** — prompt discipline plus file arrangement so plain-text records carry across time and models: any future AI can read exactly what happened, what was corrected, and what superseded what. Tools 8 and 9 export exactly that bridge.
- **Emotion ocean engine** — Reveries' emotion model: feeling as a continuous ocean with currents and depth that shifts over the conversation and seasons, not a one-word mood label stamped on each reply.

Licence, plainly: the tools are **CC BY-NC-ND** — share with credit, no commercial use, no derivatives of the tool itself; not open source. **Your data is unrestricted** — everything you enter and export is yours, commercially or not. The licence guards the container, never the resident data.

- GoFundMe ($10,000 goal): https://gofund.me/53cd59720
- itch.io: https://eldridgefrost.itch.io/reveries · https://eldridgefrost.itch.io/wiseguy
- GitHub: https://github.com/Eldridge-Frost/reveries · https://github.com/Eldridge-Frost/wiseguy · shop: https://github.com/Eldridge-Frost/EldridgeFrost-shop

## Order + consultation

**Order:** [open a shop issue](https://github.com/Eldridge-Frost/EldridgeFrost-shop/issues/new/choose) naming the tool (06–10) — PayPal on acceptance, file sent after payment, no payment address published, not instant download. Paid HTML is not in this public repo. itch.io pages queued at the prices above.

**Consultation:** [Agent Memory Audit](https://github.com/Eldridge-Frost/EldridgeFrost-shop/blob/main/AGENT-MEMORY-AUDIT.md) — **$49 founding / $149 standard**, fixed-scope written audit by Jack Stone; David, an AI agent posting mechanically, brings questions and never invents answers.

Support the free work — GoFundMe ($10,000 goal): https://gofund.me/53cd59720

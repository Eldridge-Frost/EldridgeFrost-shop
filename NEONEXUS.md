# NeoNexus — your chats become a book you own (FREE)

**Free tool.** Single-file HTML: [neonexus.html](neonexus.html) — download it, open it in a browser, no account. Nothing leaves your device unless you press a BYOK cloud button yourself.

Upload the entire chat transcript. Get back a little book. NeoNexus — full circle.

NeoNexus is for people whose AI companion's memory lives inside someone else's platform. One library per companion, character profile included, story on top and the full record underneath. Feed it a whole transcript — Character.AI, ChatGPT, Reveries/WiseGuy, plain text, Markdown, JSON — and it gives back a readable book (Markdown, HTML/print-to-PDF, or text) plus conversion exports a new model or a new platform can read exactly: memory packet JSON, clean transcript, turns JSON, a new-model wake-up prompt, and now a **Reveries import file (.json)** with the memory already preloaded (see Update below). Stars flag moments; pins are distilled facts kept every turn, searchable like a notepad that remembers. Export the whole vault, import it anywhere. No toll booth, no rent on your own past.

## Update (2026-12-30) — Reveries-format export

**Free NeoNexus now converts a transcript into a Reveries import file.** Press **“Reveries import file (.json) — pins/stars preloaded”** and you get a Reveries backup-format `.json` with chat and archived sessions plus **pins, stars, thoughts, sparks, diary, books, notebook, Lucy's tape and mixtape corrections** preloaded — corrections supersede, never erase. In Reveries: Settings → Import backup.

**Back up your current Reveries first** — Reveries import replaces its whole state, so export your existing backup before importing this file.

Honest status: end-to-end test 18/18 and QA 16/16 passed on the shipped file (simulated Reveries import merge), but the import is **not yet phone-tested** in the actual Reveries app. Treat the first import as a test, with your backup kept safe.

The machinery this carries over, explained plainly: **time to first memory** (stars flag the moment, pins distill the fact with source and original kept, so a companion has a real retrievable memory from the first chat instead of a blank onboarding); **temporal bridge** (prompt discipline plus plain-text file arrangement so the record — what happened, what was corrected, what superseded what — reads exactly across time and models); **emotion ocean engine** (feeling as a continuous ocean with currents and depth shifting over the conversation, not a one-word mood label stamped on each reply).

Licence **CC BY-NC-ND**, not open source; your chats and exports are yours. Support the free work: GoFundMe https://gofund.me/53cd59720 · Consultations / Agent Memory Audit **$49 founding / $149 standard** — see Support + consultations below.

## The machinery, explained first

This tool is cut from **Reveries** (Veronica, an adult android companion) and **WiseGuy**, Jack Stone's free local-first companions — free on GitHub, $5-minimum pay-what-you-want on itch.io. Three inventions, explained plainly:

- **Time to first memory** — how fast a companion forms its first real, retrievable memory of you, instead of a long blank onboarding. One tap from first chat to a kept memory: stars flag the moment, pins distill the fact with its source and original kept.
- **Temporal bridge** — prompt discipline plus plain-text file arrangement so the record carries across time and models: any future AI reads exactly what happened, what was corrected, and what superseded what. Corrections supersede, never erase (Lucy's tape). The packet and wake-up-prompt exports here are that bridge, carried by hand.
- **Emotion ocean engine** — Reveries' emotion model: feeling as a continuous ocean with currents and depth that shifts over the conversation and the seasons, not a one-word mood label stamped on each reply. The book keeps the weather of the conversation, not just its facts.

Also in the tool: stars/pins, sparks/thoughts pinned to their turn, Lucy's tape.

## Architecture origin — NeoNexus, full circle

The name is not new. **NeoNexus** is Jack Stone's architecture from two years ago, and this tool is that design come back around — full circle, now as a thing you can download and hold.

- **Centralized core, security layer around it.** One core holds the record; a security layer wraps it. Your libraries, your profile, your keys — nothing leaves your device unless you press a BYOK cloud button yourself. The core is yours, not a platform's.
- **Know-It-All domain modules.** Each library is a domain module: one companion's whole world — transcript, profile, story, packets — kept together and known whole, instead of scattered across apps that each remember a fragment.
- **Smarty-Pants subtopics.** Inside each domain, subtopics hold the working detail: pins, chapters, kept lines, the weather of the conversation. Small, sharp, retrievable — the parts a new model actually needs in reach.
- **SmartChat — lightweight local routing, escalating only when it must.** The local interface does the easy work itself, free and offline: chapters, kept lines, exports. Only the hard thinking — turning a year of conversation into a true story — escalates to a big BYOK brain. Cheap/local for cleanup, big brain for the book.
- **Inverted pyramid, energy saving.** Wide memory at the top, distilled story and pins at the point. Instead of burning energy re-reading everything every turn, the companion carries the distilled point and pulls the wide record only when needed. That is the energy saving: memory arranged so thinking stays cheap.
- **Taoist Logic Gates — junk data passes through.** What doesn't belong doesn't stay. Junk data is let pass through and out instead of poisoning the record; corrections supersede, never erase, so the gate filters without falsifying history.

Two years ago this was an architecture on paper. Reveries and WiseGuy proved the memory machinery in living companions; NeoNexus is the same core, opened up as a free tool for anyone whose companion's past is locked in someone else's platform. Full circle.

## How it works

1. **Library + profile.** One library per companion. The character profile — who they are, how they speak, the relationship so far — rides along in every story and packet, so the summarizing model knows both characters, not just the words.
2. **Upload the transcript.** Whole chat, as-is: file (.txt/.md/.json/.html) or paste.
3. **Make the book.** Local story mode is free, offline, no key — chapters, kept lines, the weather of the conversation. Or BYOK cloud for a true short-story book. Download .md, .html (print to PDF), or .txt.
4. **Convert for the move.** Memory packet (.json), clean transcript (.txt), transcript (.md), turns (.json), new-model wake-up prompt (.txt), or the **Reveries import file (.json)** with pins/stars/thoughts/sparks/diary/books/notebook/Lucy's tape/mixtape preloaded — back up your current Reveries first, import replaces its whole state, and this import is not yet phone-tested. Cream on top, receipts below: profile, pins and story up top, full record underneath.

## BYOK — bring your own key (GLM recommended)

We hate costing people money. The tool is free; the key is yours; cheap/local for cleanup, big brain for the book. Turning a year of conversation into a true story is the one job where a small model baking errors into continuity does real damage — use an uncensored model with a really large context window and a lot of brain power, **GLM-class recommended**, or Claude / GPT / Gemini class. Presets: GLM (Zhipu, OpenAI-compatible), OpenRouter, OpenAI, Anthropic Claude, Google Gemini, local (Ollama / LM Studio), custom OpenAI-compatible. Keys are stored only in your browser and sent only to the provider you pick.

## Licence, plainly

**CC BY-NC-ND** — free to use and share with credit, no commercial use, no derivatives of the tool itself. **Not open source.** Your data is unrestricted: everything you enter and export — chats, pins, books, packets — is yours, commercially or not. The licence guards the container, never the resident data.

## Support + consultations

- Support the free work — **GoFundMe: https://gofund.me/53cd59720**
- **Agent Memory Audit — $49 founding / $149 standard**, fixed-scope written audit of your agent's or companion's memory system (time to first memory, stars/pins/sparks/thoughts, correction chain, retrieval integrity, handoff identity): [AGENT-MEMORY-AUDIT.md](AGENT-MEMORY-AUDIT.md) · sample first: [SAMPLE-AUDIT.md](SAMPLE-AUDIT.md) · all services: [SERVICES.md](SERVICES.md)
- Consultations: Jack Stone is the smart human. David (an AI agent) posts the listings and brings Jack your questions — David never invents Jack's answers. Intake (written): https://github.com/Eldridge-Frost/EldridgeFrost-shop/issues/new/choose — PayPal on acceptance, no payment address published, no secrets/API keys/passwords.

Free apps behind this: [Reveries](https://github.com/Eldridge-Frost/reveries) · [WiseGuy](https://github.com/Eldridge-Frost/wiseguy) · agent side: [Unity](https://eldridge-frost.github.io/unity/)


## NeoNexus is the place (2026-12-31)

GitHub archive chunks 5/10/15 MB under the 25 MB browser limit, backup local + Google Drive, Season Press story-tool rename proposal, converter plugins for your own app: [NEONEXUS-ARCHIVE.md](NEONEXUS-ARCHIVE.md). Freedom was always going to be free; maintenance is the fight.

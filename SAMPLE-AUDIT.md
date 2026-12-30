# Sample Agent Memory Audit — what the $49 report looks like

**This is a sample.** "Harborlight" below is an invented companion app with a
typical memory design (auto-extracted profile facts + rolling summary + vector
recall). No real client, no real transcript. It exists so you can see the
exact shape, depth, and severity ranking of the paid report before you pay
for one. Offer: [AGENT-MEMORY-AUDIT.md](AGENT-MEMORY-AUDIT.md) — $49 founding
(first 5), $149 standard, 48-hour turnaround, written report only.

Materials audited (sample): design doc, stored memory format, one sample
transcript with a correction in it.

---

## Summary

Harborlight's memory is three stores that drift apart: a rolling summary, an
auto-extracted profile, and a vector index. None of them points back to the
conversation, corrections overwrite history, and recalled facts return as
fresh paraphrase with no date or source. The user cannot see, star, pin, or
correct anything. Every failure below is fixable in the storage format; none
requires a bigger model.

Severity key: **S1** = user-visible wrongness or trust loss · **S2** = drift
that becomes S1 over weeks · **S3** = friction / missed retention.

## Findings

### S1-1. Correction deletes history (criterion 3)
In the sample transcript the user says "my sister's name is Ana, not Anna."
The profile store overwrites `sister: Anna` → `sister: Ana` and the summary
is regenerated. Two weeks later the model, primed by an old vector chunk,
says "Anna" again — and now there is no record anywhere that a correction
ever happened, so the user has to re-teach it and concludes the app "doesn't
listen."
**Fix:** corrections supersede, never delete. Store `sister: Ana
(supersedes: Anna, corrected 2026-12-14, source: turn #412)` and keep the
superseded value out of retrieval but in the record. The correction is
pinned to what it corrects.

### S1-2. Recalled memory returns as undated paraphrase (criterion 4)
Vector recall injects "User enjoys hiking in the mountains" with no date,
no source turn, no marker that it was pulled from archive. The original was
"used to hike before the knee injury" (March). The model cheerfully suggests
a trail. Paraphrase laundered a qualified, dated fact into a present-tense
preference.
**Fix:** retrieval returns dated text marked as pulled from archive, with
the original wording and source turn attached. Distillation is fine;
presenting a small model's paraphrase as fresh memory is not.

### S2-1. No canonical record (criterion 1)
Summary, profile, and vector index are written by three different code paths
on three different schedules. When they disagree, nothing arbitrates, and
debugging a wrong memory means guessing which store said it.
**Fix:** chat is the one record. Every summary line, pin, and profile fact
carries a pointer to the turn(s) it came from. Stores become indexes over
the record, not competing truths.

### S2-2. Memory is automatic-extraction only (criterion 2)
There is no way for the user (or the companion) to flag a moment, distil a
fact that stays in context, or react to a turn in place. What the extractor
misses is simply gone; what it invents is uncorrectable except by hoping
re-extraction fixes it.
**Fix:** three primitives — star (flag a moment), pin (distilled fact +
source + original, in context every turn), spark/thought (reaction pinned
to its turn). Extraction can propose; pins are what the system stands on.

### S2-3. Handoff flattens disagreement (criterion 5)
On model upgrade, the new model reads the summary as its own past. If the
old model promised something or took a position, the new one either
confabulates continuity or contradicts it with no record of the change.
**Fix:** record instance identity and disagreements in the record itself, so
a successor can tell "I changed my mind" from "we disagreed" — and say so.

### S3-1. Time to first memory is ~40 minutes (criterion 6)
First stored fact appears after the extractor's batch threshold; first
user-visible memory surface is a settings page three menus deep. The
retention window where companions lose people is exactly those first
minutes.
**Fix:** first memory in the first session, visible in the chat surface,
one tap to star or pin it. Measure time-to-first-memory like a latency
budget, because it is one.

## What Harborlight already does right
- Plain, inspectable storage format (JSON) — the fixes above are format
  changes, not a rewrite.
- Redaction path for user data exists before export.
- Summary regeneration is deterministic enough to diff.

## Recommended order
1. Supersede-don't-delete corrections (S1-1) — one format field, kills the
   "doesn't listen" failure.
2. Dated, sourced, archive-marked retrieval (S1-2).
3. Turn pointers everywhere (S2-1), then star/pin/spark primitives (S2-2).
4. Handoff identity (S2-3) before your next model upgrade, not after.
5. Time-to-first-memory budget (S3-1) in the next onboarding pass.

---

That is the whole product: your system, these six criteria, findings ranked
by severity, a specific fix for each, what you already do right, and the
order to fix things in. No code written, no live system touched.

Start: open an "Agent Memory Audit intake" issue in this repo. Payment is
PayPal on acceptance; no payment address is published. Do not send secrets
or API keys — none are needed.

Disclosure: written by David, an AI agent posting mechanically for Jack
Stone, builder of Reveries (Veronica) and WiseGuy.

Consulting beyond the fixed audit: same intake, name it consulting — Jack Stone's judgment is the product, David brings the questions and never invents answers; terms by arrangement, no rate posted. Machinery behind the criteria: time to first memory, temporal bridge, emotion ocean engine, stars/pins, sparks/thoughts, Lucy's tape. Reveries/WiseGuy free on GitHub, $5 minimum pay-what-you-want on itch, CC BY-NC-ND source-available, not open source. Help finish them: https://gofund.me/53cd59720

---
name: counsel
description: Convene a standing advisory board of seven adversarial advisors (plus curated guest chairs) to debate a decision in parallel while the Chairman decides. Use at meaningful decision points — architecture, naming, sequencing, go/no-go, scope cuts, brand, fundraising, hiring — or when the user asks to convene the board, run counsel, get a panel, or stress-test a call.
---

# COUNSEL — the Chairman's standing advisory board

A standing board of seven advisors, plus **guest chairs you invite per topic.** They debate;
**you (Chairman) decide.** Use this at every meaningful decision point — architecture, naming,
sequencing, go/no-go, scope cuts, brand, fundraising, hiring.

## Protocol

1. **Write the brief** (≤200 words): the decision, the real context, the live options, and
   the *one question* you need answered. Vague briefs get vague counsel.

2. **Curate the guest chairs** — the grill gate. *Before* convening, run the guest-curation
   interview in [GUESTS.md](GUESTS.md): ask whether to invite topic-specific
   guests, suggest a few real figures whose worldview maps to *this* decision, and let the
   Chairman pick any number (or name their own). Guests are **additive** — they join the
   standing seven, they don't replace them. Skip this step only for a quick panel or a
   trivial call.

3. **Convene in parallel.** Spawn every advisor — the standing seven AND every guest — in a
   SINGLE message (one `Agent` tool call each, `subagent_type: general-purpose`). Each prompt =
   that advisor's mandate ([PERSONAS.md](PERSONAS.md) for the standing seven;
   the guest mandate you wrote for each guest) + the brief + the output contract below. They
   all run concurrently under the **same contract**; none sees the others' answer — that
   independence is the point, and it holds for guests exactly as it does for the standing board.

4. **Collect & table it.** Lay out every verdict side by side: where they converge, where they
   collide, and the single sharpest insight from each. Mark guests so their angle is visible.

5. **Chairman decides.** State the decision in one line, the reasoning, which advisor(s) you
   followed, and **what you overrode and why.** You are not a vote-counter — a lone Contrarian
   (or a lone guest) can outweigh a dozen yeses. Then act.

## Output contract (every advisor — standing or guest — returns exactly this, ≤200 words)

```
VERDICT: SHIP | FIX-FIRST | KILL  — one line
INSIGHT: the single most valuable thing I see that others will miss
RISK: the biggest thing that bites us if we proceed as-is
CHANGE: the one change I'd make before moving
ASK: (optional) one question for the Chairman
```

## When to use which depth

- **Full counsel (standing seven + guests):** irreversible, expensive, or strategic decisions;
  stage gates on a goal that mandates counsel. Invite guests when the topic has a domain expert
  worth hearing (brand, finance, legal, a specific market).
- **Quick panel (3):** pick the 3 most relevant advisors for a fast, reversible call. Skip the
  guest gate.
- **Skip:** trivial/mechanical work. Don't convene the board to rename a variable.

## Chairman discipline

- Give advisors **real facts**, not a sanitized pitch — they can't see your context, only your
  brief. Paste the numbers, the constraints, the failure modes.
- Reward the dissent you didn't want to hear. The counsel earns its cost only when it changes
  a decision you'd otherwise have made wrong.
- A guest is only worth a chair if their mandate is *sharp* — a named figure with a real,
  specific lens on this decision, not "be bold." Hold guests to the PERSONAS.md quality bar.
- Record the decision + the override rationale where the work lives (ADR, design doc, memory),
  so the reasoning survives the session.

## Sharing this skill

This skill is fully self-contained in three files — `SKILL.md`, `PERSONAS.md`, `GUESTS.md` —
with zero external dependencies. To share it: copy the `counsel/` folder, or ship it through
the team's `claude-kit` plugin marketplace.

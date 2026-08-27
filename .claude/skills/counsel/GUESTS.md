# GUESTS — the guest gate (curating topic-specific advisors)

The standing seven ([PERSONAS.md](PERSONAS.md)) are topic-agnostic — they're
worth hearing on any decision. But most real decisions have a *domain* — brand, fundraising,
supply chain, a legal call, a specific market — where a named expert would say something the
seven can't. This gate invites those guests **before** the board convenes.

Guests are **additive.** They join the standing seven; they never replace them.

## The interview (run it like grill-me — one question at a time, always with a recommendation)

You've already written the brief (Protocol step 1). Now:

### Q1 — Gate: invite guests at all?

Use `AskUserQuestion`. Ask whether to bring in topic-specific guests, and **state your
recommendation** based on the brief's domain (recommend YES when the decision has a clear
expert lens; NO for generic/internal calls the seven already cover).

> **Header:** `Guests`
> **Question:** "This decision is about *{one-line domain read}*. Want to invite topic-specific
> guest advisors beyond the standing seven?"
> **Options:**
> - `Yes — suggest guests (Recommended)` — I'll propose a few real figures whose worldview maps to this topic.
> - `No — standing seven only` — convene the board as-is.

If NO → skip to Protocol step 3 with the standing seven. Done.

### Q2 — Pick the guests

If YES, derive the domain from the brief (see palette below), then propose **2–4 real, named
figures** — each with a one-line "why this person, for this decision" hook. Use `AskUserQuestion`
with `multiSelect: true` so the Chairman can take several. The built-in **"Other"** option is
the free-text lane — the Chairman can name anyone you didn't list (living, dead, or fictional).

> **Header:** `Guest chairs`
> **Question:** "Which guest advisor(s) should join the board for this decision? (pick any number)"
> **multiSelect:** `true`
> **Options:** 2–4 figures, each `label` = the name, each `description` = the one-line mandate hook.

Put your single strongest suggestion first and tag it `(Recommended)`.

### Build each chosen guest's mandate

For every guest the Chairman selected (including any typed into "Other"), write a mandate that
meets the **PERSONAS.md quality bar** — crisp, specific, adversarial, in that person's actual
voice and worldview. The 2-line recipe:

1. **Line 1 — the lens:** who they are and the *specific* thing they see that the seven miss
   ("You are {name}. You judge {decision} through {their hard-won principle}.").
2. **Line 2 — the mandate:** the sharp question only they would press, plus a "don't be polite"
   instruction so they dissent freely. End by reminding them they answer to the Chairman under
   the standard output contract.

A generic "you are {famous person}, be visionary" chair cheapens the board — don't ship one.
If you can't write a sharp mandate for a name, that name isn't a real guest.

Then convene **all** advisors (seven + guests) in the single parallel batch (Protocol step 3).

## Domain → candidate palette (a starting point, not a cage)

Read the brief, name the domain, then tailor. These are *prompts for your judgment* — always
prefer a figure whose worldview genuinely bites on *this* specific call over a default.

| If the decision is about… | Consider guests like… |
|---|---|
| **Brand / design / taste** | Paul Rand, Dieter Rams, Virgil Abloh, Stanley Hainsworth, a category-defining founder |
| **Spirits / CPG / retail** | a beverage-category buyer, a master distiller, Rob McCarthy (trade), a chain-retail merchandiser |
| **Fundraising / finance / unit economics** | Bill Gurley, Charlie Munger, a skeptical CFO, a category VC |
| **Go-to-market / sales / distribution** | a distributor GM, April Dunford (positioning), a field-sales leader |
| **Product / UX / engineering** | Jeff Bezos (working-backwards), a staff engineer, a security adversary, Julie Zhuo |
| **Org / people / hard calls** | Andy Grove, Patty McCord, a wartime operator (beyond Horowitz, who's standing) |
| **Legal / regulatory / compliance** | a beverage-control regulator, an IP litigator, a compliance officer |
| **Negotiation / partnerships** | Chris Voss, a seasoned dealmaker, the counterparty's own lawyer |
| **Marketing / growth / virality** | a growth lead, a culture/meme strategist, a PR crisis veteran |

For Siempre-flavored decisions, a *real named counterparty* (a specific distributor principal, a
specific buyer) often out-teaches a celebrity — they argue the actual room you're walking into.

## Guardrails

- **Cap the room.** 2–3 guests is plenty; past ~12 total chairs the synthesis blurs. More voices
  ≠ better counsel.
- **Independence holds for guests.** They run in the same parallel batch, never see each other's
  or the seven's answers, and return the same output contract.
- **The Chairman still decides.** A guest is an advisor, not a vote. A celebrated name is not a
  trump card — weigh the *argument*, not the letterhead.

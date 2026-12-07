# Ontuit

**An AI CRM for the hour before a customer meeting and the hour after it.**

Built as a design task for TenE8 — Zeck, IIT Delhi, December 2026.

Live: **https://zeckoth.github.io/ontuit/**

---

## Start here

| | |
|---|---|
| **[Guided walkthrough](https://zeckoth.github.io/ontuit/guided.html)** ~8 min | The prototype with a tour over it. Every step says what you are looking at, why it is built that way, and what was rejected to get there. **Open this one first.** |
| [The prototype](https://zeckoth.github.io/ontuit/prototype.html) | The same build with no tour, to click around in. |
| [How Ontuit was designed](https://zeckoth.github.io/ontuit/process.html) | The process document: 9 sources, 33 raw pains, 5 insights, 100 ideas, 6 directions, 26 logged review decisions, 2 journey maps and a service blueprint. |
| [The deck](https://zeckoth.github.io/ontuit/deck.html) | Twenty slides, arrow keys. `N` for speaker notes, `T` for the pacing timer, `F` for fullscreen. |
| [Video script](video-script.md) · [Research notes](research/) | What is said over each slide, and the VP of Sales interview the whole thing is built on. |

## What it is

A B2B seller's CRM is a filing cabinet they are asked to feed. It pays them back
in reports they never read. Ontuit inverts that: it is a concierge that serves
the pertinent thing up, and it only asks for input at the one moment the seller
has something to say — walking out of a meeting.

It works two journeys, and they are deliberately a loop:

1. **Preparing for a meeting.** A one-pager assembled from a 14-record source
   registry where every claim opens the excerpt it came from. A decision map with
   the roster under it, rather than a "buying committee" list. Signal cards that
   lead with what the signal means for the deal and back it with the observation.
   A History panel in three lanes — your history with them, their own history
   without you, and indirect links such as alumni moves, adjacent accounts and a
   shared incumbent competitor.
2. **Logging what happened after one.** A consented recording and a genuinely
   rambling 94-second voice note, distilled into six change cards the seller
   accepts, edits or rejects — with the discards shown, not hidden — then the
   follow-ups routed and scheduled.

The loop is what closes them: the report card opens with what was carried from
the last meeting, open questions are tagged with the date they were asked, and
capture ends by telling you what your next brief will open with.

## The rules it was built on

- **Lead with the inference, back it with the fact** — but only where the
  inference is one tap from its record. An interpretation you cannot trace is
  worse than a bare fact.
- **Visualise the relationship, don't list it.** A decision map, not a roster.
- **History is never empty**; only which lane leads changes. The indirect-links
  lane is what an ontology can produce and a contact database cannot.
- **Every feature has to survive the question of what it displaces.** The CRM the
  seller already resents got that way one reasonable feature at a time. Nine
  ideas were killed on that principle alone; the process document names them.
- **The process is the deliverable too.** A solution that appears from nowhere is
  the red flag. The hundred ideas, the six directions and all twenty-six review
  decisions are logged in `process.html`, including the ones that reversed
  earlier choices.

## Running it

No build, no dependencies, no server. Every page is a self-contained HTML file —
clone and open any of them in a browser, or just use the links above.

```
index.html       landing page, routes to everything
guided.html      the prototype with the twenty-six step tour
prototype.html   the prototype, unguided
process.html     the design process (reads shots/)
deck.html        the presentation deck
video-script.md  narration for the recorded walkthrough
shots/           screenshots the process document embeds
research/        the interview notes
```

Fonts are the only external request. The demo account is fictional throughout:
Meridian Auto Forgings, an auto-components maker in Chakan, and its prospects.

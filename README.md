# Exec Comms: Be Brief, Be Brilliant, Be Gone

A Claude skill that rewrites or rehearses communication aimed at executives (asks, on-the-spot answers, status updates) using the **Be brief, Be brilliant, Be gone** framework.

## Credit

The framework comes from [**Be brief, be brilliant, be gone**](https://www.lennysnewsletter.com/p/be-brief-be-brilliant-be-gone) in Lenny's Newsletter by [Lenny Rachitsky](https://x.com/lennysan), written as a guest post by Yue Zhao. ([Lenny's post on X](https://x.com/lennysan/status/2127823603051986994))

All credit for the ideas goes to them. This repo just packages them as a skill.

## Install

**Claude Code** (as a plugin):

```
/plugin marketplace add rajavijayach/exec-comms-brief-brilliant-gone
/plugin install exec-comms-brief-brilliant-gone@exec-comms-brief-brilliant-gone
```

**Claude.ai / Claude Desktop**: download [`skills/exec-comms-brief-brilliant-gone`](skills/exec-comms-brief-brilliant-gone), zip the folder, and upload it under Settings → Capabilities → Skills.

**Manual**: copy `skills/exec-comms-brief-brilliant-gone` into `~/.claude/skills/`.

## What it does

- **Making an ask**: leads with the outcome in the exec's terms, one-line obstacle, specific ask, then the broader upside.
- **Answering on the spot**: one takeaway tied to the north star, then stop.
- **Giving an update**: What changed? Why does it matter? What do I need? About 30 seconds.
- **Rehearsal mode**: Claude plays the executive and scores your answers on Brief / Brilliant / Gone.

When you give it a draft, it returns a diagnosis, a rewrite, an optional "brilliant" add-on, a closing line, and questions to sharpen it. If the draft is already strong, it says so and makes only light edits. It never invents numbers; it leaves placeholders like `[$X revenue]` for you to fill.

It can also keep a short profile of each executive you work with (priorities, decision style, topics to avoid) in a file you name, so later drafts are tailored without re-asking.

## When it triggers

Anything aimed at a senior decision-maker (CEO, CTO, VP, director, skip-level, board): budget or approval asks, status updates, Slack or email to leadership, or prep for an exec review. You don't need to say "executive"; "make this tighter before I send it to my VP" works. It stays out of general concision or tone edits where the reader isn't a senior leader.

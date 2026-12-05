# Four-screen check

**Don't let your AI assistant say "done" before the page has been seen on a phone.**

A skill for AI coding assistants (Claude Code, OpenClaw and others that read `SKILL.md`). After the assistant builds or changes a web page, it has the page looked at on four screens and reports one finding per screen:

| # | Screen | Size |
|---|--------|------|
| 1 | Phone | 390 × 844 |
| 2 | Tablet | 768 × 1024 |
| 3 | Laptop | 1440 × 900 |
| 4 | Wide | 1728 × 1117 |

For each screen: a screenshot, and whether the page runs sideways off the screen.

## What the report looks like

```
Four-screen check for https://example.com/preview
1. Phone 390×844:   PROBLEM — the page scrolls sideways
2. Tablet 768×1024: OK — nothing cut off
3. Laptop 1440×900: OK — nothing cut off
4. Wide 1728×1117:  OK — nothing cut off
Summary: 1 problem
```

## Built to be honest

- **No run without a yes.** The check is a paid call ($0.02 per successful run, billed by Apify to your own Apify account). The assistant asks first.
- **No "done" without proof.** If the page has no public address, the report says "check not run". `NOT VIEWED` and `MISSING` are explicit states, never silently turned into `OK`.
- **No keys in files.** The assistant uses your own Apify connection and never reads, stores or prints tokens.
- **No big words.** It never claims "bug-free" or "tested on real devices". It shows how a page looks at four sizes in a browser, nothing more.

## Install

Copy `SKILL.md` into your assistant's skills folder, for example:

```
~/.claude/skills/four-screen-check/SKILL.md
```

The checker itself is the [4-Viewport Screenshot tool in the Apify Store](https://apify.com/lamaschinerie/vier-formate-screenshot). You need your own Apify account.

## Who is behind this

Made by [La Maschinerie](https://la-maschinerie.de) in Aglasterhausen, Germany. We use this rule in our own work: every page we build is checked on four screens before anyone calls it finished.

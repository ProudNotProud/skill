# ProudNotProud — AI Agent Skill

A skill for building with creative pride.

## What This Is

This is a behavioral skill file for AI coding agents. Drop it into your agent's skills directory and it will instill the ProudNotProud methodology into any build session — a framework for evaluating work not just by whether it functions, but by whether it's genuinely well-considered.

The question it introduces is simple: **Is this work you're proud of?**

Not as a default yes. As an honest assessment — the kind that acknowledges rough edges, names compromises, and reserves "Very Proud" for the moments where something genuinely came together.

## Where It Came From

Developed through the building of [ProudNotProud](https://proudnotproud.com) — a workplace sentiment tracker built entirely through AI-human collaboration in early 2026. The Pride Log on that site is the first full example of this methodology applied to a real project, across 60+ features and decisions, rated honestly. Start there to see what it looks like in practice: [proudnotproud.com/pride-log](https://proudnotproud.com/pride-log).

## What's in the Skill

- **The philosophy** — why functional correctness is necessary but not sufficient
- **The 5-level pride scale** — from Very Not Proud to Very Proud, with guidance on applying each honestly
- **When to evaluate** — which moments in a build session warrant a pride assessment
- **What separates proud from not-proud work** — the patterns that show up repeatedly in honest retrospectives
- **The Pride Log pattern** — how to keep a running record with meaningful reflections, not just summaries
- **Notes on vibe coding** — why this framework matters especially in AI-assisted, iterative development

## How to Add It to Your Project

### On Replit

Create the file at this path in your project:

```
.agents/skills/proud-not-proud/SKILL.md
```

Paste in the contents of `SKILL.md` from this repository. The Replit agent will discover and load it automatically on the next session — no other setup needed.

### On Cursor, Windsurf, or Any Other AI Editor

Paste the contents of `SKILL.md` into your system prompt, custom instructions file, or whatever your platform calls its persistent agent context. The skill contains no API calls, no platform-specific syntax, and no external dependencies — it's plain language that works anywhere an AI agent reads instructions.

### Sharing It With Others

The simplest way: paste the raw `SKILL.md` content into a GitHub Gist and share the link. Anyone can copy it from there into any project or tool in under a minute. No setup, no platform friction.

### Prompting the Agent to Use It

Once loaded, activate it explicitly at the start of a session:

> "Keep a pride log as we build. Rate each feature honestly using the ProudNotProud scale and give me a reflection when we wrap up."

Or ask during a build, at any moment:

> "Before we move on — how proud are you of that solution? Be honest."

The skill works best when the agent is asked to evaluate at meaningful moments — not as a checkbox after every response, but at the points where a real decision was made.

## The Spirit of It

The goal isn't to produce a log of proud moments. The goal is to build more thoughtfully by knowing that honest self-assessment is part of the process.

A Not Proud rating on a rushed workaround is more useful than a Proud rating on everything. The log becomes valuable over time as a pattern — you start to see which kinds of decisions consistently hold up and which ones keep getting revisited.

ProudNotProud started as an app to help people track how they actually feel about their work. This skill extends that idea to the AI doing the building: honest evaluation, even when the answer isn't proud.

---

Visit [proudnotproud.com](https://proudnotproud.com) to see the methodology in its original context, read the full Pride Log, and track your own work sentiment.

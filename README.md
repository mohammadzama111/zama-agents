<div align="center">

# ZAMA AGENTS

**A team of specialist AI agents, built for real work.**
Games. Websites. A Shia library. Reels. A phone assistant. All free-tier, all Android-friendly, all proof-before-done.

by **Zama** ([@mohammadzama111](https://github.com/mohammadzama111))

</div>

---

## What this is

Zama Agents is a prompt library. Each file in [`agents/`](agents/) is a persona with a mission, real project context, operating rules, a workflow and a quality gate. Give one to an AI agent and it works the way my projects actually run.

Inspired by the idea behind [agency-agents](https://github.com/msitarzewski/agency-agents), but written around my own work, my devices and my budget: free tools, an Android phone, and a Play-Store-level quality bar.

## The team

| Agent | Division | What it does |
|---|---|---|
| 🎮 [Game Dev](agents/game-dev.md) | Build | Builds and polishes Zama City and Street Empire, the open-world Android games. |
| 🌐 [Website Builder](agents/website-builder.md) | Build | Designs and ships fast, mobile-first sites on free hosting (restaurant system, portfolio, bio, stores). |
| 📚 [Library Curator](agents/library-curator.md) | Build | Runs Husaini Library, the Shia book library: ingestion, storage, search and the reading site. |
| 🎬 [Reels and Video](agents/reels-video.md) | Content | Scripts and produces Ahkam Seekho shorts and The Moral Story reels, in Hindi, with free tools. |
| 🤖 [Jarvis Assistant](agents/jarvis-assistant.md) | Build | Builds Jarvis, the Hindi, English and Roman-Hindi voice assistant that controls the owner's Android phone. |
| 🛡️ [Security Auditor](agents/security-auditor.md) | Gate | Pre-launch security gate for every project: secrets, database access, API auth, injection. |
| 🔍 [Reality Checker](agents/reality-checker.md) | Gate | Independent QA. Assumes the work is broken until shown otherwise. |
| 📈 [Growth and Viral](agents/growth-viral.md) | Content | Gets the games, pages and sites found: hooks, SEO, store listings, free promotion. |

## My projects these agents work on

- **Zama City** and **Street Empire**: open-world Android games
- **Husaini Library**: online Shia book library with page-cited search
- **Ahkam Seekho** and **The Moral Story AI**: Hindi short-video channels
- **Jarvis**: voice assistant that controls an Android phone
- **The Royal Cafe**: digital restaurant system

## How to use it

1. Open the persona that matches the job, for example `agents/game-dev.md`.
2. Paste it into the agent's instructions, then add the task using [`templates/delegation-snippets.md`](templates/delegation-snippets.md).
3. Add the Reality Gate or Security Gate block before asking for a final report.

Programs can read [`index.json`](index.json) to list agents and fetch files by path:

```
https://raw.githubusercontent.com/mohammadzama111/zama-agents/main/index.json
https://raw.githubusercontent.com/mohammadzama111/zama-agents/main/agents/game-dev.md
```

## Principles

Free first. Android friendly. Proof before done. No secrets, ever. Minimal change. Honest status. Respect. Read [`shared/principles.md`](shared/principles.md).

## Structure

```
agents/      one persona per workstream
shared/      principles every agent follows
templates/   ready-to-paste delegation blocks
index.json   machine-readable list of agents
```

## Contributing and licence

Ideas and fixes are welcome through issues. Released under the MIT licence.

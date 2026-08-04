# Agent Skills

# Scouting Solutions

A SKILL.md skill for AI coding agents, in the
[Agent Skills open standard](https://agentskills.io) format — it
works in Claude Code, Codex CLI, Cursor, Gemini CLI, Hermes Agent
and 30+ other clients that read SKILL.md.

Stops the agent from building something that already exists.

The problem it solves: ask an agent to transcribe YouTube videos
and it hands you yt-dlp, which gets blocked on server requests —
not the transcript API that solves it in one call. Ask for a
memory layer and you get the most-blogged option, not the best
fit. Every bad answer costs days downstream.

What it does:

- searches the whole system before the parts, because the
  expensive miss is rebuilding a product that already exists
- uses several surfaces — GitHub, web, Reddit, X — since each
  misses what the others catch
- two phases in order: scan dozens on cheap signals, shortlist
  3-5, and only then read source
- verifies the shortlist in the code, because READMEs are
  marketing
- reports failures out loud instead of passing a thin scan off as
  a thorough one

## Install

Cross-agent, via [vercel-labs/skills](https://github.com/vercel-labs/skills):

```bash
npx skills add klima-tm/agent-skills
```

Or clone and symlink:

```bash
git clone https://github.com/klima-tm/agent-skills.git
ln -s "$PWD/agent-skills/scouting-solutions" ~/.claude/skills/scouting-solutions
```

Paths differ per agent — Codex uses `~/.codex/skills`, Cursor
uses `.cursor/skills/`.

## Status

`scouting-solutions` currently leans on GitHub search. Reddit, X
and Exa coverage is next.

## License

MIT
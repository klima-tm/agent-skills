---
name: scouting-solutions
description: "Use before selecting or materially changing architecture, tools, libraries, services, protocols, or build-vs-buy decisions. Do not trigger for implementation within an already documented architecture, routine integration using the selected stack, debugging, testing, refactoring, or UI changes. A request containing “build,” “add,” or “implement” is not by itself sufficient reason to scout."
---

# Scouting Solutions

Before building something, check whether it exists — and whether what exists is actually among the best options for this particular need, not just something that could work.

## Before scouting

Before scouting, inspect the project’s existing decisions. If the task can be completed using the documented stack without adding or replacing an external dependency, runtime, storage system, protocol, or major architectural boundary, skip scouting. Reopen research only when the existing approach fails a fundamental requirement, a new requirement crosses its boundaries, the decision may be obsolete, or the user explicitly asks for research.

## Search wide before searching narrow

The expensive miss isn't a missing library, it's building a system that already exists because the architecture got decomposed before anything was searched. Ask "does this whole system already exist?" before asking about parts. Once a problem is split into components, whole products stop being findable.

Design conversations count. That's the moment to search, not after the schema is drawn.

## Four surfaces, all of them

These four are the baseline, not the boundary. If other sources fit the task better — Hacker News, Discord communities, package registries, vendor changelogs, academic search, anything else — use them freely. Each surface indexes something the others miss:

- **GitHub** — ranks by code that exists, surfaces tools nobody may have blogged about
- **Web** — ranks by popularity, so the most-written-about option wins even when it fits badly; good for paid services and docs
- **Reddit** — operator experience: what broke in production, what people switched away from. `site:reddit.com`, read comments
- **X** — new tools appear here weeks before articles. X blocks crawlers, so coverage is patchy; if there's no proper tool for it, say so rather than implying it was covered

Cross-check serious candidates across at least GitHub and the web — does repo activity match the marketing.

## Two phases

**Phase 1 — scan wide, then shortlist. No code reading.**

Start broad: pull dozens of candidates across the surfaces, not a handful. At this stage the point is coverage, not judgement — a category looks thin only because the net was small.

Then filter that pile on cheap signals: README claims, stars, forks, last commit, release cadence, issues, feature fit against what is actually needed, licence, what Reddit and X say, general presence and popularity on the social networks (X, Reddit, others), and on the web, reviews on different platforms.A

Narrow to 3-5 real candidates and compare them side by side. If fewer than three survive, that usually means the initial scan was too narrow — widen it before concluding the category is thin.

Reading the actual source code too early uses up your limited attention/context and makes you focus on a few candidates before you have searched broadly enough.

**Phase 2 — verify the shortlist in code.** Now open the repos. READMEs are marketing: features can be aspirational, outdated, or stubs. Worth checking: does the claimed thing exist in the source, how it's implemented, and whether that holds at our scale, real commit history versus dependency bumps, long-open issues, what integration would actually take.

## gh commands

Examples, not a closed set — use any syntax, flags or tools that serve better, including ones not here.

```bash
gh search code "<query>" --filename SKILL.md
gh search code "<query>" --filename ".mcp.json"
gh search code "<query>" --extension md --language python
gh search code "<query>" --match path --owner <org>
gh search code "<query>" --json path,repository,url

gh search repos "<query>" --sort stars
gh search repos "<query>" --sort updated
gh search repos "<query>" --match readme --match name
gh search repos "<query>" --topic mcp --stars ">100"
gh search repos "awesome <domain>" --sort stars
gh search repos "self-hosted <domain>" --sort stars

gh search issues "<query>" --sort reactions
gh search issues "<query>" --repo <owner/repo>
gh search issues "<query>" --state closed
```

Default limit 30, change with `--limit`.

Notes:

- Sort by stars and by updated. A 5k-star repo untouched for two years is a trap.
- Search issues too — new tools sit in awesome-list submission issues for months before being merged, and closed issues often name the replacement.
- Exclusions need `-`, otherwise the shell eats the minus and the query silently searches for the wrong thing: `gh search code -- "<query> -filename:test.js"`
- `gh search code` runs on the legacy engine and ignores regex — a regex query returns empty results rather than an error, so it looks like nothing exists. Use `w` to open the query in a browser where regex works.

Registries worth a direct look: anthropics/skills, ComposioHQ/awesome-claude-skills, hesreallyhim/awesome-claude-code, awesomeclaude.ai, `npx skills search "<query>"`. (registries move — verify these still exist before relying on them)

## Searching GitHub

Clients: `gh` CLI, the official MCP server (github/github-mcp-server), direct REST calls, GraphQL, or web search with site:github.com. All free, all fine

Wide scanning can hit rate limits. Clients authenticating as the same user share one quota, and unauthenticated requests are counted per IP, so switching client may not help. Web search sits outside GitHub's quota entirely and is the reliable fallback. Search current limits in the docs, if you need them: docs.github.com

### When something fails

Then try the other clients one at a time — the problem may be that one path rather than GitHub, and GraphQL is metered separately from REST, so it may still work when REST doesn't. A couple of probe requests each is enough. If they all come back limited, stop, switch to web search, and say what wasn't covered. GitHub warns that hammering a rate-limited endpoint can get an integration banned.

Tell me immediately: which client, what error, and whether it looks like a quota, a dead token, permissions, or something else. Don't return thin results as if the search was thorough.

Syntax drifts between versions — if a command errors, check
cli.github.com/manual rather than guessing variants.

## Output

Report what was searched, the shortlist with the comparison, what was verified in code versus taken on trust, what was rejected and why, then a recommendation. If custom code really is the answer, show which options were considered and where each fell short.
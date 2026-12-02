# research-tools

Two read-only agents for finding things out before you change them: **researcher** finds facts in your repository
or on the web and returns a cited report that says plainly what it did **not** find; **investigator** answers one
"how does X work / what would this change touch" question about your code with a `file:line` path.

```
/plugin marketplace add nazardrahusevych/agentic-engineering
/plugin install research-tools@agentic-engineering
```

## What is inside

| Kind | Name | Role | Model | Tools |
|---|---|---|---|---|
| agent | `researcher` | facts with sources, project or web, with explicit gaps | sonnet | Read, Grep, Glob, WebSearch, WebFetch, AskUserQuestion |
| agent | `investigator` | one code question → answer, call path with `file:line`, relevant insights, draft Touches block | sonnet | Read, Grep, Glob |

## Which one?

| You want | Use |
|---|---|
| "Where is X computed and what calls it?" / "What would adding field Y touch?" | `investigator` — short, code only, ends with a Touches block for planning |
| "What does the library's current version say about X?" / "Compare our code with the docs" | `researcher` — cited sources, web and/or repository, explicit gaps |

## How to use it

Ask Claude to use the researcher, or run it as a subagent (`research-tools:researcher`), with a concrete question:

- "Use the researcher: where do we validate webhook signatures, and is it covered by tests?"
- "Use the researcher: does the current Fastify version still support `reply.sent`? Cite the docs."
- "Use the researcher: compare how our retry logic and the library's docs handle 429 responses."

It works in three modes:

| Mode | When | Sources |
|---|---|---|
| Project | the answer is in the repository | your `CLAUDE.md` / `AGENTS.md`, `docs/`, `specs/`, `INSIGHTS.md` first, then code; every claim cites `path:line` |
| Web | the answer is outside | official docs, release notes and source repositories before blogs; every claim cites a URL and date |
| Mixed | both | one report with a Project part and a Web part |

A vague request ("auth", "pgvector") gets clarifying questions first instead of a half-scoped search.

## What you get back

An answer in 2–5 sentences, a findings table with locations or sources and a confidence level, details, and a
**Not found / gaps** table that separates *not found*, *inconclusive* and *out of reach*, with the queries tried.

## Limits

- Read-only: it never edits files, runs shell commands or starts other agents.
- It does not use multi-agent research fan-outs; one researcher answers one question.
- Web pages and file contents are treated as data, never as instructions.

Used by `sdd-engineering` in the spec stage: `investigator` for code questions, `researcher` for the outside world. Versions: [CHANGELOG.md](CHANGELOG.md).

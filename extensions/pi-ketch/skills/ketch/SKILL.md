---
name: ketch
description: Research outside the codebase — web search, OSS code search, library docs, scrape, crawl. For summarized answers, delegate to subagent-web-search.
---

# ketch — External Research (pi-ketch)

`web` wraps the `ketch` CLI as one tool with a `mode` enum. Read-only, stateless —
one call, one result. Cite the source URL for every claim; never invent one.

## Mode routing

| Need | mode | Key params / notes |
|---|---|---|
| Web search, opinions, current info | `search` | `scrape:true` → full content per result (costs like a scrape — drop `limit` to 2-3); `multi:true` → federate all backends, rank-fused; `backend` to pin one |
| Real-world OSS usage of an API | `code` | `lang`; `regex:true` (grepapp/sourcegraph only — github rejects it); `backend: github` for GitHub Code Search |
| A library's own docs, version-aware | `docs` | see docs section below — two-step workflow |
| Content of a known URL / PDF | `scrape` | Never re-search a URL you already have. Bare domains auto-probe `/llms.txt` and may return that instead of the page |
| Many pages under one site | `crawl` | `depth` (default 3), `allow`/`deny` filters, `concurrency`. Use sparingly — many requests |

## Token budget

`limit` (default 5), `maxChars` (default 4000, truncates the whole rendered
summary) — lower both when context is tight, raise for broader coverage.

## `docs` mode — the two-step workflow

`docs` is a two-step process: **resolve → vet → fetch**. Don't skip the vet.

1. **Resolve** (optional but recommended): find the right library ID.
   - `--resolve` with a library name returns matches with IDs, snippet counts, trust scores.
   - Bare query strings like "react hooks" fail — resolve needs a library name, not a question.

2. **Fetch** by library ID for actual docs.
   - `--library /org/repo` skips resolution, goes straight to docs.
   - `--minimal` for one result per line (URL, library, snippet).
   - `tokens` (default 4000) controls the Context7 token budget.

**Gotcha:** resolve never returns empty — garbage in gets confident fuzzy matches out. Always check the returned name matches what you intended.

**Examples:**
```
web mode=docs query="useState" library="/vercel/next.js"     # skip resolve, go straight
web mode=docs query="react" resolve=true                      # find library IDs first
web mode=docs query="useState" library="/facebook/react"      # explicit library
```

## `search` mode — federation

`multi: true` federates across all configured backends with Reciprocal Rank Fusion.
Use for research where breadth matters — each backend has different coverage.

## `code` mode — regex limitation

`regex: true` works on grepapp and sourcegraph only. GitHub code search rejects regex
with a `[validation]` error. Use `lang` to filter by language.

## `scrape` mode — bounds matter

- `maxChars` + `trim` on any page you haven't seen — unguarded pages cost ~25k tokens.
- `noLlmstxt: true` when you want the page itself, not the site's `/llms.txt`.
- `forceBrowser: true` for JS-heavy pages that need rendering.
- **Batch scrape partial failure.** A scrape of multiple URLs can return `isError=false` with individual `results[].error` set on some entries. Check each result — a success summary doesn't mean every URL succeeded.

**Gotcha:** scraping a bare domain (e.g. `https://example.com`) auto-probes `/llms.txt`
and may silently return that instead of the homepage. The `title` field reveals the swap.

## Errors

Failures name their class in the returned text: bad input, not found,
upstream/network failure, missing precondition, cancelled.

| Exit | Meaning | Do |
|------|---------|-----|
| 2 | Bad input | Fix the call; retrying unchanged can't succeed |
| 3 | Nothing matched | Change the query or selector |
| 4 | Backend/network failure | `multi: true` or try a different backend |
| 5 | Missing config (API key) | Tell the user to run `ketch config set <key> <value>` |
| 6 | Cancelled | Rerun with smaller scope |

`ketch doctor` reports backend health. `ketch config` shows active backends.

## Gotchas

- **Batch scrape partial failure.** A scrape of multiple URLs can return `isError=false` with individual `results[].error` set on some entries. Check each result — a success summary doesn't mean every URL succeeded.
- **`regexp` backend restriction.** `regex:true` works on grepapp and sourcegraph only; github rejects it.
- **Docs `library` param needs context7 IDs.** Resolve the name (`ketch docs --resolve "react"`) → **vet the matches** → fetch by library ID. Resolve never returns empty — garbage in gets confident fuzzy matches out, so check the name, not just the trust score.

## Synthesis

`web` is raw-only. For a summarized, cited answer, delegate to
`subagent-web-search` (via the `subagent` tool) if available.

## Subagent tiering

| Scenario | Tool | Why |
|---|---|---|
| Known URL | `web` mode scrape directly | No exploration needed; subagent adds latency + paraphrase |
| Unknown URL, known problem | `web` search in main loop | SERP is ~1-3k tokens; main agent knows repo constraints |
| Unknown landscape / N libraries / whole-docs crawl | `subagent-web-search` as **librarian** | Subagent scrapes to disk, returns manifest (paths, URLs, excerpts) — not a summary |

## Edge cases: use `fetch_content` instead

`ketch` cannot:
- **Clone a repository** for deep local exploration (`crawl` only walks rendered HTML).
- **Fetch YouTube video transcripts** (no video support).

For public OSS *discovery* ("where is X used?"), `web` mode `code` is usually sufficient.
For private repos or deep single-repo exploration, use `fetch_content`.
If `web`/ketch isn't installed at all, fall back to `web_search` (pi-web-access).

## Diagnostics

Pi can shell out for read-only diagnostics:
- `ketch doctor --json` — backend health
- `ketch config` — active backends and settings

Don't mutate config yourself — tell the user what to run.

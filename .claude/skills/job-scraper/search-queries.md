# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`; Danish demos and any skill you add with `/add-portal` are included the same way. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** write every query category in every language listed in your CLAUDE.md Languages table (typically 1-2, sometimes more). A posting requiring a language you have *not* declared, as a job condition, is excluded before scoring; a posting requiring a *higher level* than you declared in a language you *do* work in is flagged for your own judgment, not excluded — see `04-job-evaluation.md`'s Language Gate, the single source of truth for this rule. Translate each category's keywords rather than machine-translating word-for-word (e.g. "Frontend Developer" -> "Desarrollador Frontend", not a literal word-for-word translation) if you work in more than one language.

## Search Sites

The candidate is in La Habana, Cuba and only accepts **100% remote** work (full-time, part-time or freelance, ~30 h/week). Search remote listings worldwide; there is no commute radius.

Primary (installed CLIs):
- **linkedin-search** CLI - run with `--remote remote` and locations such as `"Latin America"`, `"Spain"`, `"European Union"`, `"Worldwide"`; also covered by `site:linkedin.com/jobs`
- **freehire-search** CLI - country-agnostic

Secondary (WebSearch fallback, remote-friendly boards):
- **getonbrd.com** - LATAM tech jobs, many remote
- **remoteok.com**, **weworkremotely.com** - remote-only boards (check location restrictions)
- **workana.com** - LATAM freelance marketplace
- Company career pages via `site:` searches

## Query Categories

Write each category in **English and Spanish** (the candidate's Languages table: Spanish native, English B1). Always add a remote term (`remote` / `remoto`). Prefer postings that say junior, trainee, intern or 0-2 years.

### Priority 1: Junior Python backend development (FastAPI)

The strongest and most desired direction.

```
site:linkedin.com/jobs "junior backend developer" python remote
site:linkedin.com/jobs "FastAPI" developer junior remote
site:linkedin.com/jobs "desarrollador backend junior" python remoto
site:getonbrd.com python backend junior remoto
site:getonbrd.com FastAPI
"junior python developer" remote LATAM
"backend trainee" OR "backend intern" python remote
```

CLI examples:
```
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "Latin America" --query "junior python backend" --remote remote --jobage 14
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "Spain" --query "desarrollador python junior" --remote remote --jobage 14
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "Worldwide" --query "FastAPI developer" --remote remote --jobage 14
```

### Priority 2: APIs, databases and Python freelance work

Backend work by function: API development, PostgreSQL/SQLAlchemy, freelance API projects.

```
site:linkedin.com/jobs "python developer" PostgreSQL junior remote
site:workana.com FastAPI OR "API REST" python
site:getonbrd.com "desarrollador python" remoto
"freelance" "FastAPI" developer remote
"desarrollador python" "medio tiempo" OR "part-time" remoto
```

### Priority 3: Adjacent roles - junior AI/LLM integration and Python QA / test automation

Adjacent roles the profile supports: AI-assisted development (Claude Code, agents, MCP) and testing discipline (pytest).

```
site:linkedin.com/jobs "junior AI engineer" python remote
site:linkedin.com/jobs "LLM" "python" junior developer remote
"AI integration" OR "LLM integration" junior python remote
site:linkedin.com/jobs "QA automation" python pytest junior remote
"test automation" pytest junior remoto
```

### Priority 4: Broader junior software roles

Wider net. Skip results that are frontend-focused, technical support, or night shift.

```
site:linkedin.com/jobs "junior software engineer" python remote
site:linkedin.com/jobs "desarrollador de software junior" remoto
site:getonbrd.com junior developer remoto
```

## Location Filter

No commute: the candidate works from La Habana, Cuba, remote only. For each result check:
- **Ideal:** remote worldwide / anywhere, remote LATAM, remote Spanish-speaking teams
- **Acceptable:** remote in a region that explicitly includes Cuba or "all countries"
- **Borderline (flag):** US-based employer or US payroll/contractor platform (US sanctions on Cuba may block payment), unspecified remote region, fixed timezone far from Cuba (UTC-5/-4)
- **Exclude:** on-site or hybrid; remote restricted to a country/region that excludes Cuba; relocation required; night shifts; frontend-only or technical-support roles; pay below 150 USD/month

## Language Filter

Your working languages and levels are in CLAUDE.md's Languages table. When filtering scraped results, apply `04-job-evaluation.md`'s Language Gate: a posting requiring a language you haven't declared at all is excluded; a posting requiring a higher level than you declared in a language you do work in is not excluded, flag it clearly instead (see `job-scraper/SKILL.md`'s Step 3 "Quick Fit Assessment" for how the flag surfaces in `/scrape` output). Postings simply *written* in a language you don't work in, that don't require it on the job, are fine.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries

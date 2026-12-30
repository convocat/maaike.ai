# Maai & AI - Digital Garden

Personal digital garden for Maaike, deployed at **maaike.ai**. Built with Astro 5, static output, GitHub Pages.

## Where everything else lives

The map of all of Maaike's work is `convocat/convocat-ops`, `README.md`. Rules for voice, visuals and conversation design: `convocat/convocat-design-system`. Global to-do list: the Google Sheet "Backlog" (skill `global-backlog`); this repo's own items stay in `.claude/backlog.md`.

## Quick start

```
npm install
bash scripts/install-hooks.sh   # install pre-commit validation hook (once per device)
npm run dev        # → localhost:4321
npm run build      # → dist/
```

Dev server config lives in `.claude/launch.json` (name: "digital-garden", port 4321).

**Pre-commit hook** runs `npm run validate` before every commit and blocks on errors. Install it once per device with `bash scripts/install-hooks.sh`. The `.git/hooks/` folder is not committed so this must be run after every fresh clone.

## Architecture

Astro static site with 8 content collections, wiki-style cross-linking, and dual light/dark theme.

### Content collections (src/content/)

| Collection | Slug | Extra fields |
|---|---|---|
| Articles | `articles` | `pruning` (optional) |
| Field Notes | `field-notes` | - |
| Seeds | `seeds` | - |
| Weblinks | `weblinks` | `url` (required) |
| Videos | `videos` | `url` (required) |
| Library | `library` | `author`, `cover`, `status` (reading/read/to-read) |
| Experiments | `experiments` | - |
| Jottings | `jottings` | `type` (note/quote/event/link/post), `source` (optional), `page` (optional), `url` (optional) |

All collections share: `title`, `date`, `updated`, `maturity` (draft/developing/solid/complete), `tags[]`, `description`, `draft`, `ai`, `hub` (optional boolean), `develops` (optional slug string).

Content files are Markdown with YAML frontmatter. Draft items (`draft: true`) are filtered out at build time.

### Maturity system

4 stages visualized with plant emojis: 🌱 draft → 🌿 developing → 🪴 solid → 🌳 complete. Shown as an interactive track in PostLayout.

### Wiki links

`[[Page Title]]` syntax links across all collections. Configured in `astro.config.mjs` with remark-wiki-link. Hover previews show title + description (WikiLinkPreview component). Backlinks are computed and shown in post footers.

### Layouts

- **BaseLayout** → global CSS, ViewTransitions, dark mode persistence (`data-theme` on `<html>`)
- **PageLayout** → BaseLayout + Header + SketchyFilter + Footer + container
- **PostLayout** → PageLayout + post header (tags, collection label, title, maturity track) + prose content + backlinks

### Key directories

```
src/components/    Astro components
src/content/       Markdown content per collection
src/data/          settings.json (site titles, descriptions)
src/layouts/       BaseLayout, PageLayout, PostLayout
src/pages/         Route files ([...slug].astro per collection)
src/styles/        tokens.css (design tokens), global.css, fonts.css, utilities.css
src/utils/         collections.ts, backlinks.ts
```

### TAO enrichment: data architecture

Posts are semantically enriched via a three-pass TAO (Thematic-Objects-Associations) process, run by `/auto-tag`. Enrichment data lives in **two places simultaneously** — this is intentional, not a bug:

| Field | Frontmatter | Central JSON file | Purpose |
|---|---|---|---|
| `tags` | ✅ required | — | Astro collection filtering, tag pages |
| `themes` | ✅ required | `src/data/themes.json` | Post-level rendering (Mycelium section) + themes index |
| `triples` | ✅ required | `src/data/triples.json` (associations) | Post-level rendering (Mycelium section) + knowledge graph |
| topics/entities | — | `src/data/taxonomy.json` + `triples.json` (topics) | Topics index, graph pages |

**Why the duplication:** `PostLayout.astro` reads `themes` and `triples` from frontmatter to render the "Mycelium" collapsible section on every post. The central JSON files serve a different purpose: they power the cross-cutting topics index (`/topics/`), the knowledge graph (`/graph`), and the sources page. Neither can substitute for the other.

**Rule for any apply/write step:** always write to **both** frontmatter and the relevant JSON file. Writing to only one leaves the site in an inconsistent state.

**Untagged posts** (missing `triples: []` or no triples field) have no Mycelium section and are excluded from the knowledge graph. To see live coverage, count distinct `source` values in `src/data/triples.json`'s `associations` array against the file count in each `src/content/<collection>/`. Library and videos are mostly catalog stubs and intentionally stay sparse.

## Design system

### Colors (src/styles/tokens.css)

- **Primary accent: `#3E5638` (deep moss-green)** light, `#94B582` (pale moss) dark. Used for links, primary buttons, structural accents.
- Secondary accent: `#9C7A3E` (warm bronze) light, `#D6B07A` (bronze light) dark. Used for collection labels and secondary callouts.
- Maturity-complete: `#A04A2C` (terracotta) light, `#D88A6A` (terracotta light) dark. The "🌳 tree" stage, kept distinct from the primary accent so "ripe" reads as a separate signal.
- Background: pure white (`#FFFFFF`) / dark (`#111111`). The stream/home page intentionally has its own cream `#F5F4F0` set locally on `.site-header` and `.home-hero`.
- The previous hot-pink palette (`#D6006C` / `#FF4DA6`) was retired in May 2026 in favour of earth tones. Don't reintroduce it.

### Typography

- Headings: Lora (serif), self-hosted variable font
- Body: Roboto (sans-serif), self-hosted variable font
- Code: JetBrains Mono

### Collection icons

Hand-drawn SVG icons per collection with earthy pastel stroke colors and a feTurbulence wobble filter (`SketchyFilter.astro`). Managed in `CollectionIcon.astro`. Each icon has light and dark mode stroke variants. Icons appear in:
- Homepage section headings
- Collection index page headings
- Post detail headers (as collection label)

Icon stroke palette (light, WCAG AA ≥3:1): articles=#7A5A48, field-notes=#4A7A50, seeds=#A07030, weblinks=#7A6048, videos=#6E4E68, library=#5A4E44, experiments=#3A7080, jottings=#4A5A7A. Dark mode: articles=#D4A88E, field-notes=#8ECF94, seeds=#E8C07A, weblinks=#D4B89E, videos=#C9A8C4, library=#BDB0A6, experiments=#7ECCD6, jottings=#9AAED4.

### AI transparency indicator

Optional `ai` frontmatter field on any content. Renders a styled aside box above the post content (in PostLayout). Four levels:
- `100% Maai`: fully written by Maaike, no AI
- `assisted`: her ideas/structure, AI helped refine
- `co-created`: written by AI based on her ideas and direction
- `generated`: fully AI-generated, reviewed by her
- No field: no box shown

### Spacing tokens

`--space-xs` (0.25rem) through `--space-3xl` (4rem). Max width: 65rem, content width: 42rem.

## Deployment

- Push to `main` triggers GitHub Actions → builds → deploys to GitHub Pages
- `publish.bat` is a convenience script for local git-add-commit-push
- GitHub workflow `share-link.yml` allows quick weblink creation via manual dispatch

## Git workflow

Everything goes directly to `main`. No branches. The Claude Code session itself is the editorial moment: Maaike reviews content before it's written to a file, and reviews the diff before it's committed.

### Exception: large experimental changes

For changes that shouldn't go near production until they're ready (redesigns, structural refactors), use a **git worktree** instead of a branch switch. This creates a second independent folder on disk so edits never bleed into main:

```bash
# Set up
git worktree add ../Digital-Garden-redesign redesign/my-feature

# Work in the worktree folder in a separate Claude session
# When done, merge and clean up:
git worktree remove ../Digital-Garden-redesign
```

Key rule: **never switch branches in the working directory without committing first** — uncommitted changes follow you across branch switches and will end up on the wrong branch.

### Content flow

| Content type | LinkedIn on publish |
|---|---|
| Articles | ✅ new only |
| Jottings | ✅ new only |
| Field notes, seeds, weblinks, projects | ❌ |

### Detecting new vs updated posts

GitHub Actions uses `git diff` to check file status. `A` (added) = new post, triggers LinkedIn. `M` (modified) = update, skips LinkedIn.

## Projects page rule

The Projects page (`/projects`) shows **only project hub posts** — the single post that defines what a project is. It filters by `hub: true` in frontmatter.

### Typed relations: `hub` and `develops`

The garden uses two frontmatter fields to express project structure:

- **`hub: true`** — marks a post as a project hub. It appears on the Projects page. Hub posts show a "Project files" sidebar listing all posts that link back to them via backlinks.
- **`develops: <slug>`** — marks a post as a file that belongs to a hub. The sidebar on that post shows a "Part of" link to the hub. A post can have both `hub: true` and `develops: <slug>` (a sub-project that is itself a hub within a larger project).

Example:
- `field-notes/book-recommender.md` → `hub: true` → appears on Projects page ✓
- `experiments/book-recommender-scoring-algorithm.md` → `develops: book-recommender` → shows "Part of: Book recommender" in sidebar ✓

**Never use the `project` tag to mark hubs or project files.** Use `hub: true` and `develops` instead. The `project` tag is no longer used for project structure.

## Adding content

```
npm run new    # interactive content creation script
```

Or create a `.md` file directly in the appropriate `src/content/<collection>/` folder with the required frontmatter.

## Experimental tools

### Karpathy wiki (`tools/karpathy-wiki/`)

An LLM-maintained knowledge base compiled from Maaike's garden content, following Andrej Karpathy's LLM-knowledge-base pattern: raw sources are ingested and compiled into structured markdown pages by an LLM. Experiment: applying this approach to Maaike's own published writing to see what it surfaces.

```
tools/karpathy-wiki/
  wiki/         Compiled pages: concepts/, people/, entities/, index.md, _log.md
  raw/          Source extracts used to compile the wiki
  tools/        serve.py — viewer + /api/ask (Q&A) + /api/apply (proposal review)
  .env          ANTHROPIC_API_KEY for /api/ask
```

Run: `python tools/karpathy-wiki/tools/serve.py` → http://localhost:8780. Requires `.env` with `ANTHROPIC_API_KEY`. See `tools/karpathy-wiki/README.md` for the wiki schema and ingest workflow.

## Interaction examples

See `archive/maaike.ai/claude-notes/interaction-examples.md` in the private repo `convocat/convocat-ops` for a running log of great and meh exchanges. Use these as reference for tone, approach, and judgment.

When the thread nudge fires and Maaike responds with feedback about how the interaction felt, log it there immediately (never in this repo, which is public): date, topic, her words, and whether it was a great or meh exchange. Do not ask for clarification — just log what she said.

## Library integrity — non-negotiable rules

**NEVER generate, hallucinate, or invent factual fields for library entries.** This caused a serious incident: a Claude session invented Hans van Dam (Maaike's direct competitor) as the author of a non-existent book during a Notion import. The root cause was filling in missing data instead of leaving it empty.

Rules that must be followed without exception:
- **Author:** only use data from Notion, Open Library API, or explicit Maaike input. If the source has no author, write `author: "Unknown"`. Never generate a plausible-sounding name.
- **Title:** only use the exact title from the source. Never rewrite, infer, or combine titles.
- **Description:** if writing a description, label it `ai: assisted` — but never invent factual claims about a book's content you have not read.
- **During Notion imports:** a Notion page title is not a book title. Check that the entry has an Author field populated before treating it as a book.
- **Verification:** before writing any new library entry, check Open Library (openlibrary.org) to confirm the book and author exist. If the book cannot be verified, stop and ask Maaike.
- **When in doubt, leave it out.** An empty field is always better than a hallucinated one.

## Preferences

- **Commit author**: No Co-Authored-By line. Maaike is the sole author.
- Icons should feel hand-drawn and organic, not polished or geometric
- The site aesthetic is warm and personal, not corporate
- Maaike works in Dutch and English; site content is English
- **Never use em-dashes** (—) anywhere: articles, descriptions, summaries, UI copy, prompts, generated content. Use colons, commas, or periods instead. This applies to all Claude output, including API-generated text written to files.
- **Sentence case for titles**. Only capitalize the first word (and proper nouns/acronyms)
- **AI language rules**: Refer to yourself as "Claude", not "AI" or "I". Never use "write" for Claude's output, use "generate". Only Maaike writes. Claude generates.
- **ALWAYS let Maaike review content before writing it to a file**. Show her the draft first and wait for approval. This applies to all content: seeds, articles, field notes, descriptions, blurbs, anything that will be published on the site. Never write content directly without her sign-off.

## Content workflows

Use these skills for all content work:

| Task | Skill |
|------|-------|
| Write a new article or jotting | `/new-post` |
| Write a field note or seed | `/new-post` |
| Add a book | `/new-book` |
| Start a new project | `/new-project` |
| Add a file to a project | `/new-project-file` |
| Complete a project + generate report | `/complete-project` |
| Publish a post (validate + OG + deploy) | `/publish` |
| Share to LinkedIn | `/share-linkedin` (articles + jottings only) |

**`/publish` handles all housekeeping automatically** (validate, OG images, explore map, release notes). Do not run these manually unless debugging.

**Never commit articles or jottings directly with raw git commands.** Always use `/publish`. Raw commits skip enrichment checks, OG images, and LinkedIn. If a post arrives from outside `/new-post` (e.g. written in Typora and moved manually), run `/auto-tag` before `/publish`.

**Cross-session enrichment check.** When resuming a session and reading a handover, check any recently published articles for missing `triples`. If `triples: []`, the post was never auto-tagged — run `/auto-tag` before doing anything else.

**Inbox check.** At the start of every session (including `/backlog`), check `src/content/_inbox/` for `.md` and `.txt` files. The inbox contains a persistent running note with date-stamped entries (e.g. `2026-04-05:`). Read the entries, surface any that haven't been processed yet, and offer to turn them into posts or backlog items. Never delete the inbox file — it is permanent.

## Langfuse integration

The garden chatbot (`/api/ask` and `/api/chat`) is wired to Langfuse for trace analysis and prompt management. Code lives in [tools/karpathy-wiki/tools/langfuse_integration.py](tools/karpathy-wiki/tools/langfuse_integration.py).

**Prompt source of truth: Langfuse.** System prompts (`ask-system-prompt-v1`, `garden-system-prompt-v0-2`, `wiki-system-prompt`) are pulled from Langfuse at runtime with a 60-second TTL cache. Edit prompts in the Langfuse UI; changes propagate live within a minute, no redeploy. The `.md` files in `tools/karpathy-wiki/SYSTEM_PROMPT.md` and `src/content/prompts/` remain only as a fallback when Langfuse is unreachable. To seed Langfuse from the repo (one-time, then on demand):

```
python tools/karpathy-wiki/tools/sync_prompts_to_langfuse.py --dry-run
python tools/karpathy-wiki/tools/sync_prompts_to_langfuse.py
```

**Env vars** (set in `tools/karpathy-wiki/.env` locally and in Vercel project settings):
- `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST` (default `https://cloud.langfuse.com`).

If env vars are missing, Langfuse silently no-ops and the bot keeps working.

**Trace shape.** One trace per HTTP request. `bot:ask` traces include a `retrieval` span (matched topics, articles, fired triples) and a `generation` span linked to the Langfuse prompt version. `bot:chat` traces include the page metadata and prompt id. `user_id` is the same hashed IP used in the stderr logs; `session_id` is minted by the frontend per page-load.

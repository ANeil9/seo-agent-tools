# Sample audit report — frinjo.me

A real audit output from this repo's own tooling, so you can see the findings
format before running anything. This is **not a mock-up**: it is the output
of an actual run, reproduced below with the exact scores and evidence that
run returned.

- **Site audited:** https://frinjo.me
- **Date:** 2026-11-30
- **Tool:** BotView `0.1.0` (`tools/botview.py`), the zero-dependency Python
  AI-visibility auditor in this repo
- **Command run:**
  `python3 tools/botview.py audit https://frinjo.me`
  (re-run with `--json` for the machine-readable version of the same output)
- **Score:** **94/100** — AI Visibility Score. The same score came back on a
  second run the same day, so it is stable, not a one-off fetch.

## Scope

This sample covers the BotView AI-visibility audit only: 12 checks on the
homepage (reachability, title/meta/canonical, H1, structured data, readable
text, `llms.txt`, AI-crawler access, sitemap). A full suite audit adds the
13 checker tools in `tools/src/` (on-page, schema, sitemap, robots.txt,
images, local SEO, backlinks, competitors, internal links, and more) and
merges everything into one SEO Health Score — see
[README.md](../README.md#how-the-agent-suite-works).

## Score breakdown

| Check | Result | Points |
|---|---|---:|
| Homepage reachable (200) | ✅ HTTP 200 | 8 / 8 |
| Title tag | ✅ "WebStore Pro \| Full Stack Web Developer" | 8 / 8 |
| Meta description | ✅ "WebStore Pro builds full stack websites & web apps with admin panel, d…" | 8 / 8 |
| Canonical URL | ✅ https://frinjo.me | 6 / 6 |
| Exactly one H1 | ❌ 2 H1 found: "I build full stack websites" | 0 / 6 |
| Structured data (JSON-LD) | ✅ Answer, ContactPoint, FAQPage, Question, WebSite | 10 / 10 |
| Readable text content | ✅ text is 6% of page weight (7874 chars an LLM can read) | 8 / 8 |
| llms.txt present & valid | ✅ found | 16 / 16 |
| llms.txt links to key pages | ✅ 151 links listed | 6 / 6 |
| llms-full.txt (bonus) | ✅ found | 4 / 4 |
| AI crawlers not blocked | ✅ GPTBot, ClaudeBot, PerplexityBot… all allowed | 12 / 12 |
| Sitemap present | ✅ 331 URLs | 8 / 8 |
| **Total** | | **94 / 100** |

AI-crawler access was verified against `robots.txt` (HTTP 200), which
explicitly welcomes GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot,
Claude-Web, anthropic-ai and PerplexityBot, while keeping the same private
paths (`/admin/`, `/api/`, …) off-limits for every bot. All 8 crawlers
BotView checks — GPTBot, ChatGPT-User, ClaudeBot, Claude-Web,
PerplexityBot, Google-Extended, CCBot, Bytespider — came back allowed.

## Findings by severity

Severity scale (see [README.md](../README.md#how-the-agent-suite-works)):
**Critical** (blocks indexing — fix now) · **High** (suppresses rankings —
fix within a week) · **Medium** (fix within a month) · **Low** (backlog
polish).

### Medium

| URL | Issue | Evidence | Fix |
|---|---|---|---|
| https://frinjo.me | More than one H1 | BotView reports "2 H1 found: I build full stack websites" and scores this check 0/6. A direct fetch of the homepage shows a single `<h1>` element — "I build full stack websites that sell." — whose text is split across nested markup, which BotView counts as two headings. | Keep exactly one `<h1>` with a single text node (remove the nested element splitting its text), or adjust BotView's H1 counting to count `<h1>` tags instead of text nodes. Re-run the audit after the fix and record the new date. |

### Critical / High / Low

None. This run found no critical, high or low-severity issues — the only
finding is the single Medium H1 item above.

## Phased action plan

The suite's standard phases (see [README.md](../README.md#how-the-agent-suite-works)):

- **Week 1 — critical:** nothing to do. No critical findings in this run.
- **Weeks 2–3 — high impact:** the one Medium finding — fix the H1 as
  described above, then re-run
  `python3 tools/botview.py audit https://frinjo.me` and confirm the
  score moves to 100/100. While at it, run the full 13-tool suite once so
  the next report covers on-page, schema and images too, not just
  AI visibility.
- **Month 2 — content & authority:** no content or authority findings came
  out of this BotView-only run; use the full-suite audit to fill this
  phase in (content clusters, backlinks, competitor gaps).
- **Ongoing — monitoring:** re-run this audit monthly and record the date
  each time — an audit without a date goes stale silently. (The previous
  reference scores in `tools/PYTHON-TOOL-README.md` are dated 2026-10-24;
  this run already shows frinjo.me moved from 90/100 to 94/100 since then.)

## How to read this report

Every finding above carries its **evidence** (the exact fetched value) and
its **fix** — that is the shared format every specialist agent in this
suite returns: severity, evidence, fix. A problem is only reported if the
run's fetches prove it; nothing here is guessed or invented. If you re-run
the command at the top and get a different score, the site changed, not
the format — record the new date and the new numbers.

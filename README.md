# seo-geo-audit

An agent skill that runs a combined **technical SEO + GEO/AEO audit** on any
domain and produces a client-ready report: executive scorecard, technical
matrix, AI-crawler readiness, an 18-point AEO/GEO checklist, and a prioritized
remediation roadmap with copy-paste fixes.

Classic SEO audits stop at Google. This one also answers the question buyers
increasingly ask first: **why doesn't ChatGPT / Perplexity / Google AI
Overviews cite us?**

## Install

```bash
npx skills add shubhamgrover/seo-geo-audit
```

Then ask your agent something like:

> Audit example.com as an SEO and GEO analyst. Our buyers ask things like
> "best \<category\> software in India" and "\<us\> vs \<competitor\>".

## What the audit layers together

| Framework | What it checks |
| :--- | :--- |
| Technical & on-page SEO | Redirect chains, titles/metas, H1, JSON-LD, image hygiene, DOM weight |
| Agentic SEO (after Addy Osmani's `agentic-seo`) | AI crawler rules in robots.txt, `/llms.txt`, token economics |
| 18-point AEO/GEO checklist | Answer-first structure, source-of-truth grounding, evidence, third-party corroboration |
| Web performance | TTFB, HTML payload, render-blocking assets |

## What a real run looks like

From an actual audit of a large enterprise software site (AEM behind Akamai):

**Before — what the audit surfaced:**

- Agentic SEO score: **F (9/100)** — `/llms.txt` 404, brand-only `<h1>`, no
  `SoftwareApplication` schema for flagship products
- Two-hop redirect chain on the root domain (`apex` → `www` → `/en-in/home`)
- Meta description 190 characters, truncated in SERPs
- Clean foundation where it mattered: 159 ms TTFB, 0/30 images missing alt or
  dimensions, strong named customer proof — so the pitch was content and
  entity gaps, not tech fixes

**After — what the report handed over:**

- A one-hop redirect rule, a trimmed meta, and a value-proposition H1 as
  week-1 quick wins
- A starter `/llms.txt` (under 2K tokens) mapping the site's real product,
  training and case-study pages
- Copy-paste `robots.txt` AI-crawler rules (`GPTBot`, `OAI-SearchBot`,
  `ClaudeBot`, `PerplexityBot`, `Google-Extended`)
- `SoftwareApplication` + `FAQPage` JSON-LD blocks ready to paste
- A phased roadmap: quick wins → GEO/schema upgrades → performance and
  controlled refresh tests

## Report structure

1. Executive summary & scorecard (grade per framework, headline findings)
2. Technical matrix (dimension / measured value / target / 🟢🟡🔴)
3. GEO & AEO deep-dive with verbatim evidence
4. Technical & on-page findings, each with the exact fix
5. 18-point checklist table (status / observation / action)
6. Prioritized roadmap: week 1 quick wins → week 2 GEO & schema → sprint
7. Quick-win snippets: robots.txt, starter llms.txt, missing JSON-LD

## Principles

- **Measure, don't guess.** Every finding carries the measured value.
- **Cited vs recommended.** AI-visibility baselines separate "linked as a
  source" from "named in the answer", and are never fabricated when engines
  block access.
- **Pitch the problem, not the stack.** A clean technical foundation means the
  findings move to content and entities.

## License

MIT

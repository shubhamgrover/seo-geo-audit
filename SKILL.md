---
name: seo-geo-audit
description: >-
  Run a combined technical SEO + GEO/AEO (AI search visibility) audit on any
  domain and produce a client-ready report: executive scorecard, technical
  matrix, AI-crawler readiness review, 18-point AEO/GEO checklist evaluation,
  and a prioritized remediation roadmap with copy-paste fixes. Use when asked
  to audit a website for search and AI-answer visibility, find out why a site
  is not cited by ChatGPT, Perplexity or Google AI Overviews, or prepare an
  SEO/GEO pitch or client report.
---

# Master SEO & GEO Audit

A full-stack audit of how a site performs for classic search engines AND AI
answer engines. It layers four frameworks into one report:

1. **Technical & on-page SEO** — crawlability, redirect chains, titles, metas,
   heading hierarchy, JSON-LD schema, image hygiene, DOM weight.
2. **Agentic SEO** (after Addy Osmani's `agentic-seo`) — AI crawler discovery,
   `llms.txt` readiness, token economics, capability signaling.
3. **18-point AEO/GEO checklist** — source-of-truth grounding, answer-first
   structure, evidence, third-party corroboration.
4. **Web performance** — TTFB, HTML payload, render-blocking assets.

## Inputs

Ask for what is missing, do not stall on optional items:

- **Target domain** (required). Note the resolved URL and CMS/CDN if detectable.
- **Buyer prompts** (optional): 5-10 questions a real buyer would ask an AI
  engine. If not given, derive them from the site's products and industry.
- **Priority pages** (optional): product, pricing, comparison and case-study
  URLs the owner cares about.

## Phase 0 — Access and crawl basics

Fetch and record exact measured values (status codes, byte sizes, timings).
Never guess a value you can measure.

- Root URL redirect chain: every hop from apex to final URL, with status codes.
  Flag any chain longer than one 301.
- `robots.txt`: is it valid, does it block AI crawlers, does it list a sitemap?
- Sitemap: fetch it, count URLs, sample-check that listed URLs return 200.
- `/llms.txt` and `/llms-full.txt`: present or 404.
- Server TTFB, HTML payload size, DOM tag count.

## Phase 1 — Technical & on-page SEO

For the homepage and each priority page:

- Title tag: present, unique, roughly <= 60 characters, keyword + brand.
- Meta description: present, 150-160 characters, has a call to action.
- Exactly one `<h1>`; flag a brand-only `<h1>` as weak (the H1 is the primary
  topical anchor for both search engines and LLMs).
- Heading hierarchy: no skipped levels, key sections answer questions.
- JSON-LD schema: inventory what exists (`Organization`, `BreadcrumbList`,
  `Product`, `SoftwareApplication`, `FAQPage`, `LocalBusiness`). Only flag
  markup types search engines still reward.
- Images: every `<img>` has `alt` and explicit `width`/`height`.
- Canonicals: one per page, self-referencing, no mixed www/non-www.
- hreflang where multiple regional or language versions exist.
- Render-blocking overhead: count stylesheet and script tags in `<head>`.

## Phase 2 — AI crawler & discovery readiness (agentic SEO)

- `robots.txt` rules for each of: `GPTBot`, `OAI-SearchBot`, `ClaudeBot`,
  `PerplexityBot`, `Google-Extended`. Open-by-default is a pass; explicit
  `Allow` rules are better; blocks are a finding with the estimated impact.
- `llms.txt` quality if present: does it map the site's best pages in Markdown,
  is it under ~5K tokens, are all linked URLs live? If missing, that is a red
  finding and the report must include a starter `llms.txt` draft.
- Token economics: how many words of real content are in the initial HTML
  (before JS rendering)? Heavy client-side rendering that hides copy from
  crawlers is a finding.
- Capability signaling: does the site expose what it offers in machine-readable
  form (schema, feeds, docs) or only in marketing copy?

## Phase 3 — 18-point AEO/GEO checklist

Score each point Pass / Partial / Action Needed with a one-line observation and
a one-line action. These are the 18:

1. **Source-of-truth brief** — consistent legal entity and naming across OG
   tags, schema and body copy.
2. **Real buyer question mining** — commercial-stage questions (pricing,
   licensing, deployment, comparisons) answered on-site, not just "what is X".
3. **Prompt & URL mapping** — priority buyer prompts mapped to canonical pages.
4. **Platform-specific baselines** — a tracked prompt panel for ChatGPT,
   Perplexity and Google AI Overviews.
5. **Technical access & blockers** — 200s, index/follow, open robots, valid
   sitemap, no redirect chains.
6. **Site structure coherence** — clean hierarchy, single canonical URL per
   page, hreflang where needed.
7. **Targeted opportunity refreshes** — money pages carry current, specific
   outcomes rather than generic copy.
8. **Answer-first structure** — sections open with 40-60 word answer capsules;
   H1 carries the value proposition, not just the brand.
9. **Real evidence & grounding** — named customer proof with quantified
   outcomes and dates.
10. **Preserve useful niche pages** — vertical and product pages kept and
    well-linked internally.
11. **Valid structured data** — JSON-LD for the entities the site actually has
    (products, FAQs, local presence).
12. **Content accessibility (DOM)** — key text in initial HTML, all images
    with alt and dimensions.
13. **Third-party corroboration** — presence on review sites, communities,
    press that AI engines draw from.
14. **Authentic community** — genuine participation (own community, forums,
    engineering content), not astroturfing.
15. **Next-step CTA alignment** — informational pages link to a relevant trial,
    demo or contact path without gating the answer.
16. **Multi-metric tracking** — AI referral traffic (chatgpt.com,
    perplexity.ai) segmented from organic in analytics.
17. **Controlled refresh tests** — changes piloted on a few pages with matched
    controls before rolling out.
18. **Monthly review cadence** — recurring review of AI citations and factual
    accuracy with the people who own the content.

## Phase 4 — AI visibility baseline (when possible)

Run the buyer prompts on ChatGPT, Perplexity and Google AI Overviews. For each
prompt record whether the target is **cited** (linked as a source) versus
**recommended** (named without a link) — never merge the two. If logged-out
access is blocked, say so in the report and mark the baseline as not run;
do not fabricate scores.

## Output format

Produce the report in this order:

1. **Executive summary & scorecard** — overall grade per framework (e.g.
   agentic-seo score with category breakdown), the 3-5 headline findings.
2. **Technical matrix** — one table: dimension, measured value, target, status
   (🟢 / 🟡 / 🔴).
3. **GEO & AEO deep-dive** — discovery/crawler readiness, entity grounding and
   answer structure, with verbatim evidence.
4. **Technical & on-page findings** — each issue with the exact fix.
5. **18-point checklist table** — #, check, status, observation, action.
6. **Prioritized remediation roadmap** — Phase 1 quick wins (week 1), Phase 2
   GEO/schema upgrades (week 2), Phase 3 performance and testing (sprint).
7. **Quick-win snippets** — copy-paste `robots.txt` AI rules, starter
   `llms.txt` (under 2K tokens) mapping the site's real best pages, and any
   missing JSON-LD blocks.

## Rules

- Measure, don't guess: every claim carries the measured value and where it
  came from. "0 missing alt attributes (30/30 images checked)", not "images
  look fine".
- Pitch the problem, not the tech stack: if the technical foundation is clean,
  say so and move the findings to content and entity gaps.
- Quick wins must be genuinely quick: a fix that needs a replatform is not a
  Phase 1 item.
- Separate what the site earns (citations) from what it influences
  (recommendations).
- Never invent AI-visibility scores you could not run.

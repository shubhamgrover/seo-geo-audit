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

**Before — what the audit found on the site:**

- Score 9/100. Basically invisible to AI tools. No `/llms.txt` (the file that tells ChatGPT what your site is), the homepage headline was just the brand name, and nothing told AI what their products are.
- The main URL redirected twice before loading, which slows crawlers down.
- The Google description was too long and got cut off in search results.
- Good news: the site was fast and technically clean, so the fixes were about content and AI visibility, not heavy tech work.

**After — what the report gave them:**

- Week 1 quick wins: one redirect instead of two, shorter description, headline that actually says what they do.
- A ready-made `/llms.txt` pointing AI tools to their best pages.
- Copy-paste rules to control which AI bots can read the site.
- Ready-to-paste code so AI understands their products.
- A step by step plan, quick wins first, bigger upgrades after.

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

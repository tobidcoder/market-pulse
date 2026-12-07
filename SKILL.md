---
name: market-pulse
description: Research what people are saying about any topic, product, competitor or market in the last 30 days across the web, Reddit, Hacker News, YouTube and news, with no API keys, then turn it into a pulse report and ready-to-post content ideas. Use when someone asks "what's trending on X", "what are people saying about Y", "research my market", "find content ideas", or "competitor research".
---

# Market Pulse

Turn the last 30 days of public conversation into decisions: what people care about, what they complain about, what's rising — and what to post or build next. Works with only the agent's built-in web search and fetch tools; no API keys.

## Inputs

- **Topic** (required): a product, market, competitor, keyword or question.
- **Angle** (optional, default `general`): `content` (post ideas), `product` (pain points and feature gaps), `competitor` (what users say about a rival), `leads` (people actively asking for a solution).
- **Region** (optional): e.g. Nigeria, UK, global. Add it to queries when given.
- **Window** (optional, default 30 days).

## Step 1 — Expand the topic

Before searching, list 5–8 search phrasings: the obvious term, synonyms, the problem it solves, top 2–3 competitor names, and how a frustrated user would phrase it ("X not working", "alternative to X", "X vs Y").

## Step 2 — Search in parallel, by source

Run separate searches (not one combined query) and include the current month/year:

| Source | Query pattern |
|---|---|
| Web/news | `<topic> <month year>` , `<topic> news` |
| Reddit | `site:reddit.com <topic>` , `site:reddit.com <problem phrasing>` |
| Hacker News | `site:news.ycombinator.com <topic>` |
| YouTube | `site:youtube.com <topic> <year>` |
| GitHub (tech topics) | `site:github.com <topic>` |
| Product Hunt / reviews | `site:producthunt.com <topic>` , `<topic> reviews` |
| Regional | `<topic> <region>` , local news sites if known |

Fetch the 5–10 most relevant pages for full content. Discard anything older than the window, SEO spam, and pages with no real discussion.

## Step 3 — Score each finding

For every useful item record: source, date, link, one-line paraphrase, and a score:

- **Recency** (newer = higher)
- **Engagement** (upvotes, comments, views where visible)
- **Repetition** (same point seen across ≥2 independent sources = strong signal)
- **Intent** (someone asking for a solution or willing to pay = highest)

Never invent engagement numbers. If a number isn't visible, write "n/a".

## Step 4 — Report

```
# Market Pulse: <topic> — <date range>

## The 30-second read
<3 sentences: what's happening, the mood, the biggest opportunity>

## What's rising
1. <theme> — <evidence, 1 line> [source links]
...

## Top complaints / unmet needs
1. <pain> — <how often seen, example paraphrase> [links]
...

## What people praise
- ...

## Who's winning attention
- <brand/person/repo> — <why>

## Angle-specific section
<content: 10 post ideas with hook lines |
 product: 5 feature gaps ranked |
 competitor: strengths, weaknesses, switching triggers |
 leads: list of public posts where people ask for a solution (link + 1-line need)>

## Sources
<all links, grouped by source type>
```

## Step 5 — Content brief (always include for `content` angle; offer otherwise)

For the top 3 ideas, give: a hook line, the 3-point outline, the proof/source to cite, and the best channel to post it on.

## Rules

- Paraphrase; quote at most one short line per source.
- Flag weak evidence ("seen once") honestly.
- Never contact people found in `leads` mode; only list public posts.
- If search tools aren't available, say so and stop rather than answering from memory.

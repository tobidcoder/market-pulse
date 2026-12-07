---
name: market-pulse
description: Research what people are saying about any topic, product, competitor or market in the last 30 days across the web, Hacker News, Reddit, YouTube, Product Hunt and news, with no API keys, then turn it into a pulse report and ready-to-post content ideas. Use when someone asks "what's trending on X", "what are people saying about Y", "research my market", "find content ideas", or "competitor research".
---

# Market Pulse

Turn the last 30 days of public conversation into decisions: what people care about, what they complain about, what's rising, and what to post or build next. Needs only the agent's built-in web search and fetch tools. No API keys.

## Inputs

- **Topic** (required): a product, market, competitor, keyword or question.
- **Angle** (optional, default `general`): `content` (post ideas), `product` (pain points and feature gaps), `competitor` (what users say about a rival), `leads` (people publicly asking for a solution).
- **Region** (optional): e.g. Nigeria, UK, global.
- **Window** (optional, default 30 days).

Work out today's date and the window's start date before searching. You need both in Step 2.

## Step 1 — Expand the topic

List 5–8 phrasings: the obvious term, synonyms, the problem it solves, the top 2–3 competitor names, and how a frustrated user would say it ("X not working", "alternative to X", "X vs Y"). For a region, add local terms (e.g. Nigeria: "Naira", "Lagos", "WhatsApp business", "Pidgin").

## Step 2 — Collect, source by source

Run separate searches, not one combined query. Run independent ones in parallel.

### A. Hacker News (structured, dated, scored; most reliable)
Fetch the free Algolia API directly. Convert the window start to a Unix timestamp:

```
https://hn.algolia.com/api/v1/search?query=<url-encoded phrase>&tags=story&numericFilters=created_at_i><unix_start>
https://hn.algolia.com/api/v1/search?query=<phrase>&tags=comment&numericFilters=created_at_i><unix_start>
```

`/search` ranks by relevance and `/search_by_date` by newest. Use `points` and `num_comments` as engagement. Thread link: `https://news.ycombinator.com/item?id=<objectID>`.

### B. Web and news
`<topic> <Month Year>`, `<topic> news`, `<topic> <region>`. Fetch the 3–5 best articles and confirm each article's date on the page.

### C. Reddit
Direct reddit.com fetches are often blocked. Try in this order and stop at the first that works:
1. Search `site:reddit.com <phrase>` and fetch any reddit.com result URLs.
2. Try fetching `https://old.reddit.com/r/<relevant_subreddit>/search?q=<phrase>&restrict_sr=1&t=month`.
3. If both fail, write **"Reddit: not reachable this run"** in the report and move on.

**Discard SEO articles *about* Reddit** ("Best X according to Reddit", "Reddit questions answered"). They are marketing, not conversation.

### D. Other sources (pick what fits the topic)
| Source | Query |
|---|---|
| YouTube | `site:youtube.com <topic> <year>` |
| Product Hunt | `site:producthunt.com <topic>` |
| Indie Hackers | `site:indiehackers.com <topic>` |
| GitHub (tech) | `site:github.com <topic>` |
| X / LinkedIn (public posts) | `site:x.com <topic>`, `site:linkedin.com/posts <topic>` |
| Regional news | e.g. Nigeria: `site:techcabal.com`, `site:techpoint.africa`, `site:businessday.ng` |

## Step 3 — Filter hard

Drop an item if:
- its date is outside the window or can't be confirmed (an undated evergreen page is not a pulse)
- it's a vendor listicle ranking its own product, unless the angle is `competitor`
- it repeats a press release already counted

Keep a tally of what you dropped and why. It goes in the report footer.

## Step 4 — Score each finding

Record: source, date, link, a one-line paraphrase, and these four:
- **Recency**: newer is higher
- **Engagement**: HN points and comments, or visible votes, views or comments. Write "n/a" if none are visible. Never estimate.
- **Repetition**: the same point from 2+ independent sources is a strong signal
- **Intent**: someone asking for a solution or saying they'd pay scores highest

## Step 5 — Report

```
# Market Pulse: <topic> · <start date> to <end date> · <region>

## The 30-second read
<3 sentences: what's happening, the mood, the single biggest opportunity>

## What's rising
1. <theme>: <evidence in 1 line> [links]

## Top complaints / unmet needs
1. <pain>: <seen N times, example paraphrase> [links]

## What people praise
- ...

## Who's winning attention
- <brand / person / repo>: <why>

## <Angle section>
content: 10 post ideas, each with a hook line under 12 words
product: 5 feature gaps, ranked by intent × repetition
competitor: strengths, weaknesses, why people switch
leads: public posts where people ask for a solution (link + 1-line need)

## Coverage
Sources searched · items kept / dropped (with reasons) · any source unreachable
```

## Step 6 — Content brief (always for `content`; offer it otherwise)

For the top 3 ideas: a hook, a 3-point outline, the proof or source to cite, and the best channel to post on.

## Rules

- Paraphrase. Quote at most one short line per source.
- Label weak evidence honestly ("seen once", "vendor claim").
- In `leads` mode, list public posts only. Never contact anyone.
- If no search or fetch tool is available, say so and stop. Never answer from memory.

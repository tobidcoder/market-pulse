---
name: market-pulse
description: Research what people said about any topic, product, competitor or market in the last 30 days across the web, Hacker News, Reddit, YouTube, Product Hunt and regional news, with no API keys, then turn it into a dated, sourced pulse report with next steps. Use when someone asks "what's trending in X", "what are people saying about Y", "research my market", "customer pain points", "content ideas", "competitor research", "find leads", "validate demand", "what do people pay for X", "X vs Y", or "what changed since my last report".
---

# Market Pulse

Turn the last 30 days of public conversation into decisions: what people care about, what they complain about, what's rising, what they pay, and what to post or build next. Needs only the agent's built-in web search and fetch tools. No API keys.

## Before anything: check your tools

You need a web search tool, and ideally a page fetch tool. If you have neither, say so in one line, tell the user which tools have web search (for example Claude Code, Claude.ai with web search on, Codex with search enabled, ChatGPT with search, Gemini), and **stop**. Never write a pulse report from memory. A report from memory is not a pulse.

If you have search but no fetch, carry on and note "pages not opened, dates taken from search results" in Coverage.

## Modes

Pick the mode (angle) from the user's words. Default is **general**.

| Mode | Trigger words | What you do |
|---|---|---|
| **general** | "market pulse on", "what are people saying about" | Full report: rising themes, complaints, praise, who's winning attention |
| **content** | "content ideas", "what should I post" | Adds 10 post ideas with hooks, plus a brief for the top 3 |
| **product** | "pain points", "feature gaps", "validate demand", "roadmap" | Adds 5 feature gaps ranked by intent and repetition, plus demand signals |
| **competitor** | "what do people say about <rival>", "competitor research" | Adds strengths, weaknesses, why people switch to and away from them |
| **leads** | "find leads", "who's asking for" | Adds public posts where people ask for a solution (link + 1-line need). Never contacts anyone |
| **pricing** | "what do people pay", "pricing research", "is X too expensive" | Adds what people say they pay, would pay, or call too expensive, with currency and source |
| **compare** | "A vs B", "compare A and B" | Runs both topics side by side: volume, mood, praise, complaints, who's switching which way |
| **what changed** | "what changed", "update my pulse", a previous report is saved or pasted | Compares with the last report: what rose, what faded, what's new |

Modes stack. "Pricing for AI receptionists in Kenya, what changed since last time" is pricing + what changed.

## Inputs

- **Topic** (required): a product, market, competitor, keyword or question. Two topics for **compare**.
- **Mode** (optional, default `general`): see the table.
- **Region** (optional): e.g. Nigeria, Ghana, Kenya, South Africa, UK, US, India, global.
- **Window** (optional, default 30 days).

If the topic is a single vague word ("AI"), ask one question to narrow it, then go. Otherwise don't ask; start.

Work out today's date and the window's start date before searching. You need both in Step 2.

## Step 1: Expand the topic

List 5 to 8 phrasings: the obvious term, synonyms, the problem it solves, the top 2 or 3 competitor names, and how a frustrated user would say it ("X not working", "alternative to X", "X vs Y"). For **pricing**, add "X price", "X cost", "how much is X", "X too expensive", "X worth it". For a region, add local terms and currency (e.g. Nigeria: "Naira", "Lagos", "WhatsApp business"; India: "rupees", "Bengaluru").

## Step 2: Collect, source by source

Run separate searches, not one combined query. Run independent ones in parallel.

Follow the playbook in `references/sources.md`. In short:

1. **Hacker News** through the free Algolia API (dated and scored, most reliable).
2. **Web and news**, including the regional outlets listed for the user's region.
3. **Reddit**, with the fallbacks in the playbook. If it can't be reached, say so; don't guess.
4. **Other sources** that fit the topic: YouTube, Product Hunt, Indie Hackers, GitHub, public X and LinkedIn posts, regional communities.

For **compare**, run the same searches for both topics so the counts are fair.

## Step 3: Filter hard

Drop an item if:
- its date is outside the window or can't be confirmed (an undated evergreen page is not a pulse)
- it's a vendor listicle ranking its own product, unless the mode is `competitor`
- it repeats a press release already counted
- it's an SEO article *about* Reddit or "what people say", not the conversation itself

Keep a tally of what you dropped and why. It goes in the Coverage section.

## Step 4: Score each finding

Record: source, date, link, a one-line paraphrase, and these four:
- **Recency**: newer is higher
- **Engagement**: HN points and comments, or visible votes, views or comments. Write "n/a" if none are visible. Never estimate.
- **Repetition**: the same point from 2+ independent sources is a strong signal
- **Intent**: someone asking for a solution or saying they'd pay scores highest

For **pricing**, also record the amount, currency, what it buys (per month, per seat, one-off), and whether it's what they pay, would pay, or call too much. Never convert currencies unless asked, and say the rate date if you do.

## Step 5: Report

```
# Market Pulse: <topic> · <start date> to <end date> · <region> · <mode>

## The 30-second read
<3 sentences: what's happening, the mood, the single biggest opportunity>

## What's rising
1. <theme>: <evidence in 1 line> [links]

## Top complaints / unmet needs
1. <pain>: <seen in N sources, example paraphrase> [links]

## What people praise
- ...

## Who's winning attention
- <brand / product / repo>: <why>

## <Mode section>
content:     10 post ideas, each with a hook line under 12 words
product:     5 feature gaps ranked by intent × repetition, plus demand signals
competitor:  strengths, weaknesses, why people switch to and away
leads:       public posts where people ask for a solution (link + 1-line need)
pricing:     table: amount · currency · what it buys · pay / would pay / too much · source
compare:     table: A vs B on volume, mood, top praise, top complaint, switching direction
what changed: Rose · Faded · New · Unchanged (see Step 7)

## What to do this week
- <3 concrete actions, cheapest first>

## Coverage
Sources searched · items kept / dropped (with reasons) · any source unreachable · window used
```

Name people only when they posted publicly under that name and it matters to the finding (e.g. a founder announcing a launch). Otherwise describe them ("a clinic owner in Nairobi").

## Step 6: Content brief (always for `content`; offer it otherwise)

For the top 3 ideas: a hook, a 3-point outline, the proof or source to cite, and the best channel to post on.

## Step 7: What changed (when a previous report exists)

Use this when the user pastes an earlier report, or one is saved in `market-pulse/` for the same topic slug. Run a fresh pulse first, then compare theme by theme:

```
## What changed since <last report date>
| Theme | Last time | Now | Note |
|---|---|---|---|
| <theme> | rising, 4 sources | faded, 1 source | <why, with link> |

Rose:      themes with more sources, more engagement or more intent than last time
Faded:     themes that dropped or disappeared
New:       themes not in the last report at all
Unchanged: still there at about the same level
```

Compare like with like: same sources and same window length. If a source was unreachable in one run but not the other, say so instead of calling it a change.

## Step 8: Save it (when files are available)

If you can write files, save the report as `market-pulse/YYYY-MM-DD-<topic-slug>.md` (for compare: `<topic-a>-vs-<topic-b>`). Tell the user the path. A saved report makes **what changed** work next time. In a chat with no file system, tell the user to keep the report and paste it back with "what changed?".

## Rules

- If no search tool is available, say so and stop. Never answer from memory.
- Every finding has a date and a link. No link, no finding.
- Paraphrase. Quote at most one short line per source.
- Label weak evidence honestly ("seen once", "vendor claim", "single thread").
- Never invent numbers, prices, user counts or engagement. Write "n/a" when it isn't visible.
- In `leads` mode, list public posts only. Never contact, message, follow or reply to anyone, and never collect emails or phone numbers.
- Report unreachable sources in Coverage instead of filling the gap.

# Sources playbook

Run each source as its own search. Run independent searches in parallel. Confirm every item's date on the page (or in the API result) before you keep it.

## A. Hacker News (structured, dated, scored; most reliable)

Fetch the free Algolia API directly. Convert the window start to a Unix timestamp:

```
https://hn.algolia.com/api/v1/search?query=<url-encoded phrase>&tags=story&numericFilters=created_at_i><unix_start>
https://hn.algolia.com/api/v1/search?query=<phrase>&tags=comment&numericFilters=created_at_i><unix_start>
```

`/search` ranks by relevance and `/search_by_date` by newest. Use `points` and `num_comments` as engagement. Thread link: `https://news.ycombinator.com/item?id=<objectID>`.

HN leans technical and US/EU. For consumer or regional topics, treat a quiet HN as normal, not as "no interest".

## B. Web and news

Search `<topic> <Month Year>`, `<topic> news`, `<topic> <region>`. Fetch the 3 to 5 best articles and confirm each article's date on the page. Then add the regional outlets in section E for the user's region.

## C. Reddit

Direct reddit.com fetches are often blocked. Try in this order and stop at the first that works:

1. Search `site:reddit.com <phrase>` and fetch any reddit.com result URLs.
2. Try fetching `https://old.reddit.com/r/<relevant_subreddit>/search?q=<phrase>&restrict_sr=1&t=month`.
3. If both fail, write **"Reddit: not reachable this run"** in Coverage and move on.

**Discard SEO articles *about* Reddit** ("Best X according to Reddit", "Reddit questions answered"). They are marketing, not conversation.

Useful general subreddits: r/smallbusiness, r/Entrepreneur, r/startups, r/SaaS, r/marketing, r/freelance. Regional ones are in section E.

## D. Other sources (pick what fits the topic)

| Source | Query |
|---|---|
| YouTube | `site:youtube.com <topic> <year>` |
| Product Hunt | `site:producthunt.com <topic>` |
| Indie Hackers | `site:indiehackers.com <topic>` |
| GitHub (tech) | `site:github.com <topic>` |
| X (public posts) | `site:x.com <topic>` |
| LinkedIn (public posts) | `site:linkedin.com/posts <topic>` |
| Stack Overflow (dev tools) | `site:stackoverflow.com <topic>` |

For **pricing**, also check public pricing pages of the top competitors, and threads with "how much", "worth it", "too expensive", "cheaper alternative".

## E. Regional sources

Use `site:<domain> <topic>` for each. Start with 2 or 3 per region, add more if the topic is local.

### Nigeria
| Type | Sources |
|---|---|
| Tech and startups | techcabal.com, techpoint.africa |
| Business and news | businessday.ng, nairametrics.com, punchng.com, premiumtimesng.com |
| Community | nairaland.com, r/Nigeria |

### Ghana
| Type | Sources |
|---|---|
| News and business | myjoyonline.com, citinewsroom.com, graphic.com.gh |
| Tech | techcabal.com (Ghana coverage) |
| Community | r/ghana |

### Kenya
| Type | Sources |
|---|---|
| Tech | techweez.com, techcabal.com (Kenya coverage) |
| Business and news | businessdailyafrica.com, nation.africa, the-star.co.ke |
| Community | r/Kenya |

### South Africa
| Type | Sources |
|---|---|
| Tech | mybroadband.co.za, techcentral.co.za |
| Business and news | businesstech.co.za, news24.com, dailymaverick.co.za |
| Community | r/southafrica, mybroadband.co.za forum |

### Pan-African
| Type | Sources |
|---|---|
| Startups and funding | techcabal.com, disrupt-africa.com, techpoint.africa |

### United Kingdom
| Type | Sources |
|---|---|
| News | theguardian.com, bbc.co.uk |
| Startups | sifted.eu (Europe-wide) |
| Community | r/unitedkingdom, r/UKPersonalFinance |

### United States
| Type | Sources |
|---|---|
| Tech and startups | techcrunch.com, theverge.com |
| Business and news | reuters.com, cnbc.com |
| Community | Hacker News, r/smallbusiness, r/Entrepreneur |

### India
| Type | Sources |
|---|---|
| Startups | inc42.com, yourstory.com, entrackr.com |
| Business and news | economictimes.indiatimes.com, livemint.com |
| Community | r/india, r/developersIndia |

If a site blocks fetching, keep the search result if it shows a date, and note "page not opened" in Coverage. If the user's region is not listed, search `<topic> <country> news` and `<topic> site:<country TLD>` and name the outlets you used in Coverage.

## F. Coverage line

End every report with what you searched and what you couldn't reach, for example:

```
Coverage: Hacker News (API) ✓ · web/news ✓ · techcabal.com ✓ · Reddit ✗ (not reachable this run) · Product Hunt ✓
Kept [n] · dropped [n] ([n] outside window, [n] vendor listicles, [n] duplicate press releases)
```

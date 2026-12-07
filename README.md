# 📡 market-pulse

**What people said about any topic in the last 30 days, turned into a report and content ideas. No API keys.**

A skill for Claude (Claude Code, Claude.ai and the API). One `SKILL.md`, no API keys.

## Install

**Claude Code**
```bash
npx skills add tobidcoder/market-pulse
```

**Manual**
```bash
git clone https://github.com/tobidcoder/market-pulse ~/.claude/skills/market-pulse
```

**Claude.ai:** download this repo as a zip and upload it under Settings → Capabilities → Skills.

## Why this one

- Uses Hacker News's free search API for dated, scored threads
- Filters out SEO spam and undated pages
- Reports which sources it reached and which it could not

## See it work

**You:** *Market pulse on "AI agents for small business", region: Nigeria, angle: content.* Below is an excerpt from a real test run in December 2026.

> **30-second read:** In Nigeria, the conversation is about AI agents *inside WhatsApp*, not standalone apps. Meta's business agent and local tools that speak Pidgin are getting the attention. Globally, builders are arguing over whether to sell a broad "agent platform" or a narrow AI employee that does one job.
>
> **Post idea:** "Your next employee lives in WhatsApp."
>
> **Coverage:** Hacker News ✓ (via API) · news ✓ · Product Hunt ✓ · Indie Hackers ✓ · Reddit ✗ (not reachable this run, so reported rather than guessed)

## Try it

```
Market pulse on "<topic>"
Market pulse on "<topic>", angle: content, region: Nigeria
Market pulse on "<competitor>", angle: competitor
Market pulse on "<problem>", angle: leads
```

## More founder skills

- 🔥 [grill-my-idea](https://github.com/tobidcoder/grill-my-idea): Stress-test any startup idea like an investor, a customer and a CTO would, then get a scored verdict.
- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): Write posts, emails and landing pages in your own voice, with zero AI slop.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): Save your AI session so the next session, agent or teammate can resume.
- ✂️ [lean-mode](https://github.com/tobidcoder/lean-mode): Shorter answers at three levels that never cut code, numbers or warnings.

If this saved you time, a ⭐ helps others find it.

## License

MIT

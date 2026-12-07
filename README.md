<p align="center">
  <img src="assets/banner.png" alt="market-pulse: what people said about any topic in the last 30 days, turned into a sourced report" width="100%">
</p>

<h1 align="center">📡 market-pulse</h1>

<p align="center">
  <b>What people said about any topic in the last 30 days. No API keys.</b><br>
  Free, open source, one line to install. Works with Claude, Codex, Cursor, OpenCode, Antigravity and more.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-cases">Use cases</a> ·
  <a href="#modes">Modes</a> ·
  <a href="examples/ai-receptionists-for-clinics.md">Full example</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Why this exists

Most founders guess what customers want. The answer is often already out there, in public threads, comments and local news from the last few weeks. But reading all of it takes hours, and most research tools are expensive or need API keys and a setup afternoon.

This skill uses the web search your AI tool already has. It checks Hacker News, the web, Reddit, YouTube, Product Hunt and local news for your region, drops anything undated or spammy, and gives you a short report where every finding has a date and a link. When it can't reach a source, it tells you instead of guessing.

## See it work

<p align="center"><img src="assets/demo.png" alt="Example: a market pulse report on AI receptionists for clinics in Nigeria" width="100%"></p>

**You:** Market pulse on "AI receptionists for clinics", region: Nigeria, mode: product.

```
Market Pulse: AI receptionists for clinics · last 30 days · Nigeria · product

30-second read: Owners talk about missed calls and unanswered WhatsApp
messages after hours, far more than they talk about "AI".

Top complaint:  Calls missed after closing time · seen in [n] threads · [links]
Feature gap #1: Hand a worried patient to a human fast · high intent
Coverage:       Hacker News ✓ · news ✓ · nairaland ✓ · Reddit ✗ (not reachable)
```

The example above is illustrative, to show the shape. 👉 Read the [full example report](examples/ai-receptionists-for-clinics.md), including a "what changed" follow-up a month later, or the [pricing and compare example](examples/invoicing-tools-pricing-compare.md).

## Install

**One line (Mac, Linux, WSL).** Installs into every AI tool it finds on your computer:

```bash
curl -fsSL https://raw.githubusercontent.com/tobidcoder/market-pulse/main/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/tobidcoder/market-pulse/main/install.ps1 | iex
```

**With the skills CLI** (works with 40+ AI coding tools):

```bash
npx skills add tobidcoder/market-pulse
```

Restart your AI tool after installing.

<details>
<summary><b>Install by hand, tool by tool</b></summary>

Download the skill folder once:

```bash
git clone https://github.com/tobidcoder/market-pulse /tmp/market-pulse
```

Then copy `skills/market-pulse` into your tool's skills folder:

| Tool | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` or `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` or `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.agents/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` | `.windsurf/skills/` |

Example for Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R /tmp/market-pulse/skills/market-pulse ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [market-pulse.zip](https://github.com/tobidcoder/market-pulse/releases/latest/download/market-pulse.zip) and upload it under **Settings → Capabilities → Skills**. Turn on web search too.

**ChatGPT, Gemini or any other chat AI:** open [`skills/market-pulse/SKILL.md`](skills/market-pulse/SKILL.md), copy all of it, and paste it into a Project's instructions (or the start of a chat). Make sure web search is on. Then say "Market pulse on …".

</details>

## How to use it

You don't need a command. Just ask:

```
Market pulse on "<topic>"
Market pulse on "<topic>", mode: content, region: Nigeria
```

| Tool | You can also type |
|---|---|
| Claude Code | `/market-pulse` |
| Codex | `$market-pulse` |
| Cursor, OpenCode, Antigravity, Gemini CLI | "use market-pulse" |

## Use cases

- ✍️ **Content ideas:** find what your audience is arguing about this month and get 10 post hooks to match.
- 🧪 **Before you build:** check whether people are actually asking for the thing, in their own words.
- 🥊 **Competitor research:** see what users praise and complain about in a rival, and why they switch.
- 🙋 **Finding people who need you:** list public posts where people ask for a solution like yours. It never contacts anyone.
- 💰 **Pricing research:** collect what people say they pay, would pay, or call too expensive, with currency and source.
- 🗺️ **Product roadmap:** rank feature gaps by how often they come up and how badly people want them.
- 📈 **Investor updates:** add a short, sourced "what's happening in our market" section.
- 📰 **Newsletter research:** a dated, linked list of what moved in your niche this month.
- 🧑‍💻 **Freelancers and job seekers:** see which skills, tools and services people are asking for right now.
- 🌍 **Local markets:** research Nigeria, Ghana, Kenya, South Africa, India and more with local news and communities, not only US sites.
- ⚖️ **A vs B decisions:** compare two tools, markets or approaches side by side.
- 🔁 **A month later:** "what changed?" to see what rose, what faded and what's new.

## Modes

| Say | You get |
|---|---|
| "Market pulse on …" | Full report: rising themes, complaints, praise, who's winning attention |
| "Content ideas for …" | Adds 10 post ideas with hooks and a brief for the top 3 |
| "Pain points for …" / "Validate demand for …" | Adds 5 feature gaps ranked by intent and repetition |
| "What do people say about <competitor>" | Adds strengths, weaknesses and why people switch |
| "Find leads for …" | Adds public posts where people ask for a solution (link + need) |
| "What do people pay for …" | Adds a pricing table: amount, currency, what it buys, source |
| "A vs B" | Runs both side by side: volume, mood, praise, complaints, switching |
| "What changed?" | Compares with your last report: what rose, faded and is new |

Add a region ("region: Kenya") or a window ("last 14 days") to any of them.

## What you get at the end

- A **30-second read**: what's happening, the mood and the biggest opportunity
- **What's rising**, **top complaints** and **what people praise**, each with dates and links
- **Who's winning attention** in the topic
- A **mode section** (post ideas, feature gaps, pricing table, comparison or leads)
- **What to do this week**: 3 actions, cheapest first
- **Coverage**: every source it searched, what it dropped and why, and what it couldn't reach

If your AI tool can write files, it saves the report to `market-pulse/YYYY-MM-DD-<topic>.md` so "what changed?" can compare next time.

## Sources it checks

- **Hacker News**, through its free public search API (dated and scored)
- **Web and news**, with dates confirmed on the page
- **Reddit**, with fallbacks when it blocks fetching
- **YouTube, Product Hunt, Indie Hackers, GitHub**, and public X and LinkedIn posts when they fit the topic
- **Regional news and communities** for Nigeria, Ghana, Kenya, South Africa, the UK, the US and India (for example TechCabal, Techpoint Africa, Nairaland, MyJoyOnline, Techweez, MyBroadband, Inc42 and YourStory)

The full list is in [`skills/market-pulse/references/sources.md`](skills/market-pulse/references/sources.md).

## FAQ

**Is it free?** Yes. MIT licensed. No account, no API key, no tracking.

**Do I need API keys?** No. It uses the web search and page fetch tools your AI tool already has, plus Hacker News's free public search API.

**Does it post, message or contact anyone?** No. It only reads public pages. In leads mode it lists public posts with links; reaching out is up to you.

**Why is Reddit sometimes missing?** Reddit often blocks automated fetching. The skill tries a few ways in, and if none work it writes "Reddit: not reachable this run" instead of guessing.

**Does it need web search?** Yes. Claude Code, Codex, Cursor, Gemini CLI, and Claude.ai, ChatGPT or Gemini with web search turned on all have it. Without search, the skill tells you and stops. It never writes a report from memory.

**Does it work in ChatGPT?** Yes. Paste the skill into a Project's instructions and turn on web search. Saving reports and "what changed" need you to paste the last report back in.

**Can I trust the numbers?** It only reports engagement it can see (like Hacker News points) and writes "n/a" otherwise. Weak evidence is labelled ("seen once", "vendor claim"). Still open the links before you quote anything.

## More free founder skills

- 🔥 [grill-my-idea](https://github.com/tobidcoder/grill-my-idea): an investor, a customer and a CTO question your idea, then score it.
- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): posts and emails in your own voice, none of the AI tone.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): never lose a long AI session again.
- ✂️ [lean-mode](https://github.com/tobidcoder/lean-mode): shorter answers that never cut code, numbers or warnings.

## Help it reach more founders

If it saved you a few hours of research, a ⭐ helps other founders find it. Sharing it with one founder friend helps even more.

Found a bug or want a new source or region? [Open an issue](https://github.com/tobidcoder/market-pulse/issues).

## License

[MIT](LICENSE) · Made by [Tobiloba Odejinmi](https://tobilobaodejinmi.com)

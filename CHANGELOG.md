# Changelog

## 1.1.0

- Skill now lives in `skills/market-pulse/` so installers copy only the skill, not the README and images.
- New modes: pricing (what people pay or would pay) and compare (A vs B), alongside general, content, product, competitor and leads.
- New "what changed" mode: compares with your last report and lists what rose, faded and is new.
- Saves reports to `market-pulse/YYYY-MM-DD-<topic>.md` when your tool can write files.
- Every report ends with "What to do this week".
- Source playbook moved to `references/sources.md`, with regional news and communities for Nigeria, Ghana, Kenya, South Africa, the UK, the US and India.
- Clearer rule: with no web search, the skill says so and stops. It never answers from memory.
- One-line installers for Mac, Linux and Windows that install into Claude Code, Codex, Cursor, OpenCode, Antigravity, Gemini CLI, GitHub Copilot and Windsurf.
- Two illustrative example reports in `examples/`.

## 1.0.0

- First release: Hacker News API, web, news and Reddit with fallbacks, hard filtering, scored findings and a pulse report with content, product, competitor and leads angles.

# alapha888

I build small, practical tools for AI coding agents and knowledge work.

爱发电主页（中文工具与模板）：https://afdian.com/a/cb-alerts

## Free and open source

- **[Agent Skills — English Productivity Pack](https://github.com/alapha888/agent-skills-en)** — 5 free agent skills (MIT): technical-writing proofreading, conventional commit messages, meeting minutes, code review checklist, and a deep-research framework. Also listed on [skills.sh](https://skills.sh/alapha888/agent-skills-en), [AI Agents Listing](https://aiagentslisting.com/skill/agent-skills-en), and [AlternativeTo](https://alternativeto.net/software/agent-skills-en/).
- **[中文 AI 编程 CLI 工作流包 Lite](https://github.com/alapha888/cn-ai-coding-workflow-lite)** — 3 个免费中文 command（Claude Code / Codex CLI 双兼容），完整版在爱发电上架。
- **[Session Handoff Kit](https://github.com/alapha888/session-handoff-kit)** — Free SKILL.md skill, checklist, and template for Claude Code / Codex / Cursor users to close each session with a structured written handoff so the next session resumes from facts, not guesses. MIT · listed on [skills.sh](https://skills.sh/alapha888/session-handoff-kit) and in the Chat2AnyLLM awesome-claude-skills directory; [the write-up of its awesome-copilot rejection](https://dev.to/alapha888/my-session-handoff-skill-was-rejected-from-awesome-copilot-the-maintainer-had-a-point-4kod) — when built-in harness features make a handoff skill unnecessary, and the three gaps where it still helps.
- **[PubAudit](https://github.com/alapha888/pubaudit)** — Open-source CLI that batch-converts Microsoft Publisher (.pub) files to PDF and verifies every output (OK / REVIEW / FAILED report), local-only. Built for the Publisher retirement (removed from Microsoft 365 Oct 1, 2026; support ends Oct 13, 2026); [why verification matters](https://gist.github.com/alapha888/4fecc875570bf06f01aae1a1e9dbd383).
- **[runner-drift-audit](https://github.com/alapha888/runner-drift-audit)** — Open-source CLI that scans GitHub Actions workflows for breakage ahead of the `ubuntu-latest` 24.04→26.04 migration (Oct 19–Nov 19, 2026): floating runner labels, removed tools (mercurial, global webpack, and more), and default-version drift (Java 17→25, PHP 8.3→8.5, CMake unpinned), grounded in a diff of the official runner-images toolsets. MIT, single-file Python, stdlib only; [the 22 toolset differences, explained](https://gist.github.com/alapha888/4cd8ba942194f34609cb3b3c41862fce); [day-by-day field notes for the migration window](https://gist.github.com/alapha888/fe51434e80dbc0ef5610aeab38b025f4).
## Browser extensions (Microsoft Edge, local-first)

Seven small extensions that stay local — no account, no uploads. Free on Edge, with optional one-time Pro upgrades. Overview: [Muse Plugins hub](https://alapha888.github.io/muse-plugins/).

- **[ConvoExport](https://microsoftedge.microsoft.com/addons/detail/akkapiafnelednmcejjeihoggdccbhle)** — Export a ChatGPT, Claude, or Gemini conversation to clean Markdown, DOCX, or print, one conversation at a time.
- **[PageToMD](https://microsoftedge.microsoft.com/addons/detail/oeffejidgackdoldkcnkekgbmcpmbmdd)** — Turn any web page, including WeChat articles, into clean Markdown with a local readability pass.
- **[YT Transcript Export](https://microsoftedge.microsoft.com/addons/detail/glplffbabkidmgboinalcdjelenheall)** — Export a YouTube video's subtitles to TXT, Markdown, SRT, or VTT from the video's own subtitle panel.
- **[SessionSnap](https://microsoftedge.microsoft.com/addons/detail/bcikbamcmjeogcpedknmhdhhkjbohpca)** — Save and restore browser sessions across Chrome, Edge, and Firefox, stored locally.
- **[FocusBlock](https://microsoftedge.microsoft.com/addons/detail/kdpeddhiegpfadpjiaieoaeiloebgdhp)** — Local-first website blocker by domain or keyword, with schedules and a focus timer.
- **[Web Highlighter](https://microsoftedge.microsoft.com/addons/detail/highlighter/ooocjgnapglfljdgojdoacjdedpaplhe)** — Multi-color highlighting and inline annotation of web pages, with Weava CSV import and export to JSON, CSV, and Markdown; [project site](https://alapha888.github.io/web-highlighter-site/); [51-second demo](https://youtu.be/WjfKIE33Pwg).
- **[MD Publisher](https://microsoftedge.microsoft.com/addons/detail/md-%E6%8E%92%E7%89%88%E5%8A%A9%E6%89%8B/ggimifkpgpbnpempalpkmnnlplklgkdi)** — Markdown formatting for WeChat Official Accounts, Zhihu, and Juejin (built on doocs/md); [source and web version](https://github.com/alapha888/md-publisher).

## Paid

- **[Web Highlighter Pro](https://alapha888.gumroad.com/l/gnopod)** — $4.49/month Gumroad subscription adding folders, tags, and a 12-color custom palette to the free Web Highlighter Edge extension; the free tier keeps highlighting, notes, search, import, and export unlocked.
- **[Agent Skills Pro](https://alapha888.github.io/agent-skills-pro/)** — 3 advanced skills for multi-agent coordination, codebase mapping, and release notes ($39 one-time).
- **[中文 AI 编程 CLI 工作流包 完整版](https://afdian.com/item/8c9c0932bd7711f19eb852540025c377)** — 10 个中文 command + 3 套项目模板 + 速查表 + 真实演示项目，¥9.90 起（爱发电，付款后 12 小时内私信交付）；免费 Lite 版见上。
- **《Agent Skills 中文实战包》** — 5 个 skill 中文版 + 中文安装指南 + 3 个中文实战案例，¥9.90 起 → [爱发电](https://afdian.com/item/595000f4bd6011f1995a52540025c377)
- **[MD 排版助手 Pro 激活码](https://afdian.com/item/53f63166bdb311f1aa515254001e7c00)** — MD Publisher 扩展的 Pro 版：微信 / 知乎 / 掘金三平台一键打包导出，¥19.90 一次买断（爱发电）。
- **[PubAudit for Windows](https://alapha888.gumroad.com/l/lvodxo)** — $29 one-time Gumroad edition of the free PubAudit CLI above for non-technical users: select a folder, get the verified conversion report, no command line. The conversion engine was verified end-to-end on real Windows CI; the v1 installer is unsigned (SmartScreen warns on first run, SHA-256 published on the product page).
- **[RunnerDriftAudit Pro](https://alapha888.gumroad.com/l/mepra)** — $29 one-time Gumroad edition that scans every repository in a local workspace in one run and writes one combined HTML report (cross-repo summary, per-repo findings, fix checklists); the free single-repo CLI above stays MIT and unlocked.
- **[Code Review + Git Commit Cheat Sheets (Bundle)](https://alapha888.gumroad.com/l/zjayxe)** — Condensed, print-ready PDF + PNG versions of the free code-review and git-commit skills, $19 one-time (Gumroad).

## Templates & practice packs (Gumroad, pay what you want)

- **[AGENTS.md & AI Coding-Agent Workflow Pack](https://alapha888.gumroad.com/l/agents-md-pack)** — 11 AGENTS.md stack templates, a one-line CLAUDE.md shim, 3 Cursor rule examples, 51 workflow prompts and a review checklist, from $9.
- **[Python File & Office Automation Toolkit](https://alapha888.gumroad.com/l/python-automation-toolkit)** — 21 offline scripts for files, PDFs, images, spreadsheets, DOCX and QR codes, each with a dry-run mode, from $9.
- **[SQL Query Debugging Practice Pack](https://alapha888.gumroad.com/l/sql-debug-practice)** — 18 runnable broken queries (fan-out, NULL traps, window frames, date boundaries) on a SQLite dataset with expected-result CSVs, from $7.
- **[Freelancer Finance Kit](https://alapha888.gumroad.com/l/freelancer-finance-kit)** (Excel & Google Sheets), from $9 · **[Etsy & Shopify Seller Profit Calculator](https://alapha888.gumroad.com/l/etsy-shopify-profit-calculator)**, from $12 · **[Job Search Tracker](https://alapha888.gumroad.com/l/job-search-tracker)**, from $7.
- **[Indie Audio Asset License Ledger & Steam Compliance Toolkit](https://alapha888.gumroad.com/l/indie-audio-license-ledger)** — track music/SFX licenses and attribution for a game release, from $7.
- Printable planners & logs, from $5: [Language Study Planner](https://alapha888.gumroad.com/l/language-study-planner) · [Family Reunion Planner](https://alapha888.gumroad.com/l/family-reunion-planner) · [Household Record Location Inventory](https://alapha888.gumroad.com/l/household-record-inventory) · [Jigsaw Puzzle Journal](https://alapha888.gumroad.com/l/jigsaw-puzzle-journal) · [Home Brewing Batch Log](https://alapha888.gumroad.com/l/home-brewing-batch-log) · [Leathercraft Project & Cost Planner](https://alapha888.gumroad.com/l/leathercraft-planner) · [3D Print Filament Journal](https://alapha888.gumroad.com/l/3d-print-filament-journal).

## Validating next (not yet built)

These are waitlist-only concepts. Nothing is for sale and no payment is taken; each will only be built if enough people register interest by its deadline below.

- **[PocketRescue — waitlist](https://alapha888.github.io/pocketrescue-waitlist/)** — Planned offline rescue of exported Pocket archives. Intent price $29 one-time; builds only if 20 people register by 2026-11-10.
- **[PhotoVeil — waitlist](https://alapha888.github.io/photoveil-waitlist/)** — iOS app in development (native Swift/SwiftUI; Android later as a separate native build): on-device bulk EXIF/GPS removal, purpose watermarks for ID or sensitive photos, and HEIC conversion. Waitlist open while the MVP is built; 30 registrations by 2026-10-31 strengthen the case for submitting at the first ready build, below that submission timing is re-reviewed. Indicative price $9.99 one-time (test parameter, no payment taken).
- **[PageScrape Export — waitlist](https://alapha888.github.io/pagescrape-waitlist/)** — Planned browser extension (not yet built): one-click export of list/table data from the page you are viewing to clean CSV/Excel, fully local, with templates for e-commerce products, job postings, and property listings. Intent price $39 one-time; builds only if 20 people register by 2026-11-10, with a first-template ballot.
- **[SnapRedact — waitlist](https://alapha888.github.io/snapredact-waitlist/)** — Planned browser extension (not yet built): local screenshots with one-click auto-redaction of emails, phone numbers, names, amounts and order numbers before sharing, plus searchable PDF export. Intent price $19 one-time; builds only if 20 people register by 2026-11-10, and registrants are asked directly whether built-in Web Capture is already enough.

## Custom work

Custom skill / AI workflow commissions from ¥499, via [Afdian DM](https://afdian.com/a/cb-alerts). Scope is agreed in writing first; a 30% deposit goes through Afdian.

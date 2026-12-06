# Frameworks, libraries and "software + skill" tools — what they are and how they help you

You build apps/tools, build websites, and reverse-engineer apps/tools. Below are the repos from the top-100 list
that are **not plain skills** — they are software you install and run, or libraries you build on. For each: what it is,
and how it fits your work.

Written 6 Dec 2026 from each repo's README. I have **not** installed the software/CLIs below — only their skill files
are in your library. Installing the actual software (npm packages, CLIs) is a separate step I can do when you want.

---

## A. Frameworks & libraries for building apps and websites
*(These are the foundation you write code on. The agent uses them constantly even without a "skill".)*

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 9 | **Next.js** (vercel) | The leading React framework for websites and web apps (pages, routing, server rendering, APIs). | Your default for building a real website or web app, not a static page. The included skills help the agent optimize bundles, caching and performance. |
| 10 | **shadcn/ui** | Copy-paste React UI components you own and restyle (built on Radix + Tailwind). | Fastest way to get good-looking buttons, forms, dialogs, menus into an app. You own the code, so it's easy to customize. |
| 19 | **Material UI (MUI)** | A large, mature React component library (Google's Material Design). | Alternative to shadcn when you want a complete, battle-tested component set out of the box. Skills cover theming, styling, Next.js setup. |
| 92 | **Redux Toolkit** | The standard way to manage shared state in a React app. | Use when an app gets complex (many screens sharing data, server caching with RTK Query). Skills help design slices, selectors and data fetching. |
| 60 | **Turborepo** | A build system for monorepos (many apps/packages in one repo). | Use when one project grows into several packages that share code. Speeds up builds and tests. |
| 86 | **Portless** (vercel-labs) | Gives local dev servers clean names like `myapp.localhost` instead of `localhost:3000`. | Small convenience when you run several dev servers at once. |
| 31 | **Remotion** | Make videos with React code (render MP4s programmatically). | Turn a website or data into promo/launch videos in code. Pairs with the video skills. |
| 77 | **GSAP** (greensock) | The professional JavaScript animation library. | For serious scroll and motion animation on websites. Pairs perfectly with scroll-craft. |

## B. Browser automation & testing tools
*(Software that drives a real browser — the core tooling for testing sites AND for reverse-engineering web apps.)*

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 14 | **browser-use** | An open-source agent that performs tasks in a real browser by writing Python. | "Go do this on the web for me." Good for automating flows and for probing how a web app behaves. |
| 43 | **agent-browser** (vercel-labs) | A fast Rust CLI that gives the agent a browser, one command at a time (reads pages as text). | Lightweight, token-cheap browser control. Great for scripted navigation and scraping. |
| 80 | **playwright-cli** (microsoft) | Microsoft's Playwright as a command-line tool with skills. | The industry standard for end-to-end browser testing. Use to test your own sites across browsers. |
| 38 | **chrome-devtools-mcp** (Google Chrome) | Connects the agent to a live Chrome's DevTools (network, performance, console). | **Key for reverse-engineering web apps:** watch the real network calls, inspect requests, measure performance. Official from Google. |

## C. Security & reverse-engineering tools
*(For your reverse-engineering and for testing your own apps. Authorized use only.)*

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 26 | **cloudflare/security-audit-skill** | A structured skill that audits *your own* code for vulnerabilities in 6 phases. | Safest first step: check an app you're building before you ship it. Proven inside Cloudflare. |
| 30 | **Strix** (usestrix) | Autonomous AI "pentesters" that run your code, find vulnerabilities, and prove them. Hooks into CI/GitHub Actions. | Deep security testing of an app you own. Can scan every pull request. (Separate software to install.) |
| 52 | **Claude-BugHunter** | 85 bug-bounty skills + 681 patterns from disclosed reports (now in your library). | A huge methodology library for finding and understanding vulnerabilities — directly useful for reverse-engineering. |
| 51 | **Anthropic-Cybersecurity-Skills** | 818 security skills across 34 areas. ⚠️ *Not* made by Anthropic despite the name. | Broad reference for both offensive and defensive techniques. |
| 89 | **Claude-Red** | Offensive "red team" skills. | For authorized red-team work and CTF practice only. |

> ⚠️ **About the security skills:** the install pulled in a very large set of offensive skills (SQLi, XSS, cloud attacks,
> wifi, mobile red-team, C2 frameworks, etc.). These are legitimate for **testing systems you own or are authorized to
> test**. Using them against systems you don't own is illegal. Tell me if you'd rather I move the aggressive ones out of
> the active set and into the library.

## D. Reverse-engineering specific
*(Directly matching "I reverse-engineer tools or apps".)*

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 21 | **Understand-Anything** (Egonex-AI) | Turns a codebase into an interactive knowledge graph of every file and function. | Drop in an unfamiliar or decompiled codebase and get a map of how it fits together. |
| 97 | **universal-modder** (rehan-remade) | Skills + tools + CLI to find a PC game's engine, read its real code, and build mods. | A full reverse-engineering + modding workflow (library has `mod-any-game`, `game-recon`, `blitz3d-decomp`, `port-a-mod`). |
| 78 | **OpenMotion** / **hyperframes** (#20) / **video-shotcraft** (#73) | Video tools that "recreate" a reference video by rebuilding it shot by shot in code. | The same recreate-from-a-reference mindset, applied to video. |
| — | *(in library)* **reverse-engineering**, **reverse-any-video**, **reverse-engineer-marketing** | Standalone method skills now active. | General reverse-engineering playbooks. |

## E. Agent-management / runtime software
*(Software for running and coordinating coding agents — useful once you run many builds at once.)*

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 7 | **Orca** (stablyai) | Bots inside your IDE: ask in Slack/Linear/GitHub, get a tested PR back. | Delegate tasks and review later. Runs on your own Claude Code/Codex. |
| 22 | **T3 Code** (pingdotgg) | One control panel for your coding agents, with phone approval. | Start work at your desk, approve the next step from your phone. |
| 44 | **herdr** | A terminal runtime that keeps agents running after disconnect and flags the stuck one. | For running many agents over SSH without losing work. |
| 54 | **context-mode** (mksglu) | Keeps big tool outputs out of the agent's context window (local, free). | Saves tokens and keeps long sessions sharp. |
| 12 | **caveman** | Makes the agent "say less, read less" to cut token cost. | Lower cost per task. |
| 16 | **paperclip** / 24 **deer-flow** / 61 **nanoclaw** | Orchestration platforms for teams of agents in containers. | For running fleets of agents; heavier setup. |

## F. Data / connectivity tools

| # | Name | What it is | How it helps you |
|---|---|---|---|
| 63 | **OpenSEO** (every-app) | Open-source SEO data (keywords, backlinks); pay-as-you-go or $10/mo hosted. | Cheap SEO data for your sites and your clients'. |
| 83 | **memU** (NevaMind-AI) | Long-term memory for agents, shared across sessions/devices. | The agent remembers your projects over time. Needs a memu.so API key. |
| 81 | **Skill_Seekers** | Turns docs, repos, PDFs, videos into new skills. | Build your *own* skills from any tool's documentation. |
| 58 | **googleworkspace/cli** / 79 **larksuite/cli** | Official CLIs for Google Workspace / Lark, with skills. | Let the agent work with Drive, Gmail, Calendar, etc. |
| 69 | **text-to-cad** (earthtojake) | Design physical products (CAD) with AI. | If you ever move into hardware/product design. |
| 88 | **Arize Phoenix** | Observability for AI apps (tracing, evals, prompt testing). | If you build your own AI-powered features and need to debug them. |

---

## How to use the library (the ~8,400 skills I did NOT activate)

Everything is at `/home/user/skills-library/`. To find and turn on more:

**Search by keyword** (name + description):
```
grep -i "KEYWORD" /home/user/skills-library/CATALOG.tsv
```
The 4th column is the folder path. **To activate one**, copy its folder into `~/.claude/skills/`:
```
cp -r "<that folder>" ~/.claude/skills/<short-name>
```
Just tell me the topic and I'll do it.

## ⚠️ Important caveats
- **This is a cloud container. It resets.** Both `~/.claude/skills/` and the 4.4 GB library are **temporary** and will be
  wiped on the next reset. To keep any of this, we must commit it to a GitHub repo. Say the word and I'll set that up.
- **966 active skills is a lot.** It can slow the agent's skill-picking and cause name clashes. If you notice that, I can
  trim the active set down to a focused core and leave the rest in the library.
- **I installed skill files, not the software in sections A–F.** Want me to actually install any of the real tools
  (Next.js, Playwright, browser-use, Strix, etc.)? Name them and I will.

# Deep research — the 45 agent-skill repos with 50,000+ stars

Prepared 6 Dec 2026. For each repo I went past the README and into the actual skill files in `library/`:
I pulled the real skill inventory, measured how detailed the skills are (average `SKILL.md` length is a rough
"depth" signal), and judged each against **your** goals: building apps / tools / agents, design & restyling,
animation & motion graphics, websites, and reverse-engineering.

**Legend**
- ✅ **Active** = already turned on in this repo's `.claude/skills/`
- 📥 **In library** = present under `library/`, not turned on
- Depth = average lines per `SKILL.md` (≈ how much real procedure is inside; ~30 = thin, ~300 = deep)

---

## Tier 1 — Build directly on these (apps / tools / agents)

### 3. affaan-m/ECC — 317k⭐ · 309 skills · depth ~276 · ✅ core active, 📥 full in library
"Everything Claude Code." The single most complete engineering system on the list. Real contents include
`agent-harness-construction` (design an agent's tools/action-space for higher task completion),
`agent-architecture-audit`, `agent-security-hardening`, `agent-eval` (benchmark agents head-to-head),
`agentic-os` (persistent multi-agent OS on Claude Code), plus deep per-stack skills (`react-patterns`,
`nextjs-turbopack`, `fastapi-patterns`, `django-*`, `kubernetes-patterns`, `terraform-patterns`).
**For you:** this is the backbone for building agents and production apps. The agent-* skills are exactly
what you want when you build your own agents. **Verdict: your primary toolkit.** (Heavy — many skills; fine
because it's curated by de-dup.)

### 2. obra/superpowers — 333k⭐ · 12 skills · depth ~209 · ✅ active
A tight, high-quality development *discipline*: `test-driven-development`, `systematic-debugging`,
`writing-plans`, `executing-plans`, `requesting/receiving-code-review`, `dispatching-parallel-agents`,
`using-git-worktrees`, `verification-before-completion`. Small but each is deep and triggers automatically.
**For you:** the "do it properly" layer over everything else — keeps the agent from cutting corners while
building your apps. **Verdict: keep on always.**

### 1. mattpocock/skills — 340k⭐ · 38 skills · depth ~? · ✅ core active
Senior-engineer workflow by a well-known TypeScript educator: `code-review`, `codebase-design`
(deep-module design), `domain-modeling`, `diagnosing-bugs`, `grilling`/`grill-me` (stress-test a plan),
`handoff`/`chief-of-staff` (carry work across sessions), `git-guardrails` (block dangerous git).
**For you:** great for keeping app codebases clean and plans sharp. **Verdict: keep on.**

### 4. DietrichGebert/ponytail — 205k⭐ · 6 skills · depth ~? · ✅ active
"Smallest change that fully solves the task." `ponytail` (lazy-senior-dev mode), `ponytail-audit`
(whole-repo bug/security/dead-code audit), `ponytail-review`, `ponytail-debt`. Benchmarked to cut code and
cost. **For you:** keeps your builds lean and cheap. **Verdict: keep on; pairs well with superpowers.**

### 42. bmad-code-org/BMAD-METHOD — 56k⭐ · 57 skills · depth ~30 (dispatcher style) · ✅ core active
A full "agile AI development" team: named specialist agents — `bmad-agent-pm` (PRD), `bmad-agent-architect`,
`bmad-agent-dev`, `bmad-agent-ux-designer`, `bmad-agent-po`, plus `bmad-build`, `bmad-code-review`,
`bmad-brainstorming`. Short SKILL files because they're role dispatchers that pull in bigger workflows.
**For you:** use when a project is big enough to want specs, architecture and UX treated as separate roles.
**Verdict: keep for larger builds; overkill for quick tasks.**

### 32. code-yeongyu/oh-my-openagent — 71k⭐ · 36 skills · ✅ core active
Power-user multi-model setup: `debugging` (hypothesis-driven loop), `hyperplan` (adversarial multi-agent
planning), `frontend`, `lsp` (language-server diagnostics), `init-deep` (build an AGENTS.md knowledge base),
`mass-ulw` (dependency-ordered parallel work). **For you:** strong planning/debugging muscle for complex
agent work. **Verdict: keep; some skills assume the OMO/Codex runtime.**

### 16. paperclipai/paperclip — 119k⭐ · 77 skills · 📥 in library (not active)
An orchestration platform for *teams* of agents: `channels-queues-and-workflows`, `company-creator`
(scaffold an agent team), `create-connector`, `create-agent-adapter`, E2E eval runners. Many skills assume
the Paperclip app/runtime. **For you:** relevant only if you run fleets of agents as a product.
**Verdict: library; revisit if you build multi-agent products.**

---

## Tier 2 — Design, restyling, UI quality

### 15. pbakaus/impeccable — 122k⭐ · 1 orchestrator skill (+1459 files) · ✅ active
The anti-slop design bar. One `impeccable` skill that designs, redesigns, critiques, `audit`s and polishes
frontends, backed by a huge reference set (themes, checks). **For you:** the go-to to make any site look
designed, not AI-generated, and to audit an existing one. **Verdict: keep on — top design pick.**

### 11. Leonxlnx/taste-skill — 125k⭐ · 1 skill · depth ~381 (very deep) · ✅ active
`design-taste-frontend`: builds company websites at "figma.com / x.ai" level with real archival photos.
The deepest single design skill here (381 lines + 1631 files of references). **For you:** premium website
builds; pairs with scroll-craft. **Verdict: keep on — top website pick. Needs Chrome + Node 22 for its scripts.**

### 37. emilkowalski/skills — 63k⭐ · 21 skills · depth ~190 · ✅ active
The best **animation / motion** set, by an ex-Vercel/Linear designer: `animate`, `animate-expo` (RN/Expo),
`animation-performance`, `animation-vocabulary`, `apple-design` (fluid, physical motion), `choreograph`,
`gestures`, `fix-layout-shift`, `improve-animations`, `ask-sonner`. **For you:** exactly your "animations /
motion graphics" ask, for real web/app UI. **Verdict: keep on — top motion pick.**

### 6. nextlevelbuilder/ui-ux-pro-max-skill — 159k⭐ · 4 skills · ✅ active
`ui-ux-pro-max` (design intelligence for web/mobile/desktop), `ui-styling` (shadcn + Tailwind),
`banner-design`, `slides`. Has a Design-System Generator. **For you:** quick, broad UI/UX direction and a
generated design system. **Verdict: keep on.**

### 13. addyosmani/agent-skills — 122k⭐ · 25 skills · depth ~280 · ✅ active
Production engineering gates by a Google Chrome lead: `frontend-ui-engineering`, `accessibility-engineering`,
`api-and-interface-design`, `code-review-and-quality`, `debugging-and-error-recovery`,
`constraint-driven-development`, `context-engineering`, `ci-cd-and-automation`. **For you:** high-quality
frontend + the engineering rigor around it. **Verdict: keep on.**

### 34. Nutlope/hallmark — 67k⭐ · 1 skill (0 parsed name) · ✅ active
50-theme design system that "refuses to look AI-generated," lints the result in a real browser. **For you:**
alternative design floor to impeccable; good for picking a finished look fast. **Verdict: keep on.**

### 19. mui/material-ui — 99k⭐ · 6 skills · ✅ active (library skills)
`material-ui-theming`, `-styling`, `-nextjs`, `-tailwind`, `-review`. The library itself is the component set.
**For you:** when you want a complete, ready component system instead of hand-building. **Verdict: keep;
install the `@mui/material` package when a project uses it.**

### 10. shadcn-ui/ui — 130k⭐ · 2 skills · ✅ (shadcn skill active)
The copy-paste React component library everyone builds on (Radix + Tailwind). **For you:** fastest path to
good components you own and restyle. **Verdict: use as a dependency in app builds.**

---

## Tier 3 — Reverse-engineering (your RE work)

### smartworldarafath/REA_Skill — "REA" · 542 skills · depth ~202 · ✅ installed (429 new) + 📥 in library
Your "REA repo." Reverse-Engineer-Anything core: `reverse-engineer-anything`, `rea-binary-disassembly`
(PE/ELF/Mach-O), `rea-mobile-app-recovery` (APK/IPA), `rea-web-bundle-recovery` (Webpack/Vite/WASM/Electron),
`rea-firmware-iot-extension`, `rea-protocol-api-recovery`, `rea-full-code-recovery`, `rea-database-storage-recovery`,
`rea-game-asset-recovery`, plus `apktool`, `gtfobins`, the PayloadsAllTheThings set, and bundled copies of
claude-red, Understand-Anything, impeccable, taste, superpowers. **For you:** the centerpiece for reversing
apps/tools. **Verdict: installed and active.** Authorized targets only.

### 21. Egonex-AI/Understand-Anything — 95k⭐ · 9 skills · ✅ active
`understand` (codebase → interactive knowledge graph), `understand-chat`, `understand-diff` (analyze a PR/diff
and its risks), `understand-explain`, `understand-figma`, `understand-onboard`. **For you:** drop an unfamiliar
or decompiled codebase in and get a map of how it fits — a natural partner to REA. **Verdict: keep on.**

### 26. cloudflare/security-audit-skill — 82k⭐ · 1 skill · ✅ active
`security-audit`: structured vulnerability review of your own code. **For you:** safest first pass on an app
you're shipping; also a lens when reversing. **Verdict: keep on.**

### 30. usestrix/strix — 79k⭐ · 9 skills · ✅ active
Autonomous AI pentesters: `penetration-testing-with-strix`, `api-security-testing`,
`find-security-vulnerabilities-in-code`, `owasp-top-10-testing`, `ci-security-scanning-with-strix`,
`fix-security-vulnerabilities-with-strix`. Needs the Strix software to run live. **For you:** deep testing of
apps you own; proves issues with working PoCs. **Verdict: keep skills; install Strix software when needed.**

---

## Tier 4 — Browser automation & web tooling (testing + RE of web apps)

### 14. browser-use/browser-use — 122k⭐ · 6 skills · ✅ active
`browser-use` (CDP browser control: automation, scraping, screenshots), `qa` (score a site 1–5), `cloud`,
`remote-browser`, `open-source`. **For you:** automate and probe web apps. **Verdict: keep; install the
`browser-use` package to run it.**

### 38. ChromeDevTools/chrome-devtools-mcp — 60k⭐ · 8 skills · ✅ active
Official Google: `chrome-devtools`, `a11y-debugging`, `cookie-debugging`, `debug-optimize-lcp`,
`memory-leak-debugging`, `inspect-in-devtools`. **For you:** watch a web app's real network/console/perf —
**key for reverse-engineering web apps** and for tuning your own. **Verdict: keep on.**

### 43. vercel-labs/agent-browser — 55k⭐ · 13 skills · ✅ active
Fast CLI browser for agents. Notable: **`derive-client`** — *reverse-engineer a site's internal API by
recording traffic to a HAR, then generate a client/CLI*. Also `dogfood` (QA a web app), `electron` (drive
desktop apps), `webmcp-gen`, `vercel-sandbox`. **For you:** `derive-client` is directly a web-app RE tool.
**Verdict: keep on; install `agent-browser` to run it.**

### 7. stablyai/orca — 158k⭐ · 12 skills · ✅ active
IDE bots that return tested PRs: `orca-cli`, `orca-computer-use` (drive a local app GUI),
`orca-emulator` / `orca-emulator-android` (iOS/Android simulators), `jira-tickets`, `linear-tickets`,
`orchestration`. Mostly needs the Orca app. **For you:** useful if you adopt Orca; emulator control helps
mobile-app work. **Verdict: keep skills; needs Orca software.**

### 17. Panniantong/Agent-Reach — 117k⭐ · 1 skill · ✅ active
`agent-reach`: read X, Reddit, YouTube (transcripts), Bilibili, GitHub, V2EX, Xiaohongshu, stock quotes.
Needs its CLI + an API key. **For you:** gives an agent reach into sites it can't normally read — research
and scraping. **Verdict: keep; configure the CLI to use it.**

---

## Tier 5 — Diagrams, video, docs (supporting your products)

### 18. tt-a1i/archify — 103k⭐ · 5 skills · ✅ active
`archify` (validated architecture/sequence/ERD/flow diagrams as interactive HTML), `simplify-codebase`,
`test-value`, `archify-review`. **For you:** explain and document your systems; onboarding visuals.
**Verdict: keep on.**

### 29. cathrynlavery/diagram-design — 79k⭐ · 1 skill · ✅ active
`diagram-design`: branded diagrams (54 types) as one HTML+SVG file in your colors. **For you:** the
best-looking diagrams for docs/decks. **Verdict: keep on.**

### 31. remotion-dev/remotion — 77k⭐ · 83 skills · depth ~75 · ✅ core active
Make videos in React code. Most of the 83 skills are for *developing Remotion itself* (`add-effect`,
`add-cli-option`, release tooling); the useful-to-you ones are `remotion-video-creation`, `remotion-captions`,
`remotion-render`, `remotion-studio`. **For you:** turn sites/data into promo videos. **Verdict: keep the
creation skills; it's also a library you install per project.**

### 20. heygen-com/hyperframes — 96k⭐ · 12 skills · ✅ core active
Branded motion-graphics video "blocks": `glass-shard-title`, `code-slice-hero`, `cuboid-carousel`,
`frost-sequence-camera-orbit`, `captions-overlay`, `changelog-video`. **For you:** launch/promo motion
graphics — overlaps your "motion graphics" ask. **Verdict: keep on.**

### 25. OpenMontageInc/OpenMontage — 85k⭐ · 80 skills · 📥 in library
Full agentic video production: `ai-video-gen`, `avatar-video`, `3d-asset-generation`, `d3-viz`, TTS/ASR,
many provider gateways (HeyGen, fal, Atlas, Azure). Most need API keys/the OpenMontage app. **For you:**
heavy video pipeline; only if video becomes a product line. **Verdict: library.**

### 5. anthropics/skills — 204k⭐ · 15 skills · ✅ active (most were built-in)
Official: `pptx`, `docx`, `xlsx`-adjacent, `canvas-design`, `web-artifacts-builder`, `mcp-builder`,
`skill-creator`, `brand-guidelines`, `algorithmic-art`, `claude-api`. **For you:** `mcp-builder` and
`skill-creator` matter for building tools/agents; the doc skills for deliverables. **Verdict: keep on.**

---

## Tier 6 — Marketing, growth, career, research (adjacent to your work)

### 36. coreyhaines31/marketingskills — 64k⭐ · 30 skills · depth ~309 (deep) · ✅ active
Conversion-grade marketing: `ads`, `ad-creative`, `cold-email`, `conversion-tracking`, `copy-editing`,
`customer-research`, `launch`, `free-tools`, `emails`, `competitors`. **For you:** market and sell the apps
you build. **Verdict: keep on — your marketing layer.**

### 27. mvanhorn/last30days-skill — 81k⭐ · 1 skill · ✅ active
`last30days`: ranked social search of the past 30 days. **For you:** trend/market research. **Verdict: keep.**

### 23. career-ops-hq/career-ops — 86k⭐ · 1 skill · ✅ active
`career-ops`: evaluate job offers, generate CVs, scan portals. **For you:** only if job-hunting. **Verdict:
harmless; ignore unless needed.**

### 35. ayghri/i-have-adhd — 64k⭐ · 1 skill · ✅ active
`i-have-adhd`: answers lead with the next action, numbered steps, no filler. **For you:** clearer replies for
anyone. **Verdict: keep if you like terse output.**

### 33. shanraisshan/claude-code-best-practice — 69k⭐ · 9 skills · ✅ active
Mostly a *learning* repo (presentation + sample time/weather skills). **For you:** reference, not a tool.
**Verdict: low value as active skills; keep the docs.**

### 24. bytedance/deer-flow — 86k⭐ · 32 skills · ✅ core active
ByteDance "super agent": `deep-research`, `consulting-analysis`, `data-analysis`, `chart-visualization`,
`frontend-design`, `engineer-system-change`, `find-skills`. **For you:** strong research + data-analysis +
a frontend-design skill. **Verdict: keep the research/data/frontend skills.**

### 39. Imbad0202/academic-research-skills — 59k⭐ · 3 skills · ✅ active
`academic-paper` (12-agent writing pipeline), `academic-pipeline`, `sr-screener`. **For you:** only for
formal papers. **Verdict: ignore unless writing research.**

### 40. K-Dense-AI/scientific-agent-skills — 59k⭐ · 105 skills · 📥 in library
177 science skills (bioinformatics, chemistry, physics, astronomy). **For you:** out of scope. **Verdict:
library only.**

### 41. obsidianmd/obsidian-skills — 56k⭐ · 7 skills · ✅ active
`obsidian-cli`, `obsidian-markdown`, `json-canvas`, `defuddle` (HTML→clean Markdown). **For you:** useful if
you keep notes in Obsidian; `defuddle` is a handy general tool. **Verdict: keep.**

---

## Tier 7 — Catalogs, cost, misc (not primary tools)

### 44. herdrdev/herdr — 54k⭐ · 4 skills · ✅ active
Runtime for running many agents; skills are mostly for maintaining herdr itself. **Verdict: keep skills;
needs herdr software.**

### 22. pingdotgg/t3code — 90k⭐ · 30 skills · ✅ core active
Control plane for coding agents; most skills maintain the T3/Alchemy codebase (`alchemy-provider`,
`effect-development`, `bundle-analysis`). **For you:** niche unless you use that stack. **Verdict: library-ish;
a few general ones (`audit`, `launch-video`) are fine.**

### 12. JuliusBrussee/caveman — 125k⭐ · 22 skills · ✅ core active
Token/cost reduction: `caveman` (terse mode), `caveman-compress`, `caveman-review`, `cavecrew`. Several need
the Caveman Cloud gateway. **For you:** cut costs on long builds. **Verdict: keep `caveman`/`compress`/`review`.**

### 28. ComposioHQ/awesome-claude-skills — 81k⭐ · 863 skills · 📥 in library
A catalog: ~863 "<app> Automation" skills that call tools via Composio's MCP gateway (Ahrefs, Apollo, Attio,
Stripe, Notion, etc.). Each needs a Composio account/connection. **For you:** a menu of SaaS integrations to
pull from on demand. **Verdict: library; activate individual ones when you connect that app.**

### 45. sickn33/agentic-awesome-skills — 50k⭐ · 3,354 skills · 📥 in library
The largest catalog here (includes `2d-games`, `3d-web-experience`, `3d-ui`, security, business, etc.). Too
big to activate wholesale. **For you:** a deep well to search — e.g. its game/3D-web skills. **Verdict:
library; pull specific skills via CATALOG.tsv.**

### 8. anthropics/claude-code — 158k⭐ · 0 skills
The Claude Code tool itself, not a skill pack. **Verdict: n/a (you're using it).**

### 9. vercel/next.js — 143k⭐ · 31 skills (repo-maintenance) · ✅ core active
The Next.js framework. Its 31 skills are for *developing Next.js itself* (`backport-pr`, `next-bundle-optimizer`,
`next-cache-components-adoption`, `next-dev-loop`). A few (`next-performance`, `next-bundle-optimizer`) help
tune your own Next apps. **For you:** the framework is your main website/app foundation. **Verdict: use as a
dependency; keep the perf skills.**

---

## Bottom line for your work

| Your goal | Lead repos (all active) |
|---|---|
| **Build agents** | ECC (agent-* skills), superpowers, oh-my-openagent, anthropics `mcp-builder`/`skill-creator` |
| **Build apps/tools** | ECC stack skills, Next.js, shadcn, MUI, addyosmani, mattpocock, bmad |
| **Design & restyle** | impeccable, taste-skill, hallmark, ui-ux-pro-max, addyosmani frontend, material-ui |
| **Animation / motion** | emilkowalski (animate/apple-design/gestures), GSAP suite, hyperframes, motion-* |
| **Websites** | taste-skill, impeccable, Next.js, scroll-craft, web-design-guidelines |
| **Reverse-engineering** | REA_Skill, Understand-Anything, agent-browser `derive-client`, chrome-devtools, strix, cloudflare security-audit |
| **Market the product** | marketingskills, last30days, deer-flow research |

**Software still to install (skills are active, the tools are not):** Strix, browser-use, agent-browser,
Agent-Reach CLI, Orca, herdr, Remotion/Next/MUI as per-project packages. Tell me which and I'll install them.

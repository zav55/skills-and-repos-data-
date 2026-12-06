# Operating procedure for this workspace

This repository carries a large, categorized skill library. When this repo is attached to a session,
its `.claude/skills/` load automatically. Follow this procedure on **every** task so the right skills
are used and overlapping ones don't collide.

## Before starting any non-trivial task — "check, plan, then work"

1. **Classify the request** into one or more of the categories in `SKILLS-INDEX.md`
   (e.g. *Reverse engineering*, *Agents — build & orchestrate*, *Design/UI*, *Animation & motion*,
   *Frontend/web app dev*, *Security*, *Marketing*, …).

2. **Check the skills first.** Open `SKILLS-INDEX.md`, go to the matching category section(s), and pick the
   **2–5 most relevant skills** by name. If nothing fits, search the full library: `grep -i "<keyword>" CATALOG.tsv`
   (column 4 is the folder path under `library/`), and copy the chosen skill into `.claude/skills/<name>/`.

3. **Resolve overlaps deliberately.** Several skills cover similar ground (e.g. multiple design or
   code-review skills). Do **not** load several at once blindly — choose the single best fit per sub-task using
   this order of preference:
   - Reverse engineering → `REA_Skill` (`reverse-engineer-anything`, `rea-*`), then `Understand-Anything`.
   - Design / restyle → `impeccable`, `taste` (`design-taste-frontend`), `hallmark`, `ui-ux-pro-max`.
   - Animation / motion → `emilkowalski` (`animate`, `apple-design`, `gestures`), then `gsap-*`.
   - Build agents → `ECC` (`agent-*`), `superpowers`, `mcp-builder`.
   - Code discipline → `superpowers` + `ponytail` (lean) over ad-hoc review skills.
   - Web app build → `Next.js` + `shadcn`/`material-ui` + `addyosmani` frontend.
   If two skills still tie, prefer the one from the higher-ranked source repo (see `repos.txt`).

4. **Ask before building (big tasks / new features / new builds).** When the task is large —
   building an app/site/tool, adding a feature, a design/restyle, a reverse-engineering job, or any
   multi-step change — do **not** start blind. First surface the open questions the chosen skills care
   about and ask them, then wait for answers. Pull the questions from what the skills need, e.g.:
   - **Scope & goal:** what exactly should exist when done, and what's explicitly out of scope?
   - **Stack & constraints:** framework/tools to use or avoid, existing code to fit into, deadlines.
   - **Design/brand:** look & feel, references, brand colors/fonts, light/dark (design & animation skills).
   - **Data & integrations:** APIs, keys, auth, databases, third-party services.
   - **Target & authorization (RE/security):** confirm the target is owned or you're authorized to test it.
   Ask the 2–5 questions that actually change the outcome — skip anything with an obvious default (say the
   default and move on). For trivial or fully-specified tasks, skip the questions.

5. **State the plan before working.** After questions are answered (or if none were needed), begin the
   reply with a short block:
   ```
   Category: <category>
   Skills: <skill-a>, <skill-b>  (+ why each)
   Plan: <3–6 numbered steps>
   ```
   Then invoke the chosen skills and execute. Keep it brief — this is a lead-in, not an essay.

6. **Security & RE skills are for authorized targets only** (your own apps, or systems you're permitted to
   test). If a task would use an offensive/RE skill against something unowned, stop and ask.

## Where things live
- `SKILLS-INDEX.md` — every active skill, grouped into 18 categories. **Read this first.**
- `.claude/skills/` — the active skills (auto-loaded).
- `library/<owner_repo>/` — the full set (9,300+) from 101 source repos; not auto-loaded.
- `CATALOG.tsv` — searchable index of the whole library (`name` ⇥ `repo` ⇥ `description` ⇥ `path`).
- `guides/` — the research write-ups (top-100 overview, frameworks/tools, deep-dive on 50k+ repos).
- `repos.txt` — the source repos in rank order.

## Keep it fast
Skip this procedure for trivial one-liners (a quick question, a tiny edit). Use it whenever a task is big
enough that picking the right skill changes the outcome — building, designing, reversing, auditing, or
marketing work.

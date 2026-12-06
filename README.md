# skills-and-repos-data

An archive of agent skills collected from the **top 100 agent-skill GitHub repositories** (ranked by stars,
snapshot taken 6 Dec 2026), plus guides explaining what each repository is and how to use them.

Saved here so it survives Claude Code cloud-session resets.

## What's in here

| Path | What it is |
|---|---|
| `guides/top-100-agent-skills-guide.md` | What each of the 100 repositories is, sorted into 12 groups, with recommendations. |
| `guides/frameworks-and-tools-explained.md` | The frameworks, libraries and install-and-run tools from the list, grouped by use. |
| `CATALOG.tsv` | Searchable index of every skill: `name` ⇥ `source repo` ⇥ `description` ⇥ `path in library/`. |
| `repos.txt` | The 100 source repositories (owner/name), in star-rank order. |
| `.claude/skills/` | ~966 skills that were turned on (de-duplicated across repos). Drop into `~/.claude/skills/`. |
| `library/` | The full set: all skills from all 100 repos (~9,300 unique, ~19,000 files), organized by `owner_repo/`. |

| `CLAUDE.md` | Operating procedure: check skills → plan → work. |
| `SKILLS-INDEX.md` | All active skills grouped into 18 categories. |

## How to use it

### Turn on the curated active set
```bash
cp -r .claude/skills/* ~/.claude/skills/
```

### Find and turn on more from the library
```bash
grep -i "KEYWORD" CATALOG.tsv          # column 4 is the folder path
cp -r "library/<owner_repo>/<...>/<skill>" ~/.claude/skills/<short-name>
```

## Notes
- `.git` folders from the original clones were removed, so these are plain files (no nested repos).
- Skills are copyright their original authors; see each `library/<owner_repo>/` for its own LICENSE.
- Many are **security / offensive** skills — for systems you own or are authorized to test only.
- This is a snapshot; source repos keep changing. Re-clone from `repos.txt` to refresh.

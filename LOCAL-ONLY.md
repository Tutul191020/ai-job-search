# Local-only files (this repo is public)

This repo is a **public working copy** of [AI Job Search](https://github.com/ai-job-search-dev/ai-job-search).
The framework and tooling are public. Your personal data is not.

The split is enforced by `.gitignore`. Two files are tracked upstream but
ignored here, because they are where `/setup` writes your identity:

| Local (ignored, never pushed) | Public template (committed) |
|---|---|
| `CLAUDE.md` | `CLAUDE.example.md` |
| `.claude/skills/job-scraper/search-queries.md` | `.claude/skills/job-scraper/search-queries.example.md` |

Also local-only: `documents/cv/`, `documents/linkedin/`, `documents/diplomas/`,
`documents/references/`, `documents/projects/`, `documents/applications/`,
`documents/postings/`, `job_search_tracker.csv`, `job_scraper/seen_jobs.json`,
`company_research/*.json`, `reports/`.

## After a fresh clone

```bash
cp CLAUDE.example.md CLAUDE.md
cp .claude/skills/job-scraper/search-queries.example.md \
   .claude/skills/job-scraper/search-queries.md
```

Then run `/setup` to populate them. Both copies are ignored, so your real
profile never reaches GitHub.

## If you ever see your profile in `git status`

That means the ignore rule stopped matching. **Do not commit.** Fix the rule
first, then check history:

```bash
git log --oneline -- CLAUDE.md            # should be empty
git grep -l -E "your-email|your-phone"    # should be empty
```

If a personal commit did land, rewrite it before pushing:

```bash
git reset --soft HEAD~1
git restore --staged .
git commit -m "sanitized"
git push --force
```

## Upstream updates

`origin` is this public repo; `upstream` is the original project.

```bash
git fetch upstream --tags
python3 tools/check_upstream_updates.py   # preview which personalized files a merge touches
```

Keep `CLAUDE.md` and `search-queries.md` out of any merge conflict by leaving
them ignored — the `.example` files carry upstream's changes instead.

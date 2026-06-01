# WORKFLOW

The git workflow I'm following for this project. Written for myself —
public so anyone reading the repo knows how to read the commit log.

## The shape of the commitment

Per [PLAN.md](./PLAN.md):

- **2 hours every weekday morning** (5 sessions / week)
- **One 4-hour Saturday morning block** (1 session / week)
- **15-minute Sunday-evening reflection**
- 26 weeks total, ~330 hours

That maps to roughly **6 commits per week × 26 = 150+ commits over the
project**, plus the Sunday reflection commits. The commit log is the
record of what actually happened.

## Commit-message convention

```
week N day M: <what I did>
```

Short, opinionated, no body unless the change deserves explanation.
Examples:

```
week 1 day 1: scaffold floe, README, LICENSE, PLAN
week 3 day 2: load MSMARCO embeddings into memory, brute-force scan
week 5 day 4: HNSW single-layer, neighbor selection working
week 7 day 1: design on-disk index format, write before/after layout doc
```

For the Sunday reflections, prefix with `reflection:` and put the actual
text in the commit body:

```
reflection: week 4
```

For the monthly public posts:

```
post: month 1 — what I shipped
```

## Daily flow (every weekday morning)

```bash
cd /path/to/floe

git status                          # what state am I in
git pull --rebase                   # if working from multiple machines

# ... 2 hours of work ...

git status                          # see what changed
git diff                            # review my own work
git add -A                          # stage everything
git commit -m "week N day M: <what I did>"
git push                            # always push at end of session
```

The push at the end of every session is non-negotiable. It's how the
streak becomes visible on the green-square contribution graph, which is
itself a self-accountability mechanism.

## Saturday morning block (4 hours)

Same as daily flow, but typically with a more substantial commit (or a
small series of commits if the work splits naturally). Use this block
for things that don't fit a 2-hour slot: reading a paper end-to-end,
designing a file format, refactoring, writing a blog post draft.

## Sunday-evening reflection (15 min)

Open a new commit explicitly:

```bash
echo "" >> reflections/week-N.md   # start the file if missing
$EDITOR reflections/week-N.md      # write the three answers
git add reflections/week-N.md
git commit -m "reflection: week N"
git push
```

The three questions I answer (from the plan):

1. What did I ship this week? (Specific. Commits, lines, completed tasks.)
2. What did I learn this week? (Technical, but also about myself, the field, the work.)
3. What's the one most important thing for next week?

## When I make a mistake

```bash
# Last commit had a typo, NOT yet pushed
git commit --amend                  # edit message or add forgotten files

# I committed something I shouldn't have, NOT yet pushed
git reset --soft HEAD~1             # undo commit, keep changes staged
# fix things, re-commit

# I pushed something embarrassing
# don't force-push to main on a public repo. Add a follow-up commit.
```

I will **not** force-push to `main` on this public repo. Once a commit
is on the public log, it stays. Mistakes and learning artifacts in the
log are part of the point of doing this in public.

## What I will NOT do

- Force-push to `main` on a public repo
- Squash a week's worth of commits to "look professional" — the rough
  history is the record
- Skip a daily push because "I'll do it tomorrow"
- Commit `.env`, secrets, OpenAI API keys, or credentials of any kind
  (these are pre-emptively in `.gitignore`)
- Commit large datasets — they go on object storage with a note in the
  README about how to fetch them
- Use `git stash` as a long-term storage mechanism. If it's worth
  keeping, it's worth committing on a branch.

## Branches

Work happens on `main` until the project is large enough to need
otherwise. When I add features that need iteration, I'll create
branches like `feat/hnsw`, `feat/object-storage`, etc. and merge with
`--no-ff` to preserve the history of when each feature landed.

## Conventional things I'm deliberately skipping (for now)

- No CI / GitHub Actions — added in week 3-4 when there are tests worth
  running
- No issue templates, PR templates, CODE_OF_CONDUCT — added when there's
  a community to need them
- No release tags / SemVer — there's nothing to release yet
- No CONTRIBUTING.md — when someone shows up wanting to contribute,
  that's the right moment

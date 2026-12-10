# Organizer notes (delete this file before the session if you like)

## 1. Push this repo to GitHub
Create an **empty** public repo named `branch-out-playground` (no README), then:

```bash
cd branch-out-playground
git remote add origin https://github.com/MotaBhai2005/branch-out-playground.git
git push -u origin main
git push origin conflict-demo
```

Replace `<organizer>` in README.md (Level 2) with your username/org and commit.

## 2. Protect main
Settings → Branches → Add rule for `main` → ✅ Require a pull request before merging.

## 3. Create "good first issue" issues
`fun-facts.md` has 4 planted typos — make one issue each, label `good first issue`:
- "kernal" → "kernel" (fact 2)
- "unpleasent" → "unpleasant" (fact 3)
- "milion" → "million" (fact 4)
- "writen" → "written" (fact 6)

## 4. Answers
- Treasure hunt password: `BRANCH-OUT-2026` (line 337 of `bash-practice/river/river.log`)
- Conflict: `conflict-demo` and `main` both edit line 3 of `poem.txt` → guaranteed conflict.
- Note: GitHub forks copy only `main` by default, which is why Level 5 merges from `upstream`.

## 5. Merging student PRs
Each student adds their own file in `contributors/`, so PRs don't conflict — merge them live for the 🎉 moment.

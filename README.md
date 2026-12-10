# 🌳 Branch Out — Git & VS Code Playground

Welcome to the **Branch Out** hands-on session! This repo is your practice ground.
Break things here. That's the point. 🙂

> **Before you start:** you need Git, VS Code and a GitHub account.
> Check with `git --version` and `code --version` in Git Bash.

---

## 🗺️ Quest map

| Level | Quest | You'll learn |
|------:|-------|--------------|
| 0 | Setup | `git config` |
| 1 | Treasure hunt | Git Bash basics |
| 2 | Fork & clone | `fork`, `clone` |
| 3 | Your first commit | `status`, `add`, `commit`, `log` |
| 4 | Branch out & PR | `switch -c`, `push`, Pull Request |
| 5 | Merge conflict | resolving conflicts in VS Code |
| 6 | Keep secrets secret | `.gitignore` |
| 7 | Undo mistakes | `restore`, `reset`, `revert`, `stash` |
| ⭐ | Bonus | close a `good first issue` |

---

## Level 0 — Setup (one time only)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"   # same email as GitHub
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --list                                   # check it worked
```

Make Git Bash your default terminal in VS Code (Windows):

1. Open Settings: `Ctrl+,` (or File → Preferences → Settings)
2. Search for **terminal default profile**
3. Set **Terminal › Integrated › Default Profile: Windows** to **Git Bash**
4. Close old terminals (bin icon) and open a new one with ``Ctrl+` ``. You should see `MINGW64` and a `$` prompt.

Mac and Linux already use bash or zsh, so skip this.

---

## Level 1 — Git Bash treasure hunt 🗝️

Clone the repo first (Level 2), then:

```bash
cd bash-practice
pwd            # where am I?
ls             # what's here?
ls -la         # ...including hidden files 👀
cat start-here.txt
```

Follow the clues. Commands you'll need: `cd`, `ls -la`, `cat`, `grep`, `find`, `cd ..`.
When you find the final password, write it down — you'll use it in Level 3.

Extra practice:

```bash
mkdir my-folder && cd my-folder
touch notes.txt
echo "Hello Git Bash" > notes.txt     # overwrite
echo "Second line" >> notes.txt       # append
cat notes.txt
cp notes.txt copy.txt
mv copy.txt renamed.txt
rm renamed.txt
cd .. && rm -r my-folder
history
```

---

## Level 2 — Fork & clone 🍴

1. Click **Fork** (top-right of this page). Now you have your own copy.
2. On **your fork**, click **Code** → copy the HTTPS URL.
3. In Git Bash:

```bash
cd ~/Desktop
git clone https://github.com/<your-username>/branch-out-playground.git
cd branch-out-playground
code .          # opens the folder in VS Code
```

4. Connect to the original repo so you can get updates later:

```bash
git remote add upstream https://github.com/<organizer>/branch-out-playground.git
git remote -v
```

---

## Level 3 — Your first commit 💾

```bash
git status
```

Open `story.txt`, add a line at the end with the treasure-hunt password, then:

```bash
git status                 # file is "modified" (red)
git diff                   # see exactly what changed
git add story.txt          # move it to staging (green)
git status
git commit -m "Add treasure hunt password"
git log --oneline
```

🧠 Remember: **Working Directory → `git add` → Staging → `git commit` → Repository**

---

## Level 4 — Branch out & open a Pull Request 🌿

```bash
git switch -c add-<your-username>
```

Create **`contributors/<your-username>.md`** using `contributors/_template.md`. Then:

```bash
git add contributors/
git commit -m "Add <your-username> to contributors"
git push -u origin add-<your-username>
```

Go to your fork on GitHub → **Compare & pull request** → target **this** repo's `main` → **Create pull request**. 🎉

Rule: one file per person — **don't** edit someone else's file.

---

## Level 5 — Merge conflict ⚔️

A branch called `conflict-demo` (in the original repo) changes the **same line** of `poem.txt` that `main` does.

```bash
git switch main
git fetch upstream                  # you added "upstream" in Level 2
git merge upstream/conflict-demo
```

Git will say `CONFLICT`. Open `poem.txt` in VS Code — you'll see:

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> upstream/conflict-demo
```

Use the **Accept Current / Accept Incoming / Accept Both** buttons (or the merge editor), save, then:

```bash
git add poem.txt
git commit -m "Resolve merge conflict"
```

Panic button: `git merge --abort` takes you back to before the merge.

---

## Level 6 — Keep secrets secret 🔐

`secrets.env` contains a (fake) API key. It should **never** be pushed.

1. Open `.gitignore` and add the line `secrets.env`
2. Since it's already tracked, untrack it:

```bash
git rm --cached secrets.env
git status
git commit -m "Stop tracking secrets.env"
```

---

## Level 7 — Undo mistakes ⏪

| Situation | Command |
|-----------|---------|
| Messed up a file, not staged yet | `git restore <file>` |
| Staged by mistake | `git restore --staged <file>` |
| Undo last commit, keep changes | `git reset --soft HEAD~1` |
| Undo a commit already pushed | `git revert <commit-id>` |
| Park unfinished work | `git stash` → later `git stash pop` |
| See parked work | `git stash list` |
| Bring it back but keep a copy | `git stash apply` |
| Park new (untracked) files too | `git stash -u` |

Try it:

1. Edit `story.txt`, then run `git restore story.txt` and watch the change disappear.
2. Edit `story.txt` again → `git stash` → `git status` (clean!) → `git stash list` → `git stash pop` → your change is back.

---

## ⭐ Bonus quest

Check the **Issues** tab for anything labelled `good first issue`. Comment to claim it, fix it on a branch, open a PR that says `Fixes #<issue-number>`.

---

## 🆘 Stuck?

| Error | Fix |
|-------|-----|
| `fatal: not a git repository` | You're in the wrong folder. `cd` into the repo. |
| `! [rejected] ... (fetch first)` | Someone pushed before you. `git pull`, then push again. |
| `Please tell me who you are` | Do Level 0. |
| `Permission denied` / auth popup | Sign in through the browser popup (Git Credential Manager). |
| Stuck in a weird text screen (Vim) | Press `Esc`, type `:wq`, press `Enter`. |
| `HEAD detached` | `git switch main` |

See [`CHEATSHEET.md`](CHEATSHEET.md) for every command in one place.

Happy branching! 🌳

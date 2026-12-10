# 📜 Branch Out Cheat Sheet

## Git Bash basics
| Command | What it does |
|---|---|
| `pwd` | Show current folder |
| `ls` / `ls -la` | List files / including hidden |
| `cd folder` / `cd ..` / `cd ~` | Enter / go up / go home |
| `mkdir name` | Make a folder |
| `touch file.txt` | Make an empty file |
| `echo "hi" > f.txt` / `>>` | Write / append to a file |
| `cat f.txt` | Print a file |
| `cp a b` / `mv a b` / `rm f` / `rm -r dir` | Copy / move-rename / delete |
| `grep "word" file` | Search inside a file |
| `find . -name "*.txt"` | Search for files |
| `clear` / `history` | Clear screen / past commands |
| `code .` | Open this folder in VS Code |

## Git
| Command | What it does |I am Noob
|---|---|
| `git config --global user.name "Name"` | Set your name (once) |
| `git init` | Start a new repo |
| `git clone <url>` | Download a repo |
| `git status` | What changed? |
| `git diff` | Show line-by-line changes |
| `git add <file>` / `git add .` | Stage changes |
| `git commit -m "msg"` | Save a snapshot |
| `git log --oneline --graph` | History |
| `git switch -c <branch>` | Create + move to branch |
| `git switch <branch>` | Move to branch |
| `git branch` | List branches |
| `git merge <branch>` | Merge into current branch |
| `git remote -v` | Show remotes |
| `git push -u origin <branch>` | Upload branch (first time) |
| `git pull` | Download + merge latest |
| `git fetch upstream` | Get updates from original repo |
| `git restore <file>` | Discard unstaged changes |
| `git restore --staged <file>` | Unstage |
| `git reset --soft HEAD~1` | Undo last commit, keep work |
| `git revert <id>` | Undo a pushed commit safely |
| `git stash` / `git stash pop` | Park / bring back work |

## VS Code shortcuts
| Shortcut | Action |
|---|---|
| `Ctrl+P` | Quick open file |
| `Ctrl+Shift+P` | Command palette |
| ``Ctrl+` `` | Toggle terminal |
| `Ctrl+/` | Comment line |
| `Alt+↑ / ↓` | Move line |
| `Shift+Alt+↓` | Duplicate line |
| `Ctrl+D` | Select next match (multi-cursor) |
| `Alt+Click` | Add cursor |
| `Ctrl+Shift+G` | Source Control panel |
| `Ctrl+B` | Toggle sidebar |

# Lesson 2: Reading the Room with `git status` and `git diff`

## The One-Sentence Version

`git status` tells you what state your files are in, and `git diff` shows you exactly what changed.

These two commands are how you orient yourself. Get comfortable running them constantly -- they're your map.

## The Three States of a File

Every file in a git project is in one of three states:

```
  ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
  │   Working        │     │   Staging Area   │     │   Repository     │
  │   Directory      │     │   (Index)        │     │   (Committed)    │
  │                  │     │                  │     │                  │
  │  Your actual     │     │  "Ready for the  │     │  Saved in a      │
  │  files on disk   │     │   next snapshot" │     │  snapshot         │
  └────────┬─────────┘     └────────┬─────────┘     └──────────────────┘
           │                        │
           │    git add ──────►     │    git commit ──────►
           │                        │
```

1. **Working directory** -- these are the files you see and edit. Just normal files on your computer.
2. **Staging area** -- a holding zone for changes you've marked as "include these in my next commit." Also called the "index."
3. **Repository** -- the committed snapshots. Once something is committed, it's part of the permanent history.

When you run `git add`, you're moving changes from the working directory into the staging area. When you run `git commit`, you're moving them from the staging area into the repository as a new snapshot.

## `git status`: Your Constant Companion

Run this early and often:

```bash
git status
```

Here's what the output might look like:

```
On branch main

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   app.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile.txt

no changes added to commit (use "git add" to stage changes)
```

Let's break that down:

- **"Changes not staged for commit"** -- you edited `app.js`, but you haven't run `git add` on it yet. It's modified in your working directory but not in the staging area.
- **"Untracked files"** -- `newfile.txt` is brand new. Git sees it but isn't tracking it at all yet.
- **"no changes added to commit"** -- nothing is staged. If you ran `git commit` right now, nothing would happen.

Now let's stage one of those files:

```bash
git add app.js
git status
```

```
On branch main

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        modified:   app.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile.txt
```

See the difference? `app.js` moved from "not staged" to **"Changes to be committed."** It's in the staging area now, ready for the next snapshot. But `newfile.txt` is still untracked -- we didn't add it.

Notice that git itself is giving you hints about what commands to run next. It's more helpful than people give it credit for.

## `git diff`: What Exactly Changed?

`git status` tells you *which* files changed. `git diff` tells you *what* changed inside them.

```bash
git diff
```

This shows changes in your **working directory** that haven't been staged yet. The output looks something like this:

```diff
diff --git a/app.js b/app.js
index 1234567..abcdef0 100644
--- a/app.js
+++ b/app.js
@@ -10,7 +10,7 @@
 function greet(name) {
-    return "Hello, " + name;
+    return `Hello, ${name}!`;
 }
```

Lines starting with `-` were removed. Lines starting with `+` were added. Everything else is context to help you see where the change happened.

### Staged vs. Unstaged

Here's a common point of confusion: once you've run `git add`, plain `git diff` won't show those changes anymore. They've moved to the staging area. To see what's staged (what *will* go into the next commit):

```bash
git diff --staged
```

Think of it this way:

```
  Working Directory          Staging Area            Last Commit
        │                         │                       │
        ├── git diff ────────►    │                       │
        │                         │                       │
        │                         ├── git diff --staged ─►│
        │                         │                       │
```

- `git diff` = what changed that you *haven't* staged yet
- `git diff --staged` = what you *have* staged and are about to commit

## Untracked Files and `.gitignore`

Sometimes your project has files you never want to commit -- log files, build output, API keys, that sort of thing. You'll see them show up as "Untracked files" in `git status`, cluttering the output.

Create a file called `.gitignore` in the root of your project:

```
node_modules/
.env
*.log
dist/
```

Each line is a pattern. Any file or directory matching a pattern gets ignored -- git will pretend it doesn't exist. No more noise in `git status`.

A few common things to put in `.gitignore`:
- **`node_modules/`** or other dependency directories -- these get rebuilt from your package manager
- **`.env`** -- environment variables often contain secrets
- **`*.log`** -- log files that change constantly
- **Build output** like `dist/` or `build/` -- these are generated, not source code

## A Typical Workflow

Here's what a normal cycle looks like, with `git status` checks at each step:

```bash
# 1. Check where you stand
git status                  # "nothing to commit, working tree clean"

# 2. Do some work... edit files...

# 3. See what changed
git status                  # shows modified and untracked files
git diff                    # see the actual changes

# 4. Stage what you want to commit
git add app.js
git status                  # app.js now under "Changes to be committed"

# 5. Double-check what's staged
git diff --staged           # review exactly what will be committed

# 6. Commit
git commit -m "Update greeting to use template literal"
git status                  # "nothing to commit, working tree clean"
```

That "working tree clean" message at the end is satisfying. It means everything is accounted for.

## Quick Reference

| Command | What it does |
|---|---|
| `git status` | Show which files are modified, staged, or untracked |
| `git diff` | Show unstaged changes (working directory vs. staging area) |
| `git diff --staged` | Show staged changes (staging area vs. last commit) |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage everything in the current directory |

## Summary

- Files move through three states: **working directory** → **staging area** → **repository**.
- **`git status`** is your best friend. Run it constantly to understand where things stand.
- **`git diff`** shows unstaged changes; **`git diff --staged`** shows staged changes.
- Use **`.gitignore`** to keep irrelevant files from cluttering your status output.
- When in doubt, run `git status`. It even tells you what commands to try next.

---

*Next up: Lesson 3 -- Time Travel (The Safe Kind)*

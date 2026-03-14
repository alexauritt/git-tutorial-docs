# Lesson 3: Time Travel (The Safe Kind)

## The One-Sentence Version

You can look at any previous snapshot of your project without breaking anything -- as long as you know how to get back.

## Seeing Where You've Been

Before you time travel, you need to know what's out there. That's what `git log` is for:

```bash
git log
```

```
commit 9f2d1a3b5e7c... (HEAD -> main)
Author: You <you@example.com>
Date:   Fri Mar 13 14:30:00 2026

    Add user login feature

commit 4a8b3c1d6e9f...
Author: You <you@example.com>
Date:   Thu Mar 12 10:15:00 2026

    Update greeting to use template literal

commit a1b2c3d4e5f6...
Author: You <you@example.com>
Date:   Wed Mar 11 09:00:00 2026

    Initial commit
```

Each entry shows the commit's SHA, who made it, when, and the message. You're reading the chain of snapshots from newest to oldest.

### A Cleaner View

That output gets long fast. For a compact version:

```bash
git log --oneline
```

```
9f2d1a3 (HEAD -> main) Add user login feature
4a8b3c1 Update greeting to use template literal
a1b2c3d Initial commit
```

Same information, much easier to scan. The short string at the beginning (like `9f2d1a3`) is an abbreviated SHA -- just enough of the full ID to be unique. You can use these short SHAs in any command that asks for a commit.

## What's This "HEAD" Thing?

You'll notice `HEAD` in the log output. HEAD is just git's word for "where you are right now." It's a pointer to the commit you're currently looking at.

```
a1b2c3d  ◄──  4a8b3c1  ◄──  9f2d1a3  ◄── HEAD (main)
                                              ▲
                                              │
                                         You are here
```

Normally, HEAD points to a branch name (like `main`), and the branch points to the latest commit. This is the default state -- nothing weird going on.

## Looking at an Old Snapshot

Say you want to see what the project looked like at the "Initial commit." You can check it out:

```bash
git checkout a1b2c3d
```

Now your files on disk actually change -- they look exactly as they did when that snapshot was taken. It's like stepping into a time machine.

```
a1b2c3d  ◄──  4a8b3c1  ◄──  9f2d1a3  ◄── main
    ▲
    │
   HEAD
You are here
```

Notice what happened: HEAD moved, but `main` stayed put. HEAD is now pointing directly at an old commit instead of at the branch. Git calls this **"detached HEAD" state**.

## Detached HEAD: Don't Panic

When you check out an old commit, git will show you a message like this:

```
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
```

This sounds scarier than it is. It just means: "You're looking at a specific snapshot, not at the tip of a branch." You can browse files, read code, run the project -- all totally safe.

**The one rule: don't make commits here.** If you commit while in detached HEAD state, those commits won't belong to any branch, and they'll be easy to lose track of. For now, treat time travel as read-only. Look, don't touch.

## Getting Back to the Present

When you're done exploring, return to where you were:

```bash
git checkout main
```

```
a1b2c3d  ◄──  4a8b3c1  ◄──  9f2d1a3  ◄── HEAD (main)
                                              ▲
                                              │
                                         You are here
                                         (back to normal)
```

HEAD reattaches to `main`, your files go back to the latest version, and everything is as it was. No harm done.

## Viewing a File Without Time Traveling

Sometimes you don't want to jump to an old commit -- you just want to peek at how a single file used to look. You can do that without moving HEAD at all:

```bash
git show a1b2c3d:app.js
```

This prints the contents of `app.js` as it existed in that commit, right in your terminal. Your working directory doesn't change. It's like looking at a photograph instead of climbing into the time machine.

## Comparing Then and Now

You can also compare a file between two points in time:

```bash
git diff a1b2c3d..9f2d1a3 -- app.js
```

This shows you what changed in `app.js` between those two commits. The `--` just tells git "everything after this is a file path, not a branch name or flag."

Or compare an old commit to what you have right now:

```bash
git diff a1b2c3d -- app.js
```

Without a second commit specified, git compares against your current working directory.

## The Safe Time Travel Checklist

Before you go exploring old commits:

1. **Make sure your working directory is clean.** Run `git status` -- if you have uncommitted changes, either commit them or stash them first. (We'll cover stashing later.) Checking out an old commit with uncommitted work can get messy.

2. **Use `git checkout <sha>` to visit.** Browse the code, run it, investigate -- whatever you need.

3. **Don't commit while in detached HEAD.** Treat it as read-only.

4. **Run `git checkout main` to come back.** You're home.

```
  ┌──────────────────────────────────────────────────────────┐
  │                 SAFE TIME TRAVEL                         │
  │                                                          │
  │   git status          (make sure you're clean)           │
  │       │                                                  │
  │       ▼                                                  │
  │   git log --oneline   (find the commit you want)         │
  │       │                                                  │
  │       ▼                                                  │
  │   git checkout <sha>  (visit the past -- read only!)     │
  │       │                                                  │
  │       ▼                                                  │
  │   look around...      (explore, don't commit)            │
  │       │                                                  │
  │       ▼                                                  │
  │   git checkout main   (return to the present)            │
  │                                                          │
  └──────────────────────────────────────────────────────────┘
```

## Quick Reference

| Command | What it does |
|---|---|
| `git log` | Show full commit history |
| `git log --oneline` | Show compact commit history |
| `git checkout <sha>` | Move HEAD to an old commit (detached HEAD) |
| `git checkout main` | Return HEAD to the main branch |
| `git show <sha>:<file>` | View a file as it was in a specific commit |
| `git diff <sha1>..<sha2> -- <file>` | Compare a file between two commits |

## Summary

- **`git log`** (and `--oneline`) shows you the chain of snapshots so you can find what you're looking for.
- **HEAD** is git's pointer to "where you are right now."
- **`git checkout <sha>`** lets you visit any old snapshot. Your files will change to match that moment in time.
- **Detached HEAD** just means you're looking at a specific commit, not a branch tip. It's not dangerous -- just don't commit here.
- **`git checkout main`** brings you back to the present.
- You can peek at old files with **`git show`** or compare across time with **`git diff`** without moving HEAD at all.

---

*Next up: Lesson 4 -- Undoing Things*

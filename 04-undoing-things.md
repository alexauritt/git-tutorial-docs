# Lesson 4: Undoing Things

## The One-Sentence Version

Git gives you several ways to undo mistakes -- the right one depends on where the mistake is (working directory, staging area, or committed history).

## The Undo Map

The key to undoing things in git is knowing *where* the change you want to undo currently lives:

```
  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
  │ Working Directory │    │  Staging Area     │    │  Repository      │
  │                   │    │                   │    │                  │
  │  "I changed a     │    │  "I staged        │    │  "I committed    │
  │   file and I      │    │   something I     │    │   something I    │
  │   want it back"   │    │   didn't mean to" │    │   want to undo"  │
  │                   │    │                   │    │                  │
  │  git restore      │    │  git restore      │    │  git revert      │
  │  <file>           │    │  --staged <file>  │    │  <sha>           │
  └──────────────────┘    └──────────────────┘    └──────────────────┘
```

Let's walk through each one.

## Undoing Changes in Your Working Directory

You've been editing `app.js` and you've made a mess. You haven't staged or committed anything -- you just want the file to go back to how it was at the last commit.

```bash
git restore app.js
```

That's it. The file snaps back to its last committed state. Your edits are gone.

**Be careful here.** This is one of the few git operations that *actually destroys work*. Those changes weren't committed or staged anywhere, so git can't get them back for you. Make sure you really want to throw them away.

Want to discard changes to everything?

```bash
git restore .
```

Same idea as `git add .` -- the `.` means "everything in the current directory."

## Unstaging a File

You ran `git add` on a file, then realized you didn't want to include it in the next commit. The change is in the staging area, but you want to move it back to just being a working directory change.

```bash
git restore --staged app.js
```

```
  Before:                              After:

  Working Dir    Staging Area          Working Dir    Staging Area
  ───────────    ────────────          ───────────    ────────────
                  app.js (modified)     app.js (modified)
```

The file is still modified on disk -- nothing is lost. It's just no longer staged for the next commit. If you run `git status`, you'll see it moved from "Changes to be committed" back to "Changes not staged for commit."

This is completely safe. You're just rearranging what goes into the next snapshot.

## Undoing a Commit with `git revert`

You've already committed something, and now you realize it was a mistake. Maybe you introduced a bug, or committed the wrong file. You need to undo that commit.

You might be tempted to try to delete the commit from history. Don't. Instead, use `git revert`:

```bash
git revert a1b2c3d
```

This doesn't erase the old commit. Instead, it creates a **new commit** that does the exact opposite of the original. If the original added a line, the revert removes it. If it deleted a file, the revert brings it back.

```
  Before revert:

  commit A  ◄──  commit B  ◄──  commit C (mistake)  ◄── HEAD (main)

  After revert:

  commit A  ◄──  commit B  ◄──  commit C (mistake)  ◄──  commit D (undo C)  ◄── HEAD (main)
```

The history keeps moving forward -- you're not rewriting the past, you're recording the correction. This is the safest way to undo a commit because it doesn't alter any existing history.

Git will open your text editor to write a commit message for the revert. It pre-fills a sensible default like `Revert "Add broken feature"`. You can just save and close.

### Reverting the Most Recent Commit

If you want to undo the commit you *just* made, you don't even need to look up the SHA:

```bash
git revert HEAD
```

`HEAD` means "the current commit," so this reverts whatever you just did.

## What About `git reset`?

You might see `git reset` mentioned in other tutorials. It's a more powerful undo tool, but it can rewrite history in ways that cause problems -- especially once you start sharing code with others (Lesson 5). For now, stick with `restore` and `revert`. They cover the vast majority of undo situations and they're always safe.

Here's a simple rule:

```
  ┌────────────────────────────────────────────────────┐
  │                                                    │
  │   Haven't committed yet?  →  git restore           │
  │   Already committed?      →  git revert            │
  │                                                    │
  │   That's it. That covers 90% of cases.             │
  │                                                    │
  └────────────────────────────────────────────────────┘
```

## Checking Before You Undo

Before undoing anything, orient yourself:

```bash
# What's the current state?
git status

# What did I change? (unstaged)
git diff

# What's staged?
git diff --staged

# What did the last commit do?
git show HEAD
```

`git show HEAD` is particularly useful before a revert -- it shows you the full diff of the most recent commit so you can confirm it's really the one you want to undo.

## A Common Scenario

Here's how this plays out in practice:

```bash
# You're working and you edit two files
git status
#   modified: app.js
#   modified: config.json

# You stage both
git add .

# Wait -- you didn't mean to include config.json
git restore --staged config.json

# Now only app.js is staged
git commit -m "Fix greeting format"

# Oh no, that commit was wrong
git revert HEAD

# Done -- the mistake is undone, history is clean
```

At every step, you're moving forward. No history was rewritten, no work was permanently lost (except the intentional discard at the end via revert).

## Quick Reference

| Situation | Command | Safe? |
|---|---|---|
| Discard changes to a file (not staged) | `git restore <file>` | Destroys uncommitted work |
| Unstage a file (keep the changes) | `git restore --staged <file>` | Completely safe |
| Undo the last commit | `git revert HEAD` | Completely safe |
| Undo a specific commit | `git revert <sha>` | Completely safe |
| See what the last commit changed | `git show HEAD` | Read-only |

## Summary

- **`git restore <file>`** discards uncommitted, unstaged changes. Careful -- this can't be undone.
- **`git restore --staged <file>`** unstages a file without touching your working directory. Totally safe.
- **`git revert <sha>`** undoes a commit by creating a new commit with the opposite changes. History moves forward, nothing is erased.
- Avoid **`git reset`** for now -- `restore` and `revert` are safer and cover most situations.
- When in doubt, run **`git status`**, **`git diff`**, and **`git show HEAD`** before undoing anything.

---

*Next up: Lesson 5 -- Going Remote*

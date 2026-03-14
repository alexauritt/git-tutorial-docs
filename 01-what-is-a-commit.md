# Lesson 1: What Is a Commit?

## The One-Sentence Version

A commit is a snapshot of your codebase at a specific moment in time.

That's it. That's the core idea. Everything else in git builds on top of this.

## Taking the Snapshot

When you're working on code, you're editing files on your computer. Git doesn't automatically track every change you make -- you have to tell it when you want to take a snapshot. This is a two-step process:

### Step 1: Stage your changes with `git add`

```bash
git add .
```

The `.` here means "the current directory" (and everything inside it). So `git add .` is saying: "Hey git, look at all the files in this directory and below -- I want to include them in my next snapshot."

Think of this as lining up everyone for a group photo. You're arranging what's going to be captured, but you haven't clicked the shutter yet.

### Step 2: Write the snapshot with `git commit`

```bash
git commit -m "My first commit"
```

*This* is the moment the snapshot actually gets saved. The `git add` step was preparation; `git commit` is what writes the record to disk. After this runs, your snapshot exists permanently in the project's history.

The `-m` flag lets you attach a short message describing what changed. These messages are important -- when you're looking back through dozens of snapshots, "fixed the login bug" is a lot more useful than "stuff."

## Every Commit Gets an ID

When you create a commit, git generates a **SHA** -- a long string of letters and numbers like `a1b2c3d4e5f6...` that serves as a unique identifier for that snapshot. You don't need to memorize these. Just know that every commit has one, and it's how git tells snapshots apart.

The SHA is generated from the *contents* of the snapshot, which means it's essentially guaranteed to be unique. Two different snapshots will (almost certainly) produce two different SHAs.

## Commits Know Their Parents

Here's a detail that matters more than it might seem at first: every commit knows which commit came before it. When you create a new commit, git records a pointer back to the previous one (its "parent").

This means commits form a chain:

```
commit A  <--  commit B  <--  commit C  (latest)
```

You can always trace backwards through this chain to reconstruct the full history of your project. This is how `git log` works -- it walks the chain of parent pointers and shows you each snapshot along the way.

## A Subtle but Useful Detail

You might wonder: does every commit store a complete copy of every file in the project? Not exactly.

When you create a new commit, git only makes new copies of the files that actually changed (or were newly added). For everything else, it just refers back to the parent commit's version of those files. Since git knows the full chain of parents, it can always reconstruct the complete state of the codebase at any commit by combining the changed files with the unchanged ones from previous snapshots.

This is why git repositories stay reasonably small even after hundreds of commits -- it's not duplicating your entire codebase every time you take a snapshot.

## Quick Reference

| Command | What it does |
|---|---|
| `git add .` | Stage all changes in the current directory for the next snapshot |
| `git commit -m "message"` | Write the snapshot to disk with a descriptive message |
| `git log` | View the chain of past snapshots |

## Summary

- A **commit** is a snapshot of your code at a moment in time.
- `git add` stages the changes. `git commit` saves them.
- Every commit gets a unique **SHA** as its ID.
- Commits point back to their **parent**, forming a traceable history.
- Git is efficient: it only stores what changed, and reconstructs the rest from the chain of parents.

---

*Next up: Lesson 2 (coming soon)*

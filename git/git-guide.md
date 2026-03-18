# Git & GitHub: A Practical Guide

**For:** People who work with code but aren't programmers

---

## What Problem Does Git Solve?

You've probably done this:

```
Survey_v2_FINAL.docx
Survey_v2_FINAL_revised.docx
Survey_v2_FINAL_revised_bridgets_edits.docx
Survey_v2_FINAL_revised_bridgets_edits_ACTUALLY_FINAL.docx
```

Git eliminates this. It tracks every change to every file, who made it, and when — so you always have one copy of each file with its full history behind it.

**GitHub** is where that history lives online so your whole team can access it.

```
Without Git                          With Git
─────────────────                    ─────────────────
📄 survey_v1.py                      📄 survey.py
📄 survey_v2.py                         ├── Mar 1: Created survey
📄 survey_v2_fixed.py                   ├── Mar 3: Added email field
📄 survey_FINAL.py                      ├── Mar 5: Fixed validation
📄 survey_FINAL2.py                     └── Mar 7: Updated for 2026
```

---

## The Core Concepts

### Commits = Save Points

A **commit** is a snapshot of your work with a label. Think of it like saving a video game — you can always go back.

```
Time ──────────────────────────────────────────────►

  💾              💾                💾
  Commit 1        Commit 2          Commit 3
  "Add survey"    "Fix email bug"   "Update for 2026"
```

Each commit records *what changed* and *why*. The "why" is your commit message.

### Branches = Parallel Workspaces

A **branch** lets you work without affecting anyone else. When you're done, you merge your work back.

```
  main (the "official" version)
  ●────────●────────●────────●────────●
                     \                ↑
                      \   merge ─────┘
                       \            /
  your-branch           ●────●────●
                        "Add new   "Fix
                         survey"    typo"
```

Everyone works on their own branch. The `main` branch stays clean and working.

### Push & Pull = Syncing with the Team

```
    Your Computer                    GitHub (cloud)
   ┌──────────────┐                ┌──────────────┐
   │              │   git push     │              │
   │  Your work   │ ──────────►   │  Shared copy │
   │              │                │              │
   │              │   git pull     │              │
   │              │ ◄──────────   │              │
   └──────────────┘                └──────────────┘
```

- **Push** = upload your commits to GitHub
- **Pull** = download everyone else's latest commits

---

## The Daily Workflow

Here's what a typical work session looks like:

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│  1. PULL             Get the latest from the team   │
│     ↓                                               │
│  2. BRANCH           Create your own workspace      │
│     ↓                                               │
│  3. WORK + COMMIT    Make changes, save often        │
│     ↓                                               │
│  4. PUSH             Upload your work to GitHub      │
│     ↓                                               │
│  5. PULL REQUEST     Ask the team to review & merge  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Step 1: Pull (start of every session)

Before you do anything, grab the latest changes from your team.

```
You: "Pull the latest changes from main"
```

This prevents you from working on an outdated version.

### Step 2: Branch (before making changes)

Create a branch so your work is isolated.

```
You: "Create a new branch called update-student-survey"
```

Think of this as making a copy to work on, except git is much smarter than a copy — it tracks exactly what you changed.

### Step 3: Work and Commit (while working)

Make your changes (edit forms, update scripts, etc.), then commit often. Each commit is a save point you can return to.

```
You: "Commit my changes with a good message"
```

**How often should you commit?** Any time you finish a logical chunk of work. Updated a form? Commit. Fixed a bug? Commit. You can't commit too often.

```
  ●──────────●──────────●──────────●
  "Clone      "Update     "Fix       "Add
   survey"     dates"      typo"      field"
             ▲
             └── Each commit = a safe checkpoint.
                 If something breaks, you can go
                 back to any of these.
```

### Step 4: Push (when you're ready to share)

Upload your branch to GitHub so others can see it.

```
You: "Push my branch to GitHub"
```

### Step 5: Pull Request (when you're done)

A **Pull Request** (PR) is how you say "I'm done — please review and merge this into main."

```
  main         ●────────●────────●─────────────●
                                                ↑
                                          PR merged!
  your-branch            ●────●────●───────────┘
                                   ↑
                              You open a PR here
```

```
You: "Create a pull request for my branch"
```

Someone reviews your work, and when it looks good, it gets merged into `main`.

---

## When Things Go Wrong

### "I made changes on the wrong branch"

Don't panic. Tell Claude:
```
You: "I made changes but I'm on main. Move my changes to a new branch."
```

### "I want to undo my last change"

```
You: "Undo my last commit but keep the file changes"
```

### "My branch is out of date"

```
You: "Update my branch with the latest from main"
```

### "Someone else changed the same file"

This is called a **merge conflict**. It means git needs you to decide which version to keep.
```
You: "I have a merge conflict. Help me resolve it."
```

---

## Claude Code Cheat Sheet

You don't need to memorize git commands. Here's what to tell Claude Code:

| When you want to...                  | Say this to Claude                                         | Git command                                          |
|--------------------------------------|------------------------------------------------------------|------------------------------------------------------|
| Start your day                       | *"Pull the latest changes from main"*                      | `git pull origin main`                               |
| Start new work                       | *"Create a branch called [descriptive-name]"*              | `git checkout -b descriptive-name`                   |
| See what you've changed              | *"Show me what files I've changed"*                        | `git status`                                         |
| Save your progress                   | *"Commit my changes"*                                      | `git add .` then `git commit -m "your message"`     |
| Share your work                      | *"Push my branch"*                                         | `git push -u origin your-branch`                     |
| Request a review                     | *"Create a pull request"*                                  | `gh pr create`                                       |
| Go back to main                      | *"Switch to the main branch"*                              | `git checkout main`                                  |
| See recent history                   | *"Show me the last 10 commits"*                            | `git log --oneline -10`                              |
| Undo a mistake                       | *"Undo my last commit but keep the changes"*               | `git reset --soft HEAD~1`                            |
| Something feels broken               | *"What branch am I on? What's my git status?"*             | `git status`                                         |

### Golden Rules

1. **Always pull before you start working.** Stale code causes headaches.
2. **Always work on a branch.** Never make changes directly on `main`.
3. **Commit often.** Small, frequent saves are better than one giant save.
4. **Write real commit messages.** "Updated stuff" helps no one. "Update survey dates for 2026-27 school year" helps everyone.
5. **When in doubt, ask Claude.** It can explain what happened and help you fix it.

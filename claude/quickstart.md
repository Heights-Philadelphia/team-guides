# Claude Code Quickstart for the Heights Team

This guide walks you through everything you need to work with Claude Code — from opening a terminal for the first time to building your own skills and contributing to team projects on GitHub.

---

## Quick Reference

| Task | What to say or type |
|------|-------------------|
| Navigate to a project | `cd ~/dev/project-name` |
| See what's in a folder | `ls` |
| Start Claude | `claude` (from inside the project folder) |
| Pull latest changes | Ask Claude: "pull the latest" |
| Make a branch | Ask Claude: "make a branch called feature/my-work" |
| Commit and push | Ask Claude: "commit and push my changes" |
| Open a PR | Ask Claude: "open a PR for this branch" |
| Keep Mac awake | `caffeinate` in a second terminal (`Ctrl+C` to stop) |
| See available skills | Ask Claude or browse `.claude/commands/` on GitHub |
| Free up context | `/compact` |
| Plan before acting | `/plan` or `Shift-Tab` or ask Claude to plan first |

---

## 1. Opening a Terminal and Getting to a Project

**On a Mac**, open Terminal by pressing `Cmd + Space`, typing "Terminal", and hitting Enter.

You'll see a prompt that looks something like this:
```
mhollander@Mikes-MacBook ~ %
```

### What `~` means
`~` is shorthand for your **home directory** — the folder that belongs to you on this computer. On a Mac it's something like `/Users/mhollander`. You'll see it a lot.

### Navigating with `cd`
`cd` stands for **change directory**. It's how you move around your filesystem in the terminal.

```bash
cd ~/dev/formassembly    # go to the formassembly project
cd ~/dev                 # go up to the dev folder
cd ..                    # go up one level from wherever you are
```

### Seeing what's in a folder with `ls`
`ls` lists the contents of the current directory.

```bash
ls                  # list files and folders here
ls ~/dev            # list everything in your dev folder
```

This is useful when you're not sure what projects exist:
```bash
cd ~/dev
ls
# might show: formassembly   salesforce-data   another-project
```

### Starting Claude in a project
Once you're in a project folder, just type `claude`:
```bash
cd ~/dev/formassembly
claude
```

Claude will open with awareness of that project's files, history, and any instructions in `CLAUDE.md`.

---

## 2. Before You Start Working: Pull the Latest Changes

When you sit down to work on a project that others also contribute to, **always pull first** so you have the latest version. Just ask Claude:

> "Please pull the latest changes from main."

Or if you prefer to do it yourself, type in the terminal:
```bash
git pull
```

This prevents you from working on an outdated version and running into conflicts later.

---

## 3. Tips and Tricks for Working with Claude

### Plan Mode
Before Claude makes changes, you can ask it to plan first. Type `/plan`, hit `Shift-Tab`, or ask:
> "Before making any changes, show me your plan."

Claude will describe what it intends to do. You can review it, ask questions, or redirect before any files are touched. This is especially useful for larger tasks.

### Accept Edits Automatically
By default, Claude asks you to approve each file edit. If you trust it and want to move faster, you can switch to **auto-accept mode** by pressing `Shift+Tab` to cycle through permission modes. Use this when you're confident in what Claude is doing.

### Changing the Model
Claude Code can use different models. The default is Sonnet (fast and capable). For harder problems, you can switch to Opus:
> "Switch to Opus for this task."

Or toggle fast mode:`/fast`.
Or change the model: `/model`.
Or change the thinking level: `/effort high`.

### Ask Claude to Ask You Questions
When kicking off a complex task, you can tell Claude:
> "Before you start, ask me any clarifying questions you need."

This catches misunderstandings early and leads to better results.

### Compacting
As a conversation gets long, Claude's context window fills up. When you see a warning about this — or things start feeling sluggish — you can type `/compact`. This summarizes the conversation so far and frees up space, letting you keep working in the same session without starting over.

---

## 4. Working on GitHub: The Git Workflow

Git is how we track changes to code and collaborate as a team. Here's the rhythm:

### The basic flow
```
pull → branch → work with Claude → commit → push → pull request
```

**Step by step:**

1. **Pull** — get the latest from GitHub before you start
2. **Branch** — create a new branch for your work (see below)
3. **Work** — make changes with Claude's help
4. **Commit** — save a snapshot of your changes with a description
5. **Push** — upload your branch to GitHub
6. **Pull Request (PR)** — ask the team to review and merge your changes

### Why branches?
A branch is your own private workspace. Changes you make on a branch don't affect anyone else until they're reviewed and merged. **Always branch before making changes** — never work directly on `main`.

Good times to make a branch:
- You're building a new feature or skill
- You're fixing something that's broken
- You're experimenting and not sure if your changes will work

### Asking Claude to manage the git workflow
You don't have to remember every git command. Just tell Claude what you want:

> "Make a new branch, commit my changes, push it, and open a PR."

Claude will handle the git commands and write a good commit message and PR description for you.

---

## 5. Keep Your Computer Awake: `caffeinate`

If Claude is running a long task (like submitting a test suite or processing a large file), your Mac might go to sleep and interrupt it.

**Before starting a long task**, open a second terminal window and run:
```bash
caffeinate
```

Your computer will stay awake as long as that terminal is open and `caffeinate` is running.

**To stop it**, click that terminal window and press `Ctrl + C`.

---

## 6. Skills: Reusable Claude Commands

Skills (also called slash commands) are saved instructions that let you and your teammates run common tasks with a single command. For example:

```
/fa-export-paper 121     # export form 121 to a printable markdown file
/fa-clone 65             # clone a FormAssembly form
/fa-edit 66              # interactively edit a form
```

### Where to find skills
**Ask Claude:**
> "What skills are available in this project?"

**Or browse GitHub:**
Skills live in the `.claude/commands/` folder of a repository. You can find them on GitHub by navigating to the repo and opening that folder. For example, in the formassembly repo:
```
formassembly/.claude/commands/
  fa-clone.md
  fa-edit.md
  fa-export-paper.md
  ...
```

You can also find this in [github](https://github.com/Heights-Philadelphia/formassembly/tree/main/.claude/commands)

Each `.md` file is one skill. Opening it shows you exactly what the skill does and how Claude is instructed to run it.

### Turning your Claude work into a skill
When you find yourself asking Claude to do the same thing repeatedly, it's worth turning that into a skill so the whole team can use it. Here's how:

1. **Work with Claude** on the task until you're happy with how it handles it
2. **Ask Claude to write a skill** based on what you just did:
   > "Turn what we just did into a skill called /my-skill-name."
3. Claude will create a `.md` file in `.claude/commands/`
4. **Use the git workflow** to save and share it:
   > "Make a branch, commit the new skill, push it, and open a PR."
5. Once the PR is merged, anyone on the team can use `/my-skill-name`

---

## 7. Working on a Different Project

If you want to use Claude on a different Heights project, just navigate to it first:

```bash
cd ~/dev/other-project
claude
```

Claude reads the project context fresh each time based on where you launch it. Each project can have its own `CLAUDE.md` with instructions specific to that codebase.

To see what projects you have:
```bash
ls ~/dev
```

---

## 8. Starting a Brand New Project

If you're starting something new (like a project to work with Salesforce data), here's how to set it up:

### Create the folder and open Claude
```bash
cd ~/dev
mkdir my-new-project
cd my-new-project
claude
```

`mkdir` stands for **make directory** — it creates a new folder.

### Initialize a git repository
Once inside, ask Claude:
> "Initialize a git repository here and create a README."

Claude will run `git init`, create a `README.md`, and make the first commit.

### Connect it to GitHub
To share it with the team, ask Claude:
> "Create a new GitHub repository called Heights-Philadelphia/my-new-project and push this to it."

Claude will use the `gh` command-line tool to create the repo on GitHub and push your initial commit.

---


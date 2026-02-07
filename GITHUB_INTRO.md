# GitHub & Claude Code – Quick Reference

## What is GitHub?

GitHub is a platform that stores your code and tracks every change using **git** (version control).

### Key concepts

| Term | What it means |
|------|--------------|
| **Repository (repo)** | A project folder hosted on GitHub |
| **Commit** | A saved snapshot of your changes, with a message describing what changed |
| **Branch** | A parallel version of the code, used to develop features without affecting the main code |
| **Main / Master** | The default branch – the "stable" version of your project |
| **Pull Request (PR)** | A proposal to merge changes from one branch into another, allowing review first |
| **Push** | Upload your local commits to GitHub |
| **Pull** | Download the latest changes from GitHub to your local copy |
| **Merge** | Combine changes from one branch into another |

## What is Claude Code?

Claude Code is an AI assistant that works directly inside your codebase. It can:

- Read and search your files
- Edit existing code or create new files
- Run terminal commands (build, test, install packages, etc.)
- Commit and push changes to GitHub

## How they work together

1. Your code lives in a GitHub repository
2. Claude Code operates on a **branch** in that repo
3. Changes are saved as **commits** so nothing is ever lost
4. You can review everything Claude Code did on GitHub before merging into your main branch

## Typical workflow

```
You ask for a change
  → Claude Code reads the relevant files
  → Makes edits / writes code
  → Commits the changes to a branch
  → Pushes to GitHub
  → You review and merge when ready
```

## Useful commands you can ask Claude Code

- "Show me what files are in this project"
- "Explain what this code does"
- "Fix the bug in [file]"
- "Add a new feature that does X"
- "Run the tests"
- "Commit and push my changes"

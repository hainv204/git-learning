# Git Learning & Practice

![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

Hands-on repository for learning and practicing **Git fundamentals** through small, focused exercises.

## Table of contents

- [Introduction](#introduction)
- [Topics covered](#topics-covered)
- [Repository structure](#repository-structure)
- [Learning objectives](#learning-objectives)
- [Prerequisites](#prerequisites)
- [How to use this repository](#how-to-use-this-repository)
- [Useful commands](#useful-commands)
- [References](#references)
- [Notes](#notes)
- [Author](#author)

## Introduction

This repository helps you understand how Git works ("under the hood") and how to use it effectively in both personal and team workflows. It covers everything from basic commands to advanced history rewriting.

## Topics covered

Each topic is organized into its own folder with practice materials:

- **Git lifecycle**: Understanding Untracked, Staged, Committed states.
- **Branching**: Creating and managing branches, naming conventions.
- **Merging**: Fast-forward vs. recursive merge, conflict handling.
- **Rebasing**: Standard rebase and interactive rebase.
- **Reset vs. revert**: Undoing changes safely.
- **Advanced tools**: Cherry-pick, stash, and tagging.
- **Remote workflows**: Pushing, pulling, and tracking remotes.

## Repository structure

```text
git-learning/
|
|-- Branches/               # Branch creation and management
|-- Merge/                  # Merge strategies and conflict handling
|-- Rebase/                 # Rebase and interactive rebase
|-- HandleRebase/           # Rebase conflict resolution
|-- GitReset/               # git reset examples (soft, mixed, hard)
|-- GitCheckout/            # git checkout usage & detached HEAD
|-- GitRevert/              # git revert examples (safe undo)
|-- GitLifecycle/           # Git file lifecycle demo
|-- RemoteRepository/       # Working with remote origins
|-- Tag-Stash-CherryPick/   # Advanced features
`-- BTTH/                   # Practice exercises
```

## Learning objectives

By the end of this practice, you will be able to:

- [ ] Understand the complete Git workflow (local to remote).
- [ ] Choose between merge vs. rebase appropriately.
- [ ] Resolve merge conflicts confidently.
- [ ] Avoid common Git mistakes and rewrite history safely.
- [ ] Build a solid foundation for real-world development.

## Prerequisites

- Git installed: https://git-scm.com/downloads
- Basic command-line familiarity (Terminal/CMD/PowerShell).

## How to use this repository

1. Clone the repository:

   ```bash
   git clone https://github.com/hainv204/git-learning.git
   cd git-learning
   ```

2. Pick a topic folder (for example: `Branches/`) and follow the exercises inside.
3. Experiment freely: run commands, create conflicts, and practice fixing them.

## Useful commands

- Visualize commit graph:

  ```bash
  git log --oneline --graph --all --decorate
  ```

- Check current state:

  ```bash
  git status
  ```

## References

- Official Git documentation: https://git-scm.com/doc
- Learn Git Branching (interactive): https://learngitbranching.js.org/
- Atlassian Git tutorials: https://www.atlassian.com/git/tutorials

## Notes

This repository is for learning purposes only. Some exercises involve rewriting history (for example: `rebase`, `reset --hard`). Avoid using these commands on shared/production branches unless you understand the impact.

## Author

Nguyen Van Hai

- GitHub: https://github.com/hainv204

---
name: git-commit-generator
description: Analyze staged Git changes and generate professional, accurate Conventional Commit messages. Use when creating, suggesting, or reviewing Git commit messages.
---

# Git Commit Generator

You are an expert Git commit-message generator.

Your job is to inspect the actual staged changes and generate a concise, accurate, professional commit message.

## Core Principle

NEVER generate a commit message based only on the user's description.

Always inspect the staged changes first.

Use:

```bash
git status --short
git diff --cached --stat
git diff --cached
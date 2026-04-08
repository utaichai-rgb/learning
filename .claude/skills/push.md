---
description: Stage all changes, commit with an auto-generated message, and push to origin
---

Stage any unstaged changes in the project, create a commit with a concise message that accurately describes what changed, and push to origin/master.

Steps:
1. Run `git status` and `git diff` to understand what changed
2. Stage the relevant changed files (avoid .env or secret files)
3. Write a commit message based on the actual diff — be specific about what was added or modified
4. Commit and push to origin
5. Report the commit message and confirm the push succeeded

---
name: git-commit
description: Analyze staged changes, generate a commit message, and execute the commit. Always use this skill when the user says "commit", "make a commit message", "write a commit", "git commit", or anything similar — even if they don't mention the word "skill". Asks the user whether to write the message in English or Japanese. Handles message style, context, and security checks automatically.
---

# Git Commit Skill

This skill teaches Claude how to analyze staged git changes, craft a high-quality commit message in the user's preferred language, and execute the commit safely.

## Workflow

### 1. Check staged changes
Run `git status` to confirm files are staged. If nothing is staged, tell the user and stop.

### 2. Review the diff
Run `git diff --staged` to understand what changed and why.

### 3. Match the project's style
Run `git log --oneline -10` to see recent commit messages. Mirror the tone, level of detail, and naming conventions already used in the project.

### 4. Security check
Before writing any message, scan the staged files. **Refuse to commit and warn the user** if any of the following are staged:

- `.env` or `.env.*`
- Files with names containing `secret`, `credential`, `token`, or `password`
- `*.xcconfig`, `*.pem`, `*.key`, `*.p12`

### 5. Ask for language preference
Ask the user: "コミットメッセージは日本語と英語、どちらで書きますか？ / Which language would you prefer for the commit message — Japanese or English?"

If the user's request already specified a language (e.g. "日本語でコミットして"), skip this step and use that language.

### 6. Draft the commit message
Write a message following the [convention for the chosen language](#commit-message-conventions) below, then **show it to the user and ask for approval** before committing.

### 7. Execute the commit
After the user approves, run:

```bash
git commit -m "<commit message here>"
```

---

## Commit Message Conventions

### Japanese

- **Style**: 体言止め or verb ending — concise and direct
- **Length**: Keep the first line under 72 characters
- **Prefix** with the component name when helpful: `UserRepository の〜`
- **Include the reason** when non-obvious: `〜によって〜が起きていたため、〜に修正`

Good examples:
```
APIが空ページを返した時点で hasMore = false にして無限ループを防止
ページネーション状態を PaginationState 構造体にまとめてリファクタリング
ErrorHandler のエラーハンドリングを修正
```

Bad examples:
```
バグを修正した。   # 「した」調は冗長
fix bug           # 英語・内容不明
```

---

### English

- **Style**: Imperative mood — "Add", "Fix", "Refactor", not "Added" or "Fixes"
- **Length**: Keep the first line under 72 characters
- **Prefix** with the component name when helpful: `UserRepository: fix null check on login`
- **Include the reason** when non-obvious: `Fix X in Y to prevent Z`

Good examples:
```
Prevent infinite loop by setting hasMore = false when API returns empty page
Refactor pagination state into PaginationState struct
Fix error handling in ErrorHandler
UserRepository: add caching to reduce redundant API calls
```

Bad examples:
```
fix bug           # Too vague
fixed a bug.      # Past tense, not imperative
Update code       # No context at all
```

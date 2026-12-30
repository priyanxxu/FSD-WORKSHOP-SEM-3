# Git Workflow for Workshop Exercises

Use this workflow to keep changes organized while practising.

## 1. Check your current state

```bash
git status
git branch
```

## 2. Create a focused branch

```bash
git switch -c feature/describe-your-change
```

Use a short branch name that explains the work, such as `docs/api-guide` or `fix/form-validation`.

## 3. Review and stage changes

```bash
git diff
git add path/to/changed-file
git diff --staged
```

Prefer staging only the files related to the task instead of using `git add .` automatically.

## 4. Commit with a clear message

```bash
git commit -m "docs: explain product API endpoints"
```

A useful message says what changed. Common prefixes include `feat:`, `fix:`, `docs:`, `test:`, and `chore:`.

## 5. Push and open a pull request

```bash
git push -u origin feature/describe-your-change
```

Review the diff on GitHub and create a pull request when working with collaborators.

## 6. Keep commits meaningful

- Make one logical change per commit.
- Do not create empty or duplicate commits just to increase a count.
- Run the relevant exercise before committing.
- Never include passwords, API keys, or personal data.

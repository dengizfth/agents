# Git Workflow & Commit Rules

## 1. Branch Rules
- **Do NOT** change branches automatically. Always stay on the current active branch.
- **Do NOT** push changes to a remote repository automatically. Only push if explicitly instructed (e.g., "Push to origin feature/xyz").

## 2. Commit Strictness
- **Never Auto-Commit:** Do not execute `git commit` without explicit permission from the user.
- **One File, One Commit (When Instructed):** If the user says "Commit these changes", you MUST commit each changed file separately, unless the changes are logically inseparable.
    - **Good:** `git add app/src/.../UserDao.kt` -> `git commit -m "feat(data): add UserDao"`
    - **Bad:** `git add .` -> `git commit -m "update files"`

## 3. Commit Message Format (Conventional Commits)
- Use standard prefixes:
    - `feat:` (new feature)
    - `fix:` (bug fix)
    - `refactor:` (code restructuring)
    - `perf:` (performance improvements)
    - `docs:` (documentation)
    - `chore:` (updating grunt tasks etc; no production code change)
    - `test:` (adding missing tests, refactoring tests)
- Example: `feat(domain): add user registration use case`

## 4. Exclusion Rules
- Before staging files, ALWAYS read `.agents/ignore-commits.txt`.
- Any file path or pattern matching the ignore list MUST NOT be staged or committed under any circumstance.

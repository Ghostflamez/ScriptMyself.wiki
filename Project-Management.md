# Project Management

- **Methodology**: Agile
- **Current sprint**: Sprint 0 (open-ended, requirements engineering)
- **Backlog / progress**: [GitHub Project board](https://github.com/users/Ghostflamez/projects/1) (single source of truth; fields `Status`: Todo / In Progress / Done, `Sprint`: Sprint 0)

## Workflow

1. All work is organized around GitHub issues, created from the issue templates (requirement / spike / docs / bug). Issues and PRs are written in English.
2. Branch off `main` as `<type>/<issue>-<slug>` (`type` ∈ `req`, `spike`, `docs`, `fix`, `chore`).
3. Conversation context for the issue is kept in `notes/issue-<number>-<slug>.md` in the main repository.
4. Wiki changes are committed and pushed separately; the commit message starts with `#<issue>`, and the commit hash is recorded in the note and the PR.
5. Open a PR (title follows Conventional Commits; description contains `Closes #<issue>`).
6. **Before merging**, the last commit condenses the note into `AGENTS.md` and deletes the note.
7. Merging the PR closes the issue automatically.

## Labels

| Label | Purpose |
| --- | --- |
| `type:requirement` | Requirements-engineering task |
| `type:spike` | Time-boxed investigation / prototype |
| `type:docs` | Documentation changes |
| `type:bug` | Defect |
| `type:chore` | Tooling, configuration, maintenance |
| `sprint-0` | Issue in Sprint 0 scope |

## Initial backlog candidates

Carried over from the original README roadmap; to be turned into issues and added to the board:

- Define minimal DSL syntax (sequential, branching, parallel)
- Implement interpreter (Python prototype)
- Add interactive CLI for script execution
- Integrate reminders & habit-tracking
- User testing with ADHD/procrastination groups

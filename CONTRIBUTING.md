# Contributing to Tapestry (TowerCrawlerAI)

Org-wide defaults for every repo in the **TowerCrawlerAI** org (the **Tapestry** text-adventure /
dungeon-crawler engine). The authoritative process design is
`wiki/operationalize/60-pipeline-and-agents.md`; this file is the short, repo-facing version.

## The work queue

Work is **intake → agent → PR → review → merge**, with GitHub Issues as the visible backlog.

- An issue labeled **`agent-task`** is a unit of agent work. Use the **Agent task** issue form.
- The issue body **is the brief**: objective · repo+files · current seam · target shape · tests ·
  acceptance criteria. Vague issues are not agent-ready.
- Add **`blocked`** when an issue has an unmet dependency or needs owner provisioning.
- Add **`pilot`** for process-shakedown items.

## The agent contract

Every agent (cloud or local) that claims an `agent-task` issue:

1. **Branch from `main`** — `feat/<issue#>-<slug>`. **Never commit to `main`.**
2. Implement only what the issue scopes; **add tests that verify behavior, not shape.**
3. Run lint + tests **locally green before** opening the PR.
4. Open a PR that says `Closes #<issue>`; request review.
5. **`/code-review` on the diff is the merge gate** (single-account org → process-enforced review).
6. The owner merges; the tag → promote pipeline takes it from there.

## Hard rules

- **Never commit to `main`** — all changes land via a reviewed PR from a feature branch.
- **No PR merges without a review** (`/code-review` on the diff).
- **Build/test against emulators only.** Never real credentials; **no service-account JSON in any
  repo, ever** — secrets reach services via env var / mounted secret / GitHub Environment secret.
- **Git-mutating background agents work in their own clone/worktree**, never the shared working dir.

See each repo's own `CLAUDE.md` and the workspace-root `CLAUDE.md` for repo-specific guidance.

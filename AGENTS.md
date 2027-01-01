# Implementation workflow

Bars and Barbells is an independent, multi-user workout tracking PWA for Vivek, Rishabh and Harsh. The product owner approves scope and accepts completed stories.

## Working on a story

1. Inspect Git status, the current branch, `docs/PROGRESS.md`, `docs/BACKLOG.md` and the relevant foundation documents before changing files.
2. Implement one user story per implementation session. Establish its scope, dependencies and measurable acceptance criteria before work begins. Ask the product owner to resolve decisions that block the story.
3. Use a dedicated feature branch from the agreed base branch for each story, such as `feature/us-00-01-repository-foundation`. Preserve existing uncommitted work. The initial repository foundation may establish the first commit on `main` when no base commit exists.
4. Keep changes within the story. Follow the approved stack, prioritize security and maintainability, and record proposed changes to product or technical decisions in `docs/DECISIONS.md` for review.
5. Validate the acceptance criteria. Run applicable tests, type checks, lint checks and builds when available. For documentation-only stories, check consistency, links, file structure and Git diff. Record checks actually run and any blockers.
6. Make small, coherent local commits as work becomes independently verifiable. Inspect staged changes before committing. Exclude secrets and generated artifacts. Push or merge only when authorized.
7. Update affected documentation, backlog status, progress and decisions with the implementation. Mark the story implemented and pending product owner review after self-review and validation. Report the changes, test results, commit reference, assumptions and unresolved issues.
8. A story is accepted only after product owner review and approval. Keep review feedback within the story until its acceptance criteria are satisfied.

## Project safeguards

- Follow the approved stack in `docs/ARCHITECTURE.md` and the confirmed scope in `docs/PRD.md`.
- Protect each user's data using database-enforced authorization and appropriate storage access policies. Never rely solely on client-side authorization.
- Keep privileged credentials out of the browser, documentation, Git and logs.
- Document unresolved requirements and design decisions as TBD. Obtain approval before treating them as confirmed.
- Maintain the zero recurring operating cost target and the 30-day production release target. Flag constraints that threaten either target.
- Keep the product independent of ChatGPT subscriptions at runtime.

# PendriveAgent Documentation

Architecture documentation (C4 level 2, diagrams as code) of the agent in the `Pendrive_agent_HealthCheck` repository. There is no source code here.

## Where things are
- `docs/description.md`: architecture description.
- `docs/diagrams/`: Mermaid sources. Files ending in `-v1` are the first versions, kept for comparison: do not change them.
- `docs/decisions-and-adjustments.md` and `docs/v1-comparison.md`: why the diagrams changed.

## Rules for this repo
- The real code is the source of truth. Check every statement and diagram against `Pendrive_agent_HealthCheck`.
- The final diagrams also appear in `README.md`: keep both copies equal.
- Record gaps honestly instead of describing intended behavior.
- There are no automated checks: render the Mermaid diagrams before finishing.

## Working rules
- Everything in the repository is in English: code, comments, docs, commits and PRs. Talk to the owner in informal Brazilian Portuguese.
- Do only what was asked. Suggest extras instead of adding them.
- Run the checks above before saying something is done, and report what you did not test.
- Work on a short branch and ask for approval before committing or pushing.
- Never commit secrets or personal data.
- At the end of a session, update `docs/STATUS.md`: what changed, what failed and the next step. Keep it short and remove what is no longer true.

@docs/STATUS.md

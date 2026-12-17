## GitHub Actions cost discipline

Owner instruction (2026-10-16): use the smallest sufficient checks for affected components. Shared changes require checks for every affected site. Documentation-only changes do not need the full browser suite; never bypass mandatory policy/security checks. Report checks actually run and anything unverified; never claim unrun tests passed.

- Reuse valid results for the same SHA and check scope. Do not duplicate runs without a reason; diagnose the previous result before rerunning. A changed environment, scope or failed infrastructure can justify another run.
- If the included allowance is exhausted, establish the owner's approved budget before any paid run. Never increase spending limits or enable paid usage yourself.
- Owner instruction (2026-10-19): the owner's Mac is approved for required checks, including heavy and browser suites. The owner's working Chrome is also authorized when useful. Do not ask for separate or per-run permission for the Mac or Chrome. This supersedes the earlier Mac/browser restrictions. Complete the checks needed for authorized work and reuse valid results.
- Preserve backup jobs and security coverage.

Workflow recommendations require separate implementation and verification; these instructions do not mean the settings below are already configured:

- Cancel obsolete verification runs with appropriately scoped concurrency; do not interrupt deployments.
- Cache dependencies and browsers with correct keys for OS/architecture, lockfile, runtime and browser/test-tool versions as applicable.
- Prefer event-driven dispatch over frequent no-change polling in Actions.
- Group compatible dependency updates without delaying or losing security coverage.

Saving this policy does not authorize workflow changes, CI dispatch, commit, push or PR creation. Publish instruction changes later only within an explicitly authorized repository task.

## Always offer a verified terminal deployment option

When discussing or preparing a deployment, always offer a verified direct terminal deployment without GitHub Actions if the project supports it, including when the Actions allowance is exhausted. First read package scripts, Wrangler/deployment configuration and environment/account guards; never invent a universal production command.

Give the working directory, exact command, target account, Worker/project and URL, staging versus production, prerequisites, required checks and migrations. If execution is unavailable, give the owner the steps. If no supported terminal deployment exists, say so and offer to prepare a safe procedure.

This preference does not authorize arbitrary deployments, access, secrets or billing changes. Local checks and Chrome use have standing owner authorization as stated above. Preserve required checks and approval gates; never bypass them to deploy directly. Do not change the paid budget.

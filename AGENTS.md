# aurora

See `README.md`.

## Guardrails

These win over any other line in this repo, CLAUDE.md included. If one contradicts them, follow the guardrail and rewrite that line in the same PR.

1. **Merging.** A change reaches `main` only through a PR with a green CI, **or**, when GitHub Actions is not available (billing, outage), a PR comment showing that the same gates passed locally on top of `origin/main`: commit SHA, commands, results (`pre-commit run --all-files`). A repo with no CI uses the comment route. Agents merge once this holds; do not wait for Actions or for the owner. Product approvals a repo asks for (UI screenshots, content or research direction) are not merge permissions and still apply. Never use `--no-verify`, never force push or push straight to `main`.
2. **Deploying.** Only through GitHub Actions, **or**, when Actions is not available, by hand from `origin/main` with the same steps as the deploy workflow, in the same order. The manual route is pre-authorized: run it without asking. No feature branch, no dirty tree, no improvised command. Stop only for a failed gate, a `cdk diff` change that no merged PR declares, or one on the always-ask list.
3. **Is Actions really unavailable?** The billing block is a red check with **zero steps**. A failed job that ran steps is a real failure: fix it.

   - Tell them apart: `gh api repos/{owner}/{repo}/actions/runs/<run-id>/jobs -q '.jobs[]|{name,steps:(.steps|length)}'`.
4. **Always ask first**, declared or not: deleting or replacing anything that holds data or identities (table, bucket, user pool, KMS key, hosted zone), the deploy role or its OIDC trust, DNS records, a new service with a fixed monthly cost. Also secret or parameter writes and data deletion.

## Project docs

These drive every decision. Read the one that covers your change, follow it, and update it in the same PR.

- `README.md`: setup, run, operate.
- `docs/ARCHITECTURE.md`: before changing code or infrastructure.
- `docs/STYLEGUIDE.md`: before changing anything a user sees.

## Monthly audit (security and cost)

When you start work here, run `gh issue list --label monthly-audit --state all --limit 1 --json number,createdAt,state`. If the last one is over 30 days old, or there is none, finish your task first, then audit: open the report issue (label `monthly-audit`), review code, running cloud resources, cost and attack surface, file one `security` or `cost` issue per finding, close the report with a summary. Read-only: fix nothing, never write a secret's value; in a public repo report security findings privately.

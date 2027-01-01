---
name: runway-implement
description: Implement one GitHub issue using Runway defaults or optional checkout and base branch overrides. Clear Standards and Spec reviews and open a linked draft PR.
---

# Runway implementation

Invoke with `$runway-implement #123` in the target repository or pass `OWNER/REPO issue #123` explicitly. For manual runs, add `worktree=false` to use the current checkout, `base=release/1.x` to target another branch, or both.

## Prepare

- Resolve the repository and issue, then read the issue, linked spec, and repository guidance. Stay within the issue scope and agreed test boundaries. Ask for human input in T3 if material scope, acceptance criteria, or a necessary test boundary is unclear.
- For a Runway implementation run, use the launcher's verified project configuration and enrollment. Preserve its pinned configuration commit, target branch and base commit, and verify the assigned checkout and issue branch. A conflicting override requires Runway to provision the run with the requested setup before implementation begins.
- For a manual run, identify the target repository's remote default branch and pin its fetched commit as the configuration commit. Read `.r4-runway/config.yaml` from that commit, even when an override is supplied. Require integer `version: 1` and an explicit `baseBranch`. Treat missing, malformed, duplicate, unknown, or unsupported configuration as a blocker.
- Use the configured `baseBranch` unless the user supplies `base` for a manual run. Resolve the selected branch on the same remote and pin its commit for implementation and review. When the selected branch is the default branch, reuse the configuration commit. Report an unavailable selected branch as a blocker, and use the resolved branch as the PR base.
- Use a separate Git worktree by default for manual runs, named with the project/repository name and issue number (for example, `<repo>-issue-123`). With `worktree=false`, use the current checkout if it is clean. In either case, start an issue branch such as `runway/issue-123` at the pinned base. Resume an existing branch only when it belongs to this run and uses the same base. Preserve existing branches and work.
- Load the `implement`, `tdd`, `code-review`, and `pr` skills committed in the repository. If any of them is missing, report a blocker before implementing.

## Implement and review

1. Follow `implement` in the selected checkout with the issue and linked spec. Use `tdd` for behavior changes, run the repository checks, and commit the scoped change on the issue branch.
2. Use `code-review` against the recorded base commit and the issue or linked spec. The review started by `implement` counts as round one. Each round runs fresh Standards and Spec reviewers in parallel on the same revision.
3. Fix actionable findings, rerun the relevant checks, commit the fixes, and start the next round on the updated revision. Stop when both reviewers clear the same revision or after **eight rounds**. At the cap, summarize any remaining findings and ask before running more rounds. Require both reviews to clear before publishing and report a blocker if either review is unavailable.

## Publish

1. Run the applicable repository checks on the final revision, including typecheck and the full test suite where available. Push the issue branch and open or update one linked draft PR for the run against the selected target branch. Use `pr` to write its body with issue linkage and actual before-and-after evidence (test commands and results).
2. For a Runway implementation run, use the host Runway PR client (socket and run ID from the launch prompt) to obtain scoped push access, save the draft PR, and refresh required CI. Never read or request the GitHub App private key. Continuations of the same run push to the same branch and update the existing draft rather than creating a duplicate.
3. For a Runway implementation run, verify required CI on the draft's exact current head before reporting it ready for human review. Pending, missing, failed, unavailable, or head-changed checks leave the handoff incomplete; a passing result on a prior head provides no success signal. Fix in-scope CI failures, push the updated head, update the draft, and re-check. Report a blocker in T3 when checks cannot be completed. Leave review, base branch updates, and merging to the repository's human review process.
4. Report the PR URL, head SHA, checks, and final Standards and Spec status. For a Runway run, preserve the association between the issue, thread, branch, and PR.

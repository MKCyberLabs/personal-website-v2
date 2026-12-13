# Engineering Standard V1.0 adoption

This change adds agent instructions only. It does not migrate the site. An authorized coordinator supplies the three files listed in standard.lock.json from the pinned publication commit through the approved private channel. First verify SHA256SUMS against the pinned manifest hash and the supplied policy bytes against the individual hashes. Place only the required files in an ignored local .mk-qa/ directory; do not commit this directory. Missing or mismatched policy blocks agent work, not static builds or CI. Optional skills stay off by default.

At handoff, record the objective, status, commit, changes, constraints, actual tests, evidence, blockers and exact next action. A fresh session must validate policy and project scope before resuming.

Rollback: discard the disposable candidate worktree after preserving evidence, or revert only the documentation commit on an approved branch. Retain the migration branch and production configuration unchanged. Restore a previously approved policy only by selecting its immutable pin and revalidating hashes. Public publication, merge and deployment each require separate approval.

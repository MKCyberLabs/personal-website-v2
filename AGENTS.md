# Personal website V2 agent instructions

Project gate: HUGO-V1-DOCS-ONLY. Before acting, verify the authorized local policy files under .mk-qa/ against docs/engineering/standard.lock.json, then read ENGINEERING_STANDARD.md. If verification fails, stop agent work. Do not fetch the policy anonymously or add it to Git. Optional skills are off unless explicitly selected for a relevant task.

- Static portfolio site: Hugo Extended 0.143.0 and Node.js. Site content, layouts, assets and configuration live under hugo/.
- From the repository root, build with `hugo --source hugo` using Hugo Extended 0.143.0. For nonproduction checks use an explicit scratch output, cache and loopback base URL. Preview on 127.0.0.1 only and run `node --test` from the root.
- Work only in the assigned checkout and scratch directories. Never submit contact forms, access unrelated credentials, change hosting, publish, merge or deploy without separate approval.
- Successful changes preserve build and tests, use a verified policy snapshot, and have an evidence-backed fresh-session handoff. See docs/engineering/ADOPTION.md for bootstrap and rollback.

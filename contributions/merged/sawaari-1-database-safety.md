# Sawaari PR #1 — Make database setup non-destructive

- **Upstream:** [adityamallia7/sawaari](https://github.com/adityamallia7/sawaari)
- **Pull request:** [#1](https://github.com/adityamallia7/sawaari/pull/1)
- **Status:** Merged into `main`
- **Merged:** 23 December 2026

## Contribution

changes database setup to avoid destructive drops, creates database and tables only when absent, and uses INSERT IGNORE for demo seed rows; static SQL review completed, live MySQL integration testing pending

## Validation note

The PR description records the tests as authored but not executed before merge where applicable. The database change received static review; live MySQL integration testing remains unverified.

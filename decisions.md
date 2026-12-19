# Decision log

Real decisions from building [Threat-Intel Lakehouse AI](README.md), newest first.
Each entry: **constraint → options explored → choice → result**. The full architecture decision records (ADRs) live in the code repo; these are the public summaries.

Budget context for all entries: AWS Free Plan credits of $200 (until Jun 2027), then a self-imposed limit of about ₹1,000/month (~$12).

---

## D-008 · Merge PRs with merge commits; trunk-based branches · 19 Dec 2026
- **Constraint:** solo project, but it should follow team-grade delivery practice and keep history traceable to tickets.
- **Options:** GitFlow (`develop` / `rc` branches); trunk-based with squash merges; trunk-based with merge commits.
- **Choice:** trunk-based (`main` + short-lived branches), one spec change = one Jira story, PRs merged with merge commits titled by the PR; rebase merging disabled. Environments will be pipeline stages (merge → dev, version tag → prod with approval) in Phase 5, not branches.
- **Result:** every change on `main` is one PR, one ticket, with the original commits kept; no long-lived branches to keep in sync.

## D-007 · Secret scanning in three layers · 19 Dec 2026
- **Constraint:** code repos are private for now; GitHub's built-in secret scanning and push protection are a paid add-on for private repos.
- **Options:** pay for GitHub's add-on; rely on discipline; open-source scanner (gitleaks) locally and in CI.
- **Choice:** gitleaks pre-commit hook + a CI job that scans the full git history on every PR, pinned to one version with its download checksum verified; a third-party scanner app as an extra check. Credentials come from short-lived logins (`aws login`, later OIDC in CI), never long-lived keys.
- **Result:** ₹0; a planted test token was blocked at commit time; history scans clean.

## D-006 · Local-first development, cloud-verified phases · 19 Dec 2026
- **Constraint:** $200 of credits must cover ten months of learning; most dev iterations (Spark jobs, embedding runs, prompt tuning) don't need the cloud.
- **Options:** everything on AWS; everything local; paid local emulator for Glue/Athena/EMR; local first + one AWS run per phase.
- **Choice:** build and test locally (local model server, PySpark + Delta Lake, LocalStack, Qdrant), then run each phase once on AWS, tear it down and record the cost. One `TIL_TARGET=local|aws` setting; same code.
- **Result (estimate):** ₹2,000–4,000 saved over the roadmap; credits expected to last the whole Free Plan. Actuals go in the [cost log](cost-log.md).

## D-005 · Keep model calls in one AWS Region · 19 Dec 2026
- **Constraint:** all resources must stay in one Region (ap-south-1, Mumbai); on-demand model access was not yet enabled on the new account, and the only offered path was a cross-Region inference profile.
- **Options:** cross-Region inference; a hosted model on SageMaker (billed per hour while running); a local model server for development.
- **Choice:** no cross-Region inference. Develop against a local model server; use Bedrock in-Region once access is enabled, for evaluated results and demos.
- **Result:** data stays in one Region; ₹0 model cost during development.

## D-004 · Remove unused over-privileged IAM roles · 19 Dec 2026
- **Constraint:** least privilege; the account had leftovers from an earlier experiment.
- **Options:** keep them "in case"; review and delete.
- **Choice:** inventoried roles and log groups; deleted 5 unused roles (4 had broad PowerUser access) and 2 log groups; left AWS-managed and service-linked roles alone.
- **Result:** smaller attack surface before any project resources exist.

## D-003 · Budget alerts that ignore credits · 19 Dec 2026
- **Constraint:** credits offset the bill, so a normal budget shows $0 and never alerts, even while real usage burns credits.
- **Options:** rely on the credit balance; budget on net cost; budget on usage with credits excluded.
- **Choice:** a $12/month budget with credits excluded, alerts at 50/80/100% actual and 100% forecast, plus a daily cost-anomaly alert at $1.
- **Result:** an alert fires on real usage from day one, long before the credits run out.

## D-002 · Earn the extra credits without paid side effects · 19 Dec 2026
- **Constraint:** the Free Plan grants extra credits for guided activities, and some activities launch resources that keep billing if forgotten.
- **Options:** do all activities; do only the safe ones; skip them.
- **Choice:** completed the five activities that leave nothing running; skipped the ones that launch instances or databases.
- **Result:** $200 of credits in total; ₹0 spent.

## D-001 · Private code, public portfolio · 18 Dec 2026
- **Constraint:** work in progress should not be public, but recruiters need something to see now.
- **Options:** public repos from day one; private repos with no showcase; private repos plus this public portfolio.
- **Choice:** private code repos; this public repo carries architecture, decisions, costs and demos; code goes public after a full-history secret scan.
- **Result:** visible progress from week one without exposing unfinished work.

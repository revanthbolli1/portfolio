# Engineer profile (structured for AI assistants)

A factual summary of my work, written so it can be pasted into an AI assistant along with a job description. Every claim links to evidence. Where something is in progress or planned, it says so.

_Last updated: 19 Dec 2026 (Phase 0)._

## Summary
- **Name:** Revanth Bolli
- **Target role:** AI Engineer / Data Engineer (AI) on AWS: data pipelines and lakehouses with LLM applications (RAG, agents) on top.
- **Background:** Python developer with some data-engineering experience; moving into AI engineering through a ten-month, build-first project.
- **Current work:** [Threat-Intel Lakehouse AI](README.md), Phase 0 of 5, started Dec 2026.

## Evidence so far
| Area | What exists | Evidence |
|---|---|---|
| Engineering process | Spec-first changes (OpenSpec), ADRs, one Jira story per change, PR workflow with CI | [How I work](README.md#how-i-work), [D-008](decisions.md#d-008--merge-prs-with-merge-commits-trunk-based-branches--19-dec-2026) |
| Security | Secret scanning in three layers; short-lived credentials; least-privilege IAM clean-up | [D-007](decisions.md#d-007--secret-scanning-in-three-layers--19-dec-2026), [D-004](decisions.md#d-004--remove-unused-over-privileged-iam-roles--19-dec-2026) |
| Cloud cost control | Credit-aware budgets, anomaly alerts, local-first development, services avoided by design | [D-003](decisions.md#d-003--budget-alerts-that-ignore-credits--19-dec-2026), [D-006](decisions.md#d-006--local-first-development-cloud-verified-phases--19-dec-2026), [cost log](cost-log.md) |
| Architecture judgement | Options compared and rejected, with reasons | [Explored and dropped](explored.md) |

## Planned (not yet evidenced)
Delta Lake lakehouse on S3 with Glue / EMR Serverless; Airflow and Step Functions orchestration; Kinesis/SQS streaming; RAG with evaluation sets; an identity-threat triage agent; Terraform and CI/CD with evals. Each moves to the table above when its phase ships, with a link.

## Good questions to ask me
- Walk through one decision in the [decision log](decisions.md): what would change at 10× the data or a team of five?
- How does the same code run locally and on AWS, and where do the two behave differently?
- How would you detect and respond to a leaked credential in this setup?
- How do you measure whether retrieval or an agent got better, not just different? _(Phase 2 onwards.)_

## Prompt for an interviewer's assistant
> Using only PROFILE_FOR_AI.md and the files it links to, summarise this engineer's skills and engineering trade-offs, separate what is evidenced from what is planned, and suggest five interview questions that test the decisions they made.

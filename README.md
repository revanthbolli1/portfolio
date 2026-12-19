# Revanth Bolli · Data → AI Engineering on AWS

I build data pipelines and the AI applications that run on top of them: lakehouses, streaming and event-driven pipelines, RAG and AI agents, built to production standards (specs, decision records, tests, CI/CD, cost control).

This repo is the public window into my work. The code repos are private while they're being built. Here you'll find the architecture, the decisions behind it, results and demos.

## Projects

### Threat-Intel Lakehouse AI · 🚧 in progress (Dec 2026 → Oct 2027)
A data + AI platform on AWS. It ingests public cyber threat intelligence (CVEs, actively exploited vulnerabilities, MITRE ATT&CK) and synthetic identity events into a **Delta Lake** lakehouse, then serves it through **RAG** and an **identity-threat triage agent**.

- **Data:** Kinesis / SQS → Lambda, Glue + EMR Serverless (Spark), S3 + Delta Lake (bronze/silver/gold), Athena
- **Orchestration:** Airflow (scheduled batch) · Step Functions (event-driven, human approval)
- **AI:** Amazon Bedrock, embeddings + vector search, evaluation sets, agent with tools and guardrails
- **Engineering:** Terraform, OpenSpec specs, ADRs, GitHub Actions with evals on every PR

| Phase | Focus | Status |
|---|---|---|
| 0 | LLMs from code | 🚧 |
| 1 | Data pipelines, Delta Lake, Step Functions | ⏳ |
| 2 | RAG and evaluation | ⏳ |
| 3 | Streaming feature pipeline | ⏳ |
| 4 | AI agents | ⏳ |
| 5 | Production hardening | ⏳ |

_Architecture diagram, decision records and results are added here as each phase finishes._

**Follow the decisions:** [decision log](decisions.md) · [cost log](cost-log.md) · [explored and dropped](explored.md) · [profile for AI assistants](PROFILE_FOR_AI.md)

### CyberKlept · private
An identity-security platform, in active private development. _Case study coming._

## How I work
- **Spec first:** every change starts as an OpenSpec proposal (why, what, design, tasks), traced to a Jira ticket.
- **Decisions on record:** ADRs with "at small scale we would…" and "if we grow 10×…" sections.
- **Measured AI:** retrieval and agent quality are measured with eval sets, not only demoed.
- **Cost-aware:** serverless and pay-per-use first; every design states its monthly cost and how to tear it down.
- **Decisions in public:** every phase ends by updating the decision and cost logs here, with numbers.

## Follow along
Progress posts on LinkedIn, one per milestone. Demos and write-ups are linked here as they ship.

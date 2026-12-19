# Cost log

What the project actually costs, month by month. Amounts in USD as AWS bills them, with INR at about ₹85/$ (prices exclude 18% GST).

**Budget:** AWS Free Plan credits of $200 until Jun 2027, then a limit of about ₹1,000/month (~$12).
**Guardrails:** monthly budget with credits excluded (alerts at 50/80/100%, forecast 100%), daily anomaly alert at $1, teardown after every AWS session.

| Month | Phase | AWS usage | Credits used | Paid | What drove it | What I changed |
|---|---|---|---|---|---|---|
| Dec 2026 | 0 | $0.00 | $0.00 | ₹0 | Account setup, budgets, IAM clean-up only | — |

## Things kept off the bill on purpose
| Service or pattern | Why it is avoided | Used instead |
|---|---|---|
| Always-on EMR clusters | Billed per hour while idle | EMR Serverless, per job |
| Managed Airflow (MWAA) | Always-on environment | Airflow in local Docker |
| SageMaker real-time endpoints | Billed per hour while up | Bedrock on demand, local models in dev |
| OpenSearch Serverless | Minimum capacity billed even when idle | Open-source vector DB (Qdrant) |
| NAT gateway | Hourly charge plus data processing | No private subnets needing internet; VPC endpoints if required |
| Kinesis left running | Billed per shard-hour | Created for a test session, then destroyed |

Each phase's AWS verification run is added here with its real cost.

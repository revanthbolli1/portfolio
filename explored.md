# Explored and dropped

Options I looked at seriously and did not take (yet), with the reason. Knowing why *not* is half of every design decision.

| Option | Area | Why not now | Revisit when |
|---|---|---|---|
| n8n workflow automation | Orchestration | Overlaps with Airflow and Step Functions, which are what data teams use; would split focus | Phase 5, for no-code ops alerts |
| OpenSearch Serverless as the vector store | RAG | Minimum capacity is billed even when idle, far above the budget | A team budget, or vector search at real scale |
| Cross-Region Bedrock inference | Models | Breaks the one-Region rule for data | Never for this project |
| SageMaker real-time endpoint for a model | Models | Billed per hour while running | A custom fine-tuned model needs hosting |
| Managed Airflow (MWAA) | Orchestration | Always-on environment cost | Several people share the DAGs |
| LocalStack Pro (Glue, Athena, EMR emulation) | Local dev | Paid; local Spark plus one AWS run per phase covers it | — |
| GitHub secret scanning on private repos | Security | Paid add-on for private repos; gitleaks covers it for free | Repos go public (then it is free) |
| GitFlow (`develop` / `rc` branches) | Delivery | Merge overhead with one developer and no release train | Versioned releases to several environments |
| Fine-tuning on the laptop GPU | Models | 4 GB of VRAM; small gains for this use case | A clear eval gap that prompting and RAG can't close |

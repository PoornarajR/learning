# Data Engineering and AI Learning Path

A hands-on learning path for SQL, Databricks, Snowflake, and LLM application engineering. These are reference repositories; the goal is to build original work and document what I learn.

## Reference repositories

| Area | Repository | What to study |
|---|---|---|
| SQL transformations | [dbt-labs/dbt](https://github.com/dbt-labs/dbt) | SQL models, tests, macros, documentation, project conventions |
| Databricks lakehouse | [Databricks medallion pipeline](https://github.com/andresolguin/databricks-medallion-lakehouse-pipeline) | PySpark, Delta Lake, Bronze/Silver/Gold, data quality, dimensional modeling |
| Snowflake platform | [Snowpark Python](https://github.com/snowflakedb/snowpark-python) | Snowpark Python API, examples, tests, developer workflow |
| Snowflake examples | [Snowflake samples](https://github.com/Snowflake-Labs/sf-samples) | Examples across data engineering, Snowpark, dbt, and AI |
| LLM applications | [LangChain](https://github.com/langchain-ai/langchain) | Retrieval, tool integration, and LLM application patterns |

Popularity is one signal. Check activity, documentation, license, and whether an example is supported before adopting it.

## Study sequence

### SQL and data modeling
- Build staging, intermediate, and mart models using dbt.
- Add tests for uniqueness, nullability, relationships, and business rules.
- Document model grain and assumptions; practice incremental models and safe backfills.

### Databricks and Delta Lake
- Build a Bronze/Silver/Gold pipeline with PySpark and Delta.
- Handle duplicates, schema changes, late data, and reruns.
- Add quality checks and orchestration. Compare batch and streaming tradeoffs.

### Snowflake
- Recreate a small part of the project with Snowflake SQL and Snowpark Python.
- Practice transformations and deployment basics.
- Keep credentials outside the repository; never commit keys or tokens.

### LLM and retrieval
- Add question answering over project documentation or curated public data.
- Return citations to retrieved sources.
- Create an evaluation set; track answer quality, latency, and cost.
- Test unsupported questions and prompt injection in retrieved content.

## Portfolio project

Build an original project that connects these skills: ingest public data, transform and test it, publish curated tables, and add a grounded question-answering feature. Document only what is implemented, including architecture, decisions, limitations, and setup.

## Progress log

Record the date, what was built, one technical decision, and an issue debugged. Mark milestones complete only when the implementation is in this repository.

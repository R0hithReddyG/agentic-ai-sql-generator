# How it works, and what changes at scale

A walkthrough of one question, then what running this for many users would take.
For the reasoning behind the design, see [ARCHITECTURE.md](ARCHITECTURE.md).

## One question, end to end

Question: **"Total revenue by product category"**. Follow along with:

```bash
python main.py -q "Total revenue by product category" --show-trace
```

| Step | LLM calls | What happens |
|---|---|---|
| 1. Intent | 1 | Extracts entities and metrics. A vague question ("Show me the numbers") stops here and asks for clarification. |
| 2. Schema | 0 | Reads tables, columns, keys and common values from the live database (cached for 5 minutes), and adds business rules such as "revenue excludes cancelled orders". |
| 3. Plan | 1 | Chooses a single query and the tables it needs. |
| 4. Generate | 1 | Writes SQL. The mock model deliberately uses a wrong column here, `p.category_name`. |
| 5. Validate | 0 | Fails with `Unknown column: category_name`. The query never reaches the database. |
| 6. Recover | 1 | Gets the SQL, the error and the schema, and returns a fix: `p.category`. |
| 7. Validate again | 1 | Static checks pass, then an LLM reviews the logic. |
| 8. Execute | 0 | Runs on a read-only connection with a 10 s timeout and a 1,000-row cap. |
| 9. Verify | 1 | Heuristics and an LLM judge check that the rows answer the question. |
| 10. Answer | 1 | Turns the rows into a sentence, returned with the SQL, confidence, caveats and trace. |

That is 7 LLM calls. A question that works first time takes 6, and the default retry
limit caps any question at 15.

## What changes at scale

**Latency.** Database and validation work takes milliseconds; the sequential LLM calls
dominate. At an assumed 1-2 s per call, 6 calls take about 6-12 s. This is an estimate:
measure it with `python -m eval.benchmark --provider openai`. To reduce it, merge steps, use
a smaller model for intent and verification, and cache SQL for repeated questions.

**Cost.** Cost is roughly tokens per question x model price. The mock estimates about 3,200
tokens per question, so 100,000 questions a day is about 320M tokens. Schema linking keeps
prompts from growing with the size of the database.

| Area | Today | Needed at scale |
|---|---|---|
| Session memory, schema cache | In process | Redis, shared by all workers |
| API | One process, no authentication | Replicas behind a load balancer, with SSO or API keys and per-user quotas |
| Database | SQLite demo | Warehouse read replica (PostgreSQL support exists but is untested) |
| Data access | One read-only connection | A database role per tenant, row-level security, masked personal data |
| Table selection | Keyword matching | Embedding search over table descriptions |
| Monitoring | Trace in each response | Exported traces, with alerts on failure rate, latency and cost |
| Accuracy | 18 benchmark questions | Regular evaluation on labelled real questions |

## Impact and the main risk

People who don't write SQL can answer routine questions themselves, analysts get fewer
one-off requests, and shared definitions keep metrics consistent.

The main risk is a **plausible but wrong answer**, not a destructive query. Showing the SQL,
confidence and caveats helps users check a result, but only maintained business definitions
and continuous evaluation reduce how often it happens.

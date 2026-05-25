# Architecture

The pipeline is defined declaratively in
[`pipelines/alpaca_claude_pipeline.yaml`](pipelines/alpaca_claude_pipeline.yaml)
and executed by `YamlPipelineExecutor` in `yaml_reader.py`. Workers are
Python threads that communicate through shared `multiprocessing.Queue`s.

```mermaid
flowchart LR
    HF[("yahma/alpaca-cleaned<br/>(HuggingFace)")]

    Alpaca["AlpacaProducer<br/>×1"]
    Claude["ClaudeScheduler<br/>×5<br/>(retry w/ backoff)"]
    Postgres["PostgresMasterScheduler<br/>×2"]
    Jsonl["JsonLinesScheduler<br/>×1"]

    PQ(["PromptQueue"])
    PGQ(["PostgresUploading"])
    JLQ(["JsonLinesUploading"])

    PGDB[("Postgres<br/>prompts table")]
    JLF[("output/prompts.jsonl")]

    HF --> Alpaca
    Alpaca --> PQ
    PQ --> Claude
    Claude --> PGQ
    Claude --> JLQ
    PGQ --> Postgres
    JLQ --> Jsonl
    Postgres --> PGDB
    Jsonl --> JLF
```

## How to read it

- **Rounded rectangles** are queues (`multiprocessing.Queue`).
- **Plain rectangles** are worker classes; `×N` is the `instances:` count
  from the YAML.
- **Cylinders** are external systems (data source / sinks).
- A worker with multiple outgoing queues (`ClaudeScheduler`) **fans out** —
  every record is put on *all* of its `output_queues`.
- Workers shut down automatically after their input queue has been idle for
  10 seconds.

## Why these instance counts

- `AlpacaProducer ×1` — single producer is enough; it just iterates a
  DataFrame.
- `ClaudeScheduler ×5` — the bottleneck. The (fake) Claude call sleeps
  ~1s per request, so parallelism here drives throughput.
- `PostgresMasterScheduler ×2` — DB inserts are cheap but blocking; two
  workers keep up with five Claude workers without contention.
- `JsonLinesScheduler ×1` — **must stay at 1**. All instances would append
  to the same file and interleave writes.

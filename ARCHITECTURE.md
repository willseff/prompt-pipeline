# Architecture

The pipeline is defined declaratively in
[`pipelines/alpaca_claude_pipeline.yaml`](pipelines/alpaca_claude_pipeline.yaml)
and executed by `YamlPipelineExecutor` in `yaml_reader.py`. Workers are
Python threads that communicate through shared `queue.Queue`s.

## Tread-pool + queue pattern

Each stage is implemented as **N long-lived worker threads** that loop on
`queue.get(timeout=10)`. The producer emits items onto a queue, consumer
threads pull from it. Concurrency at each stage is bounded by the worker
count, not by spawning a thread per item.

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

Legend: **rectangles** are worker threads, **rounded rectangles** are
`queue.Queue`s, and **cylinders** are external data sources and sinks
(HuggingFace, Postgres, the JSONL file).

## What each worker does

- **AlpacaProducer** — downloads the `yahma/alpaca-cleaned` dataset from
  HuggingFace, keeps the first `NUM_PROMPTS` rows, and pushes each
  `instruction` string onto `PromptQueue`.
- **ClaudeScheduler** — pulls a prompt off `PromptQueue`, calls the
  (fake) Claude client with recursive exponential backoff on transient
  `503` errors and pushes the resulting `(prompt, response, response_time)` tuple out to both
  `PostgresUploading` and `JsonLinesUploading`.
- **PostgresMasterScheduler** — pulls a tuple off `PostgresUploading`
  and hands it to a short-lived `PostgresWorker` that opens a SQLAlchemy
  connection and `INSERT`s a row into the `prompts` table.
- **JsonLinesScheduler** — pulls a tuple off `JsonLinesUploading`,
  serializes it as one JSON object, and appends a single line to
  `JSONL_OUTPUT` (default `output/prompts.jsonl`).

Note: the Claude worker is mainly I/O-bound so it doesn't really benefit from a thread pool. The
same concurrency could be achieved with an async client in a single
thread. It's threaded here anyway for consistency with the rest of the
pipeline, and you can imagine that a real version of this stage might
also do some CPU-bound work (local pre/post-processing, tokenization)
where running multiple workers improve performance.

Beneift of pool+queue model gives this pipeline specifically:

## Why these instance counts

- `AlpacaProducer ×1` — single producer is enough; it just iterates a
  DataFrame.
- `ClaudeScheduler ×5` — the bottleneck. The (fake) Claude call sleeps
  ~1s per request, so parallelism here drives throughput.
- `PostgresMasterScheduler ×2` — DB inserts are cheap but blocking; two
  workers keep up with five Claude workers without contention.
- `JsonLinesScheduler ×1` — **must stay at 1**. All instances would append
  to the same file and interleave writes.

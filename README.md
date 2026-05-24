# prompt-pipeline

A threaded, YAML-driven pipeline that pulls instructions from the
[`yahma/alpaca-cleaned`](https://huggingface.co/datasets/yahma/alpaca-cleaned)
dataset, fans them through a (fake) Claude client with exponential backoff,
and writes the resulting `(prompt, response, response_time)` records to both
PostgreSQL and a JSON Lines file.

## Quick start

Assumes you have `uv` installed and a local Postgres running on `localhost`
with a `postgres` database reachable as user `williamli` (no password).

```bash
uv sync
uv run python main.py
```

That's it — 20 prompts will be pulled, processed, written to the `prompts`
table, and appended to `output/prompts.jsonl`.

See below for more detailed instructions on how to use custom settings

## Requirements

- Python `>= 3.14`
- [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip`
- A reachable PostgreSQL instance (local is fine)

## Install

Using `uv` (recommended — it reads `pyproject.toml` / `uv.lock`):

```bash
uv sync
```

Or with `pip`:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Configure

The pipeline reads its connection / runtime settings from environment
variables. All have defaults, so you only need to set the ones you want to
override.

| Variable       | Default               | Used by                | Purpose                                  |
| -------------- | --------------------- | ---------------------- | ---------------------------------------- |
| `PG_USER`      | `williamli`           | `main.py`, Postgres    | Postgres username                        |
| `PG_PW`        | _(empty)_             | `main.py`, Postgres    | Postgres password                        |
| `PG_HOST`      | `localhost`           | `main.py`, Postgres    | Postgres host                            |
| `PG_DB`        | `postgres`            | `main.py`, Postgres    | Postgres database name                   |
| `NUM_PROMPTS`  | `20`                  | `AlpacaProducer`       | How many instructions to pull from HF    |
| `JSONL_OUTPUT` | `output/prompts.jsonl`| `JsonLinesScheduler`   | Path of the JSONL output file            |

Example:

```bash
export PG_USER=myuser
export PG_PW=mypassword
export PG_HOST=localhost
export PG_DB=postgres
export NUM_PROMPTS=50
```

### PostgreSQL setup

`main.py` will automatically create the `prompts` table on startup if it
doesn't exist:

```sql
CREATE TABLE IF NOT EXISTS prompts (
    id BIGSERIAL PRIMARY KEY,
    prompt TEXT NOT NULL,
    response TEXT NOT NULL,
    response_time TEXT NOT NULL
);
```

You just need a database the configured user can connect to and write in.

## Run

With `uv`:

```bash
uv run python main.py
```

Or with the activated venv:

```bash
python main.py
```

This will:

1. Ensure the `prompts` table exists.
2. Load the pipeline definition from `pipelines/alpaca_claude_pipeline.yaml`.
3. Start all workers (1 Alpaca producer, 5 Claude workers, 2 Postgres
   uploaders, 1 JSONL writer) and wait for them to drain.

Workers stop automatically once their input queue has been idle for 10
seconds.

## Outputs

- **Postgres**: rows in the `prompts` table.
- **JSONL**: one JSON object per line at `output/prompts.jsonl` (or whatever
  `JSONL_OUTPUT` is set to).

## Project layout

```
.
├── main.py                              # entrypoint: ensures table, runs pipeline
├── yaml_reader.py                       # YamlPipelineExecutor: queues + workers from YAML
├── pipelines/
│   └── alpaca_claude_pipeline.yaml      # pipeline definition (queues + workers)
├── workers/
│   ├── AlpacaWorker.py                  # producer: pulls instructions from HF
│   ├── ClaudeWorker.py                  # fake Claude client + retry scheduler
│   ├── PostgresWorker.py                # consumer: inserts into `prompts`
│   └── JsonLinesWorker.py               # consumer: appends to JSONL file
└── output/
    └── prompts.jsonl                    # default JSONL output
```

## Customizing the pipeline

Edit `pipelines/alpaca_claude_pipeline.yaml` to change worker counts, swap
queues, or add new workers. Each worker entry specifies its Python `location`
(module) and `class`, plus optional `input_queue`, `output_queues`, and
`instances`. Note: the JSONL writer must stay at `instances: 1` since it
appends to a single file.

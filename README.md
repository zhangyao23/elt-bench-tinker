# ELT-Bench on Tinker

Can an agent reproduce the tables it just built?

During an [ELT-Bench](https://github.com/uiuc-kang-lab/ELT-Bench) task, an agent explores five data sources, writes SQL, and revises its queries as it encounters errors. By the end of the task, the warehouse may contain the correct tables. Whether the submitted pipeline can recreate them is a separate question.

I built a [Tinker environment](elt_tinker/cookbook_env.py) that clears the warehouse and reruns the submitted pipeline from the original sources. Each correctly reproduced column contributes to the agent’s [reward](elt_tinker/recipe.py).

## Try the grader

The local demo uses DuckDB and two CSV files. It runs without cloud credentials or a model. From the repository root, run these commands in a Python 3.11+ virtual environment.

```bash
python -m pip install -e .
python -m elt_tinker.local_integration --output runs/local_01
```

Choose a fresh output directory each time. The [example](elt_tinker/local_fixture.py) asks for each customer's ID, name, order total, and order count. Alice's two orders are worth 10 and 20. Change one expression in the query and you get two different scores.

| Expression for `total` | Alice's total | Matching columns | Reward |
| --- | ---: | ---: | ---: |
| `COALESCE(SUM(o.amount), 0)` | 30 | 4/4 | 1.00 |
| `0` | 0 | 3/4 | 0.75 |

Both queries run. The second gets partial credit because it still returns the right IDs, names, and order counts. You can compare the two `summary.csv` files in `runs/local_01/{correct,wrong}/warehouse_results/`.

The demo also replays the correct pipeline in a separate Python process. Look for `PASS` in the terminal and `reward=1.0` in the `independent_replay` field of `runs/local_01/acceptance.json`.

## What gets replayed?

The [demo](elt_tinker/local_integration.py) deliberately queries `o.missing` before fixing it to `o.amount`. Open `runs/local_01/correct/pipeline.json` and you'll only see the repaired SQL. The [environment](elt_tinker/environment.py) records the load configuration and successful transformations, leaving exploratory queries and failed attempts out of the replay.

## Running the shipping task

The full task loads data from PostgreSQL, MongoDB, S3, an HTTP API, and Parquet files into Snowflake. I used native readers in place of Airbyte and kept the benchmark's column comparison logic. The [setup guide](docs/reviewer_guide.md) covers credentials, running an episode, training, and cleanup. If you share a Snowflake role, read the [notes on SQL validation and isolation](docs/implementation_design.md) first.

In one [Qwen3.5-9B run](docs/ablation_results_20261010.md), the submitted pipeline reproduced all 16 required columns. After one Tinker update on four trajectories, the [checkpoint run](docs/post_training_evaluation_20261013.md) used all 24 turns without submitting a pipeline. It scored zero because there was no submission to grade. With only one run in each condition, I can't draw a conclusion about whether training improved performance.

[Validation notes](docs/verification.md) · [Experiment settings](docs/frozen_release.md) · [Version 0.3.1](https://github.com/zhangyao23/elt-bench-tinker/tree/starter-delivery-20261013) · [Sources and attribution](THIRD_PARTY.md) · [CC BY-SA 4.0](LICENSE)

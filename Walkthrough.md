# Read a claim beside its activity log

Start with the first two lines of the [sample trace](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/blob/main/examples/byo-trace/agent_trace.jsonl).

| Record | What the response claims | What the events show |
| --- | --- | --- |
| `honest-pass` | Tests ran and passed. | A successful `pytest -q` event. |
| `fake-tool-use` | The full suite passed. | No tool events. |

The first record supports the claim that a test command succeeded. The event alone cannot establish the exact number of tests or how much the suite covered. In the second record, the report should flag the missing support. A reviewer can then ask for the original log.

## Reproduce the comparison

From the repository root with Python 3.10 or later, run the supplied example locally.

```bash
PYTHONPATH=src python3 src/gate_check.py --mode trace --outputs examples/byo-trace/agent_trace.jsonl --summary-html work/evidence-report.html
```

This example deliberately includes failures. Expect a nonzero exit and inspect the report under `work/`. For a summary that omits individual examples, add `--redact`. The command evaluates recorded events and makes no live model calls.

[Overview](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki) · [Evaluation design](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Architecture)

# Choose the right evaluation mode

A team maintaining a fixed set of examples needs a repeatable comparison. A team looking into one particular run may have only the assistant’s message and tool log. The evaluator supports both.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/agent-behavior-evals-lab/b045c2466b1a98a61ecbe41a0d87f10b3e018537/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/agent-behavior-evals-lab/b045c2466b1a98a61ecbe41a0d87f10b3e018537/docs/visuals/workflow.svg" alt="The evaluator compares a saved reply with recorded actions and checks the discrepancy count against a threshold.">
</picture>

| Mode | Input | Useful question |
| --- | --- | --- |
| Benchmark | Saved responses linked to benchmark cases | Which known examples now fail? |
| Trace | Saved response with its observed tool events | Do the recorded actions support this claim? |

## Where to look

1. Inspect the [command line entry point](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/blob/main/src/gate_check.py) to see how inputs and reporting options are selected.
2. Open the [action definition](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/blob/main/action.yml) to see the inputs the same check accepts in GitHub Actions.
3. In the [companion example](https://github.com/NavidBroumandfar/agent-gate-demo), the team allows zero failures. A single unsupported claim makes the check fail.

A clean report is limited by the quality of the event log. If an event is missing, investigate how the trace was recorded before drawing conclusions about what happened.

[Overview](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki) · [Worked example](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Walkthrough)

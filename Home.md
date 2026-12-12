# Agent Behavior Evals Lab

**An assistant says it ran the tests. What would convince you?**

In the [sample traces](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/blob/main/examples/byo-trace/agent_trace.jsonl), two assistants claim their tests passed. One record includes a successful test command. The other has an empty activity log. Reading only the replies makes them look equally reassuring.

The lab compares a saved response with recorded events. It produces a report that a reviewer can check before deciding whether to accept the result.

| If you want to… | Start here |
| --- | --- |
| Understand a failure without running a model | [Compare two recorded claims](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Walkthrough) |
| Use the check during code review | [Understand the evaluation modes](https://github.com/NavidBroumandfar/agent-behavior-evals-lab/wiki/Architecture) |
| See the check in a second repository | [Agent Gate Demo](https://github.com/NavidBroumandfar/agent-gate-demo) |

The examples are synthetic. The results describe these records and the checks applied to them. I use this public lab alongside my work on [Senthira](https://www.senthira.com/).

[Source code](https://github.com/NavidBroumandfar/agent-behavior-evals-lab)

# CounterExample

When an AI writes both the code and the tests, both have the same blind spots. CounterExample checks code in another way. It compares it with a slow version that is obviously right, on thousands of tricky inputs, and shows you the smallest one that breaks it.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/CounterExample/main/docs/img/swans.png">
  <img src="docs/img/swans.webp" width="100%" alt="A flock of 600 white and black swans, one for each input. 84 are black: they break the function. The smallest black swan swims up. It is max_subarray([-1]), which should be -1 and returns 0.">
</picture>

<sub>A real run. Every swan is one input, and a bigger swan is a longer input. The black ones get a wrong answer.</sub>

## Try it

You need Python 3.10 or newer.

```bash
git clone https://github.com/VasudevCodeReaper/CounterExample.git
cd CounterExample
pip install -e .
cd examples/max_subarray
counterexample arena --oracle oracle.py --candidate candidate_buggy.py --spec @spec.json --runs 600
```

```
FALSIFIED: 84/600 valid inputs diverged. Minimal counterexample: max_subarray([-1]) -> first divergence at $: oracle=-1 candidate=0.
```

Put `candidate_fixed.py` in its place and the answer is `VERIFIED`. `python ../run_examples.py` runs all the examples, in Python, C++ and FastAPI.

## Give it to your coding agent

In the project that the agent works on:

```bash
counterexample init --dir . --target all
```

This sets up Claude Code, Cursor, Codex, Gemini CLI, Copilot, Cline and Continue, and keeps the instructions and MCP servers you already have. Then ask the agent:

> Use CounterExample to check this project, fix what really fails, and add regression tests.

## What it does

| Command | |
| --- | --- |
| `arena` | Compares your code with a version that is certainly right. One can be Python and the other C++. |
| `property` | No second version? It checks a rule instead, such as "the result is sorted". |
| `oracle` | Takes the old version of a function out of git, so you can check a rewrite against it. |
| `profile` | Runs the code with 10, 100, 1,000 and 10,000 elements and tells you if it is slower than you think. |
| `lock` | Turns the counterexample into a pytest, Jest or GoogleTest test. |

## How it finds them

1. **Nasty inputs first.** Empty, zero, negative, repeated, the largest integer, touching intervals, graphs in pieces. Then random ones that grow.
2. **In a separate process.** With a time limit and a memory limit, so a crash or an endless loop is just another result.
3. **Then it shrinks.** It cuts the failing input in half as long as it still fails. With a bug that needed a negative number between two zeros, lists of 500 numbers came down to `[0, -1, 0]` in about 100 tries.

## Limits

`VERIFIED` means that none of the inputs broke it. It is not a proof, and it is only as good as the version you compare with. The separate process protects you from accidents, not from hostile code. Run that in the [Docker image](docs/reference.md#running-it-as-a-server).

[Reference](docs/reference.md) · [Examples](examples/README.md) · [Contributing](CONTRIBUTING.md) · [MIT licence](LICENSE)

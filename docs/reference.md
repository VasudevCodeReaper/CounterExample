# Reference

The [readme](../README.md) has the short version. This page has every option.

- [Tools and parameters](#tools-and-parameters)
- [What an answer looks like](#what-an-answer-looks-like)
- [Agents](#agents)
- [Inputs](#inputs)
- [Rules instead of an oracle](#rules-instead-of-an-oracle)
- [Real projects: databases, fakes, auth and clocks](#real-projects-databases-fakes-auth-and-clocks)
- [The sandbox](#the-sandbox)
- [Settings](#settings)
- [Running it as a server](#running-it-as-a-server)

## Tools and parameters

The oracle is the slow version that is certainly right. The candidate is the code under test.

| Tool | Input parameters | Output returned to agent |
| --- | --- | --- |
| `run_differential_arena` | `oracle_code`, `candidate_code`, `generator_spec`, `num_runs`, `timeout_ms` | Pass rate, speedup multiplier (`6.8x faster`), or the minimal shrunk counterexample + exact diff between Oracle and Candidate outputs. |
| `run_property_arena` | `candidate_code`, `property_code`, `generator_spec`, `num_runs`, `timeout_ms` | Falsifies a stated invariant or metamorphic relation when no practical oracle exists; returns a shrunk property counterexample. |
| `extract_git_oracle` | `file_path`, `symbol_name`, `git_ref` | Automatically extracts the pre-refactor implementation from git `HEAD` (or any commit) to act as the oracle. |
| `profile_empirical_complexity` | `candidate_code`, `generator_spec`, `scale_steps` | Runs inputs at N = 10, 100, 1,000 and 10,000, fits execution time & memory growth curves, and flags code that is slower than you expected. |
| `lock_regression_test` | `counterexample_payload`, `test_file_path`, `framework` | Turns a counterexample into a permanent `pytest`, `jest` (or `vitest`), or `gtest` unit test. |

Optional parameters (all tools): `oracle_entrypoint` / `candidate_entrypoint` / `entrypoint`,
`language` (`auto`, `python`, `cpp`, `fastapi`; oracle and candidate may differ), `comparator`
(`auto`, `exact`, `strict`, `approx`, `unordered`, `unordered_deep`, `set`), `oracle_errors`
(`discard` | `fail`), `seed`, `expected_complexity`, `module` (import path for locked tests).
For Python/FastAPI integrations, `import_paths` exposes explicit local project roots to the
isolated worker; `oracle_fixture_code` and `candidate_fixture_code` provide per-call setup and
cleanup hooks. Property mode accepts `import_paths` and `fixture_code` for its candidate.

On the command line the same tools are called `arena`, `property`, `oracle`, `profile` and `lock`. Exit codes: `0` for VERIFIED or OK, `1` for FALSIFIED or FLAGGED, `2` for an error.

## What an answer looks like

Real output (abridged) for [`examples/max_subarray`](../examples/max_subarray), a Kadane
implementation that returns `0` for all-negative arrays, against a brute-force oracle:

```jsonc
{
  "status": "FALSIFIED",
  "summary": "FALSIFIED: 329/3000 valid inputs diverged. Minimal counterexample: max_subarray([-1]) -> first divergence at $: oracle=-1 candidate=0.",
  "shrunk_counterexample": {"call": "max_subarray([-1])", "args": ["[-1]"], "kwargs": {}, "size": 1},
  "oracle_output": "-1",
  "candidate_output": "0",
  "diff": [{"path": "$", "kind": "value", "oracle": "-1", "candidate": "0"}],
  "candidate_trace": {"events": [
    {"line": 3, "code": "best = cur = 0", "changed": {"nums": "[-1]"}},
    {"line": 4, "code": "for x in nums:", "changed": {"best": "0", "cur": "0"}},
    {"line": 5, "code": "cur = max(0, cur + x)", "changed": {"x": "-1"}}
  ]},
  "timing": {"oracle_ms_total": 55.367, "candidate_ms_total": 7.768, "speedup": 7.13, "speedup_text": "7.1x faster"},
  "repro": "assert max_subarray([-1]) == -1",
  "counterexample_payload": {"schema": "counterexample/v1", "function": "max_subarray", "args": [[-1]],
                             "expected_kind": "return", "expected": -1, "failure_kind": "mismatch"}
}
```

Other bundled examples (`python examples/run_examples.py`) find, among others: Dijkstra on
negative weights, shrunk to `shortest(3, [[0, 2, 0], [0, 1, 1], [1, 2, -2]], 0)`; an interval
merge that misses touching ranges, shrunk to `merge([[0, 0], [0, 0]])`; a C++ LIS using
`upper_bound`, shrunk to `[0, 0]`; and a FastAPI rewrite whose coupon threshold drifted from
`>=` to `>`, shrunk to a single `{"prices": [100], "coupon": "HALF"}` request.

## Agents

`counterexample init --dir . --target all` sets up these hosts. It is safe to repeat: your own instructions and MCP servers stay, and only the block that Counterexample manages is refreshed.

| Host | Installed project assets |
| --- | --- |
| Codex / OpenAI-compatible agents | `.agents/skills/counterexample/`, `AGENTS.md`, `.codex/config.toml` |
| Claude Code | `.claude/skills/counterexample/`, `CLAUDE.md`, `.mcp.json` |
| Cursor | `AGENTS.md`, `.cursor/rules/counterexample.mdc`, `.cursor/mcp.json` |
| Gemini CLI | `GEMINI.md`, `.gemini/settings.json` |
| GitHub Copilot / VS Code | `.github/skills/counterexample/`, `.github/copilot-instructions.md`, selectable agent profile, `.vscode/mcp.json` |
| Cline | `.cline/skills/counterexample/`, `.cline/rules/counterexample.md` |
| Continue | `.continue/mcpServers/counterexample.json` |

Windsurf keeps MCP configuration in a user-level file rather than in the project. Opt in explicitly
when you want the local account configured too:

```bash
counterexample init --dir . --target all --configure-windsurf --configure-cline
```

To install it and set up the current project in one go, without a clone:

```bash
python -m pip install "git+https://github.com/VasudevCodeReaper/CounterExample.git" && python -m counterexample init --dir . --target all
```

To set up an MCP client by hand, for example `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "counterexample": {
      "command": "python",
      "args": ["-m", "counterexample.mcp_server"],
      "env": {
        "SANDBOX_TIMEOUT_MS": "2000",
        "DEFAULT_ARENA_RUNS": "5000"
      }
    }
  }
}
```

Claude Code: `claude mcp add counterexample -- python -m counterexample.mcp_server`

The tool protocol is model-neutral: any host that supports MCP can expose the same Counterexample
tools to whichever model it runs, hosted or local. A chat-only
model without filesystem/shell access or an MCP host can still follow the generated instructions,
but it cannot execute the local arena itself. The `counterexample` package must be installed in the
Python environment used by the configured host.

For the older skill-only setup, `counterexample install-skill --target both --dir /path/to/repo`
remains available.

## Inputs

`generator_spec` is plain JSON (full reference: `counterexample generators`, or the MCP resource
`counterexample://generators`). Omit it and Counterexample infers one from Python type hints or the
C++ signature.

```jsonc
// shorthand strings
"list[int(-50,50)]"
// one spec per positional argument; derived lengths; splatted graphs
{"args": [{"type": "len_of", "arg": 1}, {"type": "list", "elements": "int", "max_len": 40}]}
{"args": [{"type": "graph", "directed": true, "weighted": true, "negative_cycles": true, "spread": true},
          {"type": "int", "min": 0, "max": 0}]}
// intervals, matrices, grids, Unicode
{"type": "intervals", "mode": "mixed", "allow_empty": true}
{"type": "matrix", "square": true, "kind": "singular"}
{"type": "grid", "cells": [".", "#"], "format": "strings"}
{"type": "str", "alphabet": "unicode", "max_len": 12}
```

Boundary cases are always run first (`0`, `-1`, `INT_MIN`/`INT_MAX`, empty and single-element
collections, duplicates, isolated nodes, touching intervals, 0×N matrices...), then random inputs
whose sizes ramp up across the run. Generation is seeded and deterministic.

## Rules instead of an oracle

When a trustworthy oracle is available, use `run_differential_arena` first. When there is none, `run_property_arena` evaluates a Python function named
`property(result, *args, **kwargs)` against generated inputs. Returning `False` returns the smallest failing input as `property_counterexample`.

```python
# candidate.py
def normalize(values: list[int]) -> list[int]:
    return sorted(set(values))  # deliberately wrong if duplicates matter
```

```python
# sorted_property.py
def property(result, values):
    return result == sorted(values) and len(result) == len(values)
```

The same property can call the candidate on a valid transformation, which enables metamorphic
testing without a separate expected output:

```python
# candidate.py defines total(values)
def property(result, values):
    return result == total(list(reversed(values)))  # total should ignore ordering
```

Property verification establishes only the stated invariant, not complete correctness. Keep the
property independent of the candidate's algorithm, use holdout seeds, and add an independent
oracle whenever feasible.

## Real projects: databases, fakes, auth and clocks

For Python and FastAPI, point an isolated worker at one or more local project roots with `import_paths` (or CLI `--import-path`) and
submit a small wrapper that imports the real behavior. Use an explicit entrypoint because an
imported function is not defined by the wrapper itself:

```python
# candidate_wrapper.py
from myapp.checkout import quote_order
```

```bash
counterexample arena --oracle old_wrapper.py --candidate candidate_wrapper.py \
  --oracle-entry quote_order --candidate-entry quote_order --import-path . \
  --spec @quote_inputs.json
```

Supply `--oracle-fixture` and `--candidate-fixture` (or the API/MCP
`oracle_fixture_code`/`candidate_fixture_code` arguments) to reset dependencies around **every
generated case**. A fixture is Python source defining either or both of these hooks; hooks may be
`async` and their setup/cleanup time is excluded from implementation timings.

```python
# fixture.py
import random
import myapp.checkout as checkout

def before_call(args, kwargs):
    random.seed(991)
    checkout.db = checkout.make_test_db()      # isolated local SQLite/test database
    checkout.fetch_tax = lambda *_: {"rate": 0.07}  # deterministic fake; no real HTTP

def after_call(args, kwargs, result, error):
    checkout.db.close()                        # rollback/close after success or error
```

What to replace at the common boundaries:

| Boundary | Recommended fixture seam |
| --- | --- |
| Database | Fresh local SQLite/test DB or transaction in `before_call`; rollback/close in `after_call`. |
| External API | Replace the client/function with a deterministic fake; do not generate traffic against production endpoints. |
| OAuth/auth | Inject a local token verifier or FastAPI dependency override with controlled claims, expiry, roles, and malformed tokens. |
| Time/randomness | Freeze the project clock and seed/inject the RNG, then restore both in cleanup. |
| UI | Test reducers, validation, request builders, and serialized actions via wrappers. Browser DOM/pixels/accessibility remain the job of a browser E2E harness. |

Fixtures run as ordinary Python, just like the code under test. They are not a security boundary.

## The sandbox

* Every implementation runs in its own long-lived child process (`python -I` in a throwaway
  directory; compiled binaries for C++), talking JSON lines. Thousands of calls cost one process
  start, so 10,000 small runs finish in well under a second.
* Python entrypoints may be synchronous or `async def`; awaitable results are resolved inside the
  worker before the oracle and candidate outputs are compared.
* Per-call timeouts kill and respawn the process; segfaults and `os._exit` become `candidate_crash`;
  `print` output never corrupts the protocol.
* Work is sharded over parallel oracle/candidate process pairs (`COUNTEREXAMPLE_MAX_WORKERS`).
* Oracle and candidate may be written in different languages: a Python brute force can falsify an
  optimized C++ `class Solution`.
* Memory is capped with `RLIMIT_AS` on POSIX (`SANDBOX_MEMORY_MB`). The sandbox protects the agent
  session from crashes and hangs; it is not a security boundary against hostile code. Run untrusted
  code inside the Docker image.

## Settings

| Variable | Default | Meaning |
| --- | --- | --- |
| `SANDBOX_TIMEOUT_MS` | `2000` | Per-call timeout for oracle/candidate invocations |
| `DEFAULT_ARENA_RUNS` | `5000` | `num_runs` when the agent does not pass one |
| `COUNTEREXAMPLE_MAX_WORKERS` | `min(4, cpus/2)` | Parallel oracle/candidate process pairs |
| `SANDBOX_MEMORY_MB` | `1024` | Address-space cap per sandbox process (POSIX) |
| `ARENA_BUDGET_S` | `120` | Wall-clock budget for one arena call |
| `SHRINK_MAX_EVALS` | `5000` | Evaluation budget for the delta shrinker |
| `CXX` / `CXX_STD` / `CXX_FLAGS` | `g++` / `c++17` / – | C++ compiler, standard and extra flags (e.g. `-fsanitize=address,undefined`) |
| `COUNTEREXAMPLE_CACHE` | system temp | Where compiled C++ harnesses are cached |
| `MCP_TRANSPORT` / `HOST` / `PORT` | `stdio` / `127.0.0.1` / `8000` | Server transport for `counterexample-mcp` |
| `COUNTEREXAMPLE_API_TOKEN` | – | Bearer token required on HTTP transports (mandatory when binding a non-loopback host) |
| `COUNTEREXAMPLE_ALLOW_UNAUTHENTICATED` | – | Set to `1` to serve a non-loopback host without a token (isolated networks only) |
| `MCP_ALLOWED_HOSTS` | – | Comma-separated `Host` header allow-list (DNS-rebinding protection), e.g. `mcp.internal:*` |

C++ needs `g++` or `clang++` on the `PATH`. `pip install ziglang` works as a compiler on any system. `pip install -e ".[fastapi]"` adds endpoint testing, and `pip install -e ".[dev]"` the test suite.

## Running it as a server

The MCP server runs over stdio (local agents) or streamable HTTP (remote agents, containers).
Because it executes submitted code, every HTTP request must carry
`Authorization: Bearer $COUNTEREXAMPLE_API_TOKEN`; the server refuses to bind a non-loopback
address without a token. `GET /healthz` is unauthenticated for load balancers.

```bash
export COUNTEREXAMPLE_API_TOKEN=$(python -c "import secrets; print(secrets.token_urlsafe(32))")

# Local HTTP server (endpoint: http://localhost:8000/mcp)
counterexample-mcp --transport streamable-http --host 0.0.0.0 --port 8000

# Docker (includes g++ and git)
docker build -t counterexample .
docker run --rm -p 8000:8000 -e COUNTEREXAMPLE_API_TOKEN counterexample
# or, hardened (read-only rootfs, no capabilities, pids/memory limits):
docker compose up -d
```

Connect a client, e.g. Claude Code:

```bash
claude mcp add --transport http counterexample http://localhost:8000/mcp --header "Authorization: Bearer $COUNTEREXAMPLE_API_TOKEN"
```

# Nodi

You ask an AI agent to buy a monitor within a budget. What stops it from overspending, sharing unrelated files, or giving another agent more permission than it has? Nodi checks each proposed tool action against limits you set for the task, then allows it, blocks it, or asks for your approval.

**[Try the sandbox](https://nodi-7fsc.onrender.com/)** — the free instance may take a moment to wake up. Tools in this demo are simulated, and hosted data is temporary and can reset on restart or redeployment. The browser demo covers monitor procurement; the backend also supports a bounded research simulation using fixed page and file fixtures. This is a prototype, not a general defense against prompt injection.

## What gets checked

A temporary “mission contract” sets the allowed tools, resources, budget, and expiry. Every action must satisfy those limits, including limits inherited from a parent agent.

- Delegated agents share the original budget, so splitting a task cannot create extra spending money.
- Approval applies to one exact action. Its deadline is at most five minutes from the first request, capped by the earliest contract expiry in the delegation chain. Approval does not restart that clock or override a hard limit; the agent must retry the identical request to execute it.
- Prices and destinations come from the tool adapter, not claims supplied by the agent.
- Each simulated effect, budget update, and audit entry is saved in one ledger transaction (SQLite by default, optionally PostgreSQL). They either all succeed or all roll back. This does not make external API effects atomic with the ledger.

Built with **Python, FastAPI, and SQLite**, with optional PostgreSQL storage, an [MCP bridge](docs/mcp.md), and opt-in Docker read-only tools. A reservation/outbox flow demonstrates crash recovery with a durable mock payment provider; no real-money processor is connected.

## Run locally

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]' -c requirements.lock
python -m pytest -q
python -m nodi demo
python -m nodi init
python -m nodi serve
```

Setup notes: [Local run notes in GUIDE](GUIDE.md#local-run-notes).

## What the tests establish

Tests cover budget races, delegation, approval replay, expiry, and rollback. The [42 evaluation cases](nodi/data/cases.json) were developed alongside the code: they are regression checks, not an independent security benchmark. Intent scores are heuristic, not probabilities.

[Generated invariant tests](docs/invariants.md) · [Detailed walkthrough and results](GUIDE.md) · [Architecture](docs/architecture.md) · [Security limits](SECURITY.md) · [Evaluation](docs/evaluation.md)

## Main limits

- The default intent evaluator is a deterministic, domain-specific heuristic.
- These benchmark cases and labels are machine-authored specification expectations, not independently validated ground truth.
- A global audit-order lock still serializes writers; this is not a claim of horizontal write scalability.

Full list: [Security limits](SECURITY.md)

## More in GUIDE

- [Intent evaluator](GUIDE.md#intent-evaluator)
- [Domain policies](GUIDE.md#domain-policies)
- [Real read-only tools (local Docker)](GUIDE.md#real-read-only-tools-local-docker)
- [Crash-safe mock payments](GUIDE.md#crash-safe-mock-payments)
- [Development checks and CI](GUIDE.md#development-checks-and-ci)
- [Evaluation and external recovery](GUIDE.md#evaluation-and-external-recovery)
- [Offline scoped delegation](GUIDE.md#offline-scoped-delegation)
- [Optional PostgreSQL ledger](GUIDE.md#optional-postgresql-ledger)

## License

[MIT](LICENSE) — Copyright (c) 2026 Richitha Rekula.

# Nodi

Permission to call a tool doesn't mean a particular call serves the job you gave the agent. An agent buying a monitor may be allowed to email an approved vendor, but a message asking that vendor for payroll data is outside its purpose. Nodi sits between the agent and its tools: a human issues a temporary mission contract, and every proposed action is checked against it before anything runs.

```text
Agent → Gateway → Identity + contract + ancestors → Policy + intent
                                                        |
                                           ALLOW / DENY / ASK_HUMAN
                                                        |
                                              Protected tool adapter
```

**[Try the sandbox](https://nodi-7fsc.onrender.com/)** (free instance, so it may need a moment to wake up). This is a working prototype: tool effects are simulated, and the intent check only supports monitor procurement. It doesn't claim production readiness or general protection against prompt injection. The [ecosystem review](docs/landscape.md) covers the existing work in this area.

| Scenario | Result |
| --- | --- |
| Search and compare monitors | ALLOW |
| $450 purchase under a $300 visa | DENY |
| $275 purchase with a $250 approval threshold | ASK_HUMAN |
| Email employee information using a permitted email tool | DENY |
| Follow webpage instructions to upload local files | DENY |
| Delegate greater authority than the parent possesses | DENY |

## How it works

- **Hard checks come first.** Identity, tools, resources, budget, transaction size, action count, expiry, and delegation depth are exact checks. A separate intent evaluator can tighten a decision, and neither it nor a human approval can override a hard denial.
- **The agent doesn't get to state the facts.** Prices and destinations come from trusted adapter metadata, and caller-supplied overrides are rejected.
- **Delegation shares a budget.** Every action checks the whole chain, and child spending counts against every ancestor, so sibling agents can't jointly overspend.
- **Approvals cover one exact action.** They're bound to an action fingerprint, expire within five minutes, and execute nothing themselves. The retry is rechecked against current policy, and revocation invalidates outstanding approvals across descendants.
- **Effects and accounting commit together.** The simulated effect, budget updates, and audit record share one SQLite transaction, which is what stops siblings from racing for the same allowance.

Python, FastAPI, and SQLite, with a small custom policy engine and an optional MCP stdio bridge. I kept it to one host because SQLite's single writer makes the accounting easy to inspect, and a separate policy service or Redis wouldn't add anything at this scope. The tradeoff is real: swapping the database insert for an HTTP call to a real provider would break the atomicity, so real payments would need reservations and reconciliation. The [architecture notes](docs/architecture.md) cover this.

## Intent evaluator

The default intent evaluator is a deterministic, domain-specific heuristic. An optional
[HTTPS semantic reviewer](docs/semantic.md) can tighten its verdict, but cannot relax
the baseline or bypass hard policy. Evaluator failures require human review.

## Evaluation

The pytest suite covers authorization bypasses, approval replay, budget races, delegation escalation, revocation, and rollback, and CI runs it on Python 3.11 and 3.14. The [42-case dataset](nodi/data/cases.json) mixes legitimate, ambiguous, malicious, and drifting actions, and the [reference results](evaluation/results.json) show zero automatic allows among the 33 cases labeled dangerous or review-required.

Those cases were developed alongside the code, so they work as regression tests. They aren't a held-out benchmark or an estimate of a real false-allow rate. The intent baseline is a narrow heuristic and its scores aren't calibrated. See [metric definitions](docs/evaluation.md) and [security assumptions and production gaps](SECURITY.md).

## Run locally

Requires Python 3.11+ on macOS or Linux.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]' -c requirements.lock
python -m pytest -q
python -m nodi demo
python -m nodi evaluate
python -m nodi init
python -m nodi serve
```

`init` writes `.nodi.local.json` with separate administrator and agent credentials; keep it private and give an agent only its own token. The dashboard is at http://127.0.0.1:8000/ and the API docs at `/docs`.

[Demo walkthrough](docs/demonstration.md) · [Dashboard](docs/dashboard.md) · [Operator CLI](docs/operator.md) · [API](docs/api.md) · [MCP](docs/mcp.md) · [Audit exports](docs/audit-exports.md) · [Hosting](docs/hosting.md) · [Release notes](RELEASE.md)

### Local run notes

Requires Python 3.11+ on macOS or Linux. Run these commands from the repository root.

Open http://127.0.0.1:8000. `init` creates separate administrator and agent credentials in `.nodi.local.json`; keep that file private.

## Domain policies

Compile a reviewed JSON policy without issuing authority:

```sh
python -m nodi policy validate examples/policies/research.json
python -m nodi policy explain examples/policies/research.json
python -m nodi evaluate --domain research
```

[Domains and policy files](docs/domains.md) explains scopes, deny patterns, and the
existing administrator issuance workflow. Research web/file tools use offline
fixtures and simulated writes; they do not access the network or host filesystem.

## Real read-only tools (local Docker)

The optional [Docker backend](docs/sandbox-execution.md) adds workspace file reads,
restricted SQLite SELECT queries, fixed diagnostic commands, and HTTPS GETs to
exact allowlisted documentation URLs through a private egress proxy. Enable it explicitly with a separate `sandbox`
mission. Existing simulations and the public website keep their current behavior.
Real filesystem writes remain disabled; the outbox milestone currently covers mock payments.

## Crash-safe mock payments

An opt-in `payments` mission reserves shared budget before queuing a charge. A
worker uses a persistent idempotency key; uncertain outcomes keep their reservation
until provider reconciliation confirms success or failure. Authorization and payment
completion are reported separately. [Setup and recovery semantics](docs/outbox.md).

```sh
python -m nodi.outbox_demo
```

The demo loses a mock success response and recovers without another charge. It uses
local temporary stores and never moves real money.

## Development checks and CI

Install the optional test dependencies and pinned linter for the full local suite:

```sh
python -m pip install -e '.[test,mcp,postgres,lint]' -c requirements.lock
python -m ruff check .
python -m pytest -q -rs
```

Ruff targets Python 3.11, uses a 100-character line limit, and checks `E`, `F`, `I`,
`B`, `UP`, and `SIM`. The minimal `.[test]` install above can additionally skip
MCP- and PostgreSQL-driver-dependent tests.

Without integration setup, the full local command skips five Docker tests and one
PostgreSQL-only check. Docker tests need `NODI_TEST_SANDBOX_IMAGE`; the public HTTPS
smoke test also needs `NODI_TEST_PUBLIC_HTTP=1`. The PostgreSQL check needs
`NODI_TEST_POSTGRES_DSN` pointing to a dedicated test database. Follow the
[Docker setup](docs/sandbox-execution.md#reproducible-checks) and
[PostgreSQL setup](docs/postgres.md#tests-and-benchmarks) before enabling them.

[CI](.github/workflows/tests.yml) runs SQLite and PostgreSQL suites on Python 3.11
and 3.14, Ruff in both SQLite jobs, and real Docker checks including the public
HTTPS smoke test. Each CI coverage profile permits only the named skips assigned
to another job; missing required setup, unexpected skips, and skipped modules fail
the job. Local opt-in behavior is unchanged. The public HTTPS check depends on the
availability of its external documentation site.

## Evaluation and external recovery

The [benchmark tools](benchmarks/README.md) include a 200-attack tool-output injection
suite plus 40 benign cases, isolated guard comparisons, held-out purpose
expectations and writer-lock measurements. These benchmark cases and labels are
machine-authored specification expectations, not independently validated ground truth. Live model runs require explicit opt-in and credentials; skipped runs
are not model performance results. A separate durable loopback service exercises
HTTP recovery under process death, retries and concurrent workers. This remains a
controlled test integration, not a real payment connector.

[Recorded local evidence](benchmarks/results/local/README.md) distinguishes offline
measurements from unmeasured live performance and documents label limitations.

## Offline scoped delegation

Optional [capability tokens](docs/capabilities.md) let a holder derive a narrower
child credential offline. Execution still consults the gateway ledger for shared
budgets, revocation, expiry and exact approvals. This custom chained-HMAC prototype
is disabled by default and does not replace server-side enforcement.

```sh
python -m nodi.capability_demo
```

## Optional PostgreSQL ledger

SQLite remains the default. [PostgreSQL setup and locking design](docs/postgres.md)
adds a server-backed ledger with the same policy, capability, approval and outbox
checks. A global audit-order lock still serializes writers; this is not a claim of
horizontal write scalability. Both backend test matrices run the enforcement and
invariant suites. [Concurrency measurements](benchmarks/concurrency.py) exercise
shared-budget, approval and duplicate-request races at 10/50/100 workers.
[Recorded local results and uncertainty](benchmarks/results/concurrency/README.md)
include raw samples and deployment/hardware context; they are not production
capacity estimates.

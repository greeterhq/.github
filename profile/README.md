# greeterHQ

**The world's most tested "Hello World".**

Generative AI has made "good enough" code almost free. greeterHQ is a public
experiment to see whether the time saved can be reinvested in practices that
promise high quality and low maintenance, but are often too costly to follow:

1. **Hexagonal Architecture**: one dependency-free core, many adapters (CLI, HTTP, ...)
2. **Full-Stack Testing**: multiple facets of quality checked before every deployment
3. **Live Documentation**: specs as the single source of truth, evolving with the code

**Spec-driven development** (OpenSpec) steers the AI agents and stores the live documentation.

📖 Read the introduction: [Why I'm Building the World's Most Tested "Hello World"](LINK)

## Quick start

```sh
# CORE
gem install greeter-core
# CLI
greeter Ada
# HTTP
curl -X POST https://API_URL/greetings \
  -H "Idempotency-Key: $(uuidgen)" -d '{"name":"Ada"}'
```

## Architecture
```mermaid
flowchart TD
    subgraph core["greeter-core (gem)"]
        D["Domain: GreetingService, GuestName<br/>Ports: Clock, GreetingPresenter"]
    end

    subgraph cli["greeter-cli"]
        C["Command-line client"]
    end

    subgraph http["greeter-http"]
        H["Lambda handler → Rack app<br/>application / ports / adapters"]
    end

    AG["API Gateway (HTTP API)"]
    DB[("DynamoDB<br/>per-guest counts + idempotency")]

    C -->|composes| core
    H -->|composes| core
    AG -->|POST /greetings| H
    H -->|GetItem / Put / Update| DB

    classDef gem fill:#eef,stroke:#88a
    class core gem
```

## Repositories
| Repo | What it is | Status |
|--|--|--|
| [greeter-core](https://github.com/greeterhq/greeter-core) | Pure Ruby domain core, no I/O. Published on RubyGems. | [![CI](https://github.com/greeterhq/greeter-core/actions/workflows/ci.yml/badge.svg)](https://github.com/greeterhq/greeter-core/actions/workflows/ci.yml) [![Gem](https://img.shields.io/gem/v/greeter-core)](https://rubygems.org/gems/greeter-core) |
| [greeter-cli](https://github.com/greeterhq/greeter-cli) | Command-line client composing greeter-core | [![CI](https://github.com/greeterhq/greeter-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/greeterhq/greeter-cli/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/greeterhq/greeter-cli)](https://github.com/greeterhq/greeter-cli/releases/latest) |
| [greeter-http](https://github.com/greeterhq/greeter-http) | AWS Lambda + API Gateway + DynamoDB, idempotent per-guest counts | [![CI](https://github.com/greeterhq/greeter-http/actions/workflows/ci.yml/badge.svg)](https://github.com/greeterhq/greeter-http/actions/workflows/ci.yml) |
| [greeter-acceptance](https://github.com/greeterhq/greeter-acceptance) | Channel-neutral acceptance suite, release gate and channel ledger | [![CI](https://github.com/greeterhq/greeter-acceptance/actions/workflows/ci.yml/badge.svg)](https://github.com/greeterhq/greeter-acceptance/actions/workflows/ci.yml) |
| [greeter-docs](https://github.com/greeterhq/greeter-docs) | Live documentation: specs, scenarios, ledger, API, contracts, SLOs, Wave 1 review | [![Docs](https://github.com/greeterhq/greeter-docs/actions/workflows/docs.yml/badge.svg)](https://greeterhq.github.io/greeter-docs/) |

## Testing strategy
| Layer | Tooling | Status |
|--|--|--|
| Unit (domain) | RSpec, in-memory test doubles | ✅ |
| Behaviour (BDD) | Cucumber / Gherkin | ✅ |
| Static analysis | RuboCop | ✅ |
| Cross-adapter compatibility | [Shared acceptance suite](https://github.com/greeterhq/greeter-acceptance) gating CLI and HTTP releases; [traceability grid](https://greeterhq.github.io/greeter-docs/) | ✅ |
| Contract | Pact consumer (greeter-acceptance) and provider verification (greeter-http) with can-i-deploy; [contract matrix](https://greeterhq.github.io/greeter-docs/contracts.html) | ✅ |
| Security | OWASP ZAP API scan against stage, bundler-audit, Dependabot, checkov, SHA-pinned actions | ✅ |
| Performance | k6 against SLOs (99.9% availability, p95 < 300 ms) gating prod; [SLO pages](https://greeterhq.github.io/greeter-docs/slo.html) | ✅ |
| Observability | OpenTelemetry traces to AWS X-Ray, CloudWatch EMF metrics, burn-rate alarms | ✅ |

## Live documentation

Each repository owns its specs, kept in OpenSpec alongside the code they describe.
Specs are the single source of truth: they steer the AI agents, and they change
with every feature.

| Repo | Current specs (source of truth) | Changes in progress | Change history |
|--|--|--|--|
| greeter-core | [specs](https://github.com/greeterhq/greeter-core/tree/main/openspec/specs) | [changes](https://github.com/greeterhq/greeter-core/tree/main/openspec/changes) | [archive](https://github.com/greeterhq/greeter-core/tree/main/openspec/changes/archive) |
| greeter-cli | [specs](https://github.com/greeterhq/greeter-cli/tree/main/openspec/specs) | [changes](https://github.com/greeterhq/greeter-cli/tree/main/openspec/changes) | [archive](https://github.com/greeterhq/greeter-cli/tree/main/openspec/changes/archive) |
| greeter-http | [specs](https://github.com/greeterhq/greeter-http/tree/main/openspec/specs) | [changes](https://github.com/greeterhq/greeter-http/tree/main/openspec/changes) | [archive](https://github.com/greeterhq/greeter-http/tree/main/openspec/changes/archive) |
| greeter-acceptance | [specs](https://github.com/greeterhq/greeter-acceptance/tree/main/openspec/specs) | [changes](https://github.com/greeterhq/greeter-acceptance/tree/main/openspec/changes) | [archive](https://github.com/greeterhq/greeter-acceptance/tree/main/openspec/changes/archive) |
| greeter-docs | [specs](https://github.com/greeterhq/greeter-docs/tree/main/openspec/specs) | [changes](https://github.com/greeterhq/greeter-docs/tree/main/openspec/changes) | [archive](https://github.com/greeterhq/greeter-docs/tree/main/openspec/changes/archive) |

**How a change flows:**
stakeholder + requirements agent → change proposal (`openspec/changes/`) →
code-generating agents → tests → CI → spec merged into `openspec/specs/` and the change archived.

**Where to start:** read [greeter-core's specs](https://github.com/greeterhq/greeter-core/tree/main/openspec/specs)
for the domain rules, then the adapter specs for how the CLI and HTTP API expose them.

**Live docs site:** [greeterhq.github.io/greeter-docs](https://greeterhq.github.io/greeter-docs/) shows every requirement's latest result, the API, contracts and SLOs, and the [Wave 1 review](https://greeterhq.github.io/greeter-docs/wave-1-review.html): each exit criterion with its evidence, and a release note of every archived change.

## Follow along
Weekly posts on what I built, what broke and what I learned:
[follow the series on LinkedIn](https://www.linkedin.com/in/adambonsu/recent-activity/all/)
· Built by [Adam Bonsu](https://www.linkedin.com/in/adambonsu/), SC-cleared Test Lead.
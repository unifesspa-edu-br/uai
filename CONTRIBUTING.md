# Contribution Guide — UAI

UAI (UNIFESSPA AI Gateway) provides access to AI models through a single service, with authentication, usage limits, and auditing. This guide applies to people and AI agents.

> The solution does not exist yet. The first code PR creates the project foundation, with all checks in this guide blocking merges before any functionality is added.

## Rules Without Exceptions

1. **Nothing that varies between environments is hard-coded**, especially ports and addresses.
2. **The repository is public:** no secrets, personal data, machine or internal network details, raw captures, or internal planning, including in commits, issues, and PRs.
3. **No PR leaves technical debt.** If time is short, reduce scope, not quality.

## No Technical Debt

The following must not be merged into `main`:

- compiler or analyzer warnings, or warning suppressions;
- `TODO`, `FIXME`, commented-out, unused, duplicated, or temporary code;
- skipped or flaky tests, or tests changed only to pass;
- behavior without tests, or undocumented contracts, configuration, or operations;
- unused, vulnerable, unmaintained, or incompatibly licensed dependencies.

Out-of-scope problems become issues. Problems created or worsened by a PR are fixed in that PR. Record architecture decisions in `docs/adr/` before writing code.

## Configuration

The same binary or image runs in every environment. This rule also applies to tests, scripts, containers, and examples.

| Comes from configuration | Is a contract and stays in code |
|---|---|
| Port, address, general prefix, TLS, proxies | Protocol paths (`/anthropic`, `/openai/v1`, `/gemini`, `/codex/models`) |
| Database, identity provider, telemetry | Fields and formats for each protocol |
| Models, engines, GPUs, concurrency | Error codes |
| Times, limits, queue, quotas, retention, file paths | Configuration key names |

- **Precedence:** neutral `appsettings.json` → environment file outside the repository → `UAI_` variables (with `__` between sections) → command line. Secrets come from a vault or protected file.
- Each section has an `*Options` class validated with `ValidateOnStart()`. Outside application composition, do not read `IConfiguration` or environment variables.
- Required items have no default: if missing, the gateway fails to start and identifies the key without showing the secret. Times and limits have safe defaults in `appsettings.json`, never in constants.
- In `src/`, behavior does not depend on the environment name (`IsDevelopment()`, `IsEnvironment(...)`).
- No absolute paths or assumed operating system. A missing GPU must not prevent the gateway from starting.
- Document every new key in the same PR: purpose, type, whether required, and default. Examples use fictitious values.

## Architecture

A single application with boundaries verified by ArchUnitNET. Create each project when it receives its first functionality, never empty.

| Project (`Unifesspa.Uai.*`) | Responsibility | May reference |
|---|---|---|
| `Domain` | Models, policies, quotas, and reservations | None |
| `Authorization` | Profiles, permissions, grants, and access decisions | `Domain` |
| `Application` | Use cases and external interfaces | `Domain`, `Authorization` |
| `Protocols.*` | Contract, errors, and streaming for each protocol | `Application`, `Domain` |
| `Inference.*` | Communication with each engine | `Application`, `Domain` |
| `HostManagement` | GPU inventory and engine supervision | `Application`, `Domain` |
| `Infrastructure` | Database, telemetry, and integrations | `Application`, `Authorization`, `Domain` |
| `Api` | Composition, routes, and authentication | All |

A protocol does not know another protocol or an engine. Add abstractions only when needed. Messaging, distributed cache, or a new service requires an ADR.

### Gateway Rules

- The route prefix determines the protocol and error format. `User-Agent`, headers, and body do not change this. Errors under `/admin/v1` use `ProblemDetails`.
- An unknown, unauthorized, or differently loaded model is an error. Never switch models or use an external service without explicit configuration.
- Reject features that the configured engine is known not to support; the document for each engine lists them. Forward unknown fields and values unchanged: the gateway never drops them silently, even if the engine may ignore them.
- Do not invent counts, signatures, or results. A missing value is not zero.
- Forward streaming incrementally, in order, and with bounded memory.
- Cancellation reaches the engine, and the GPU reservation is released only after termination is confirmed. Do not retry after generation may have started.
- Authorization, quota, and queueing are the same across all protocols.

## Security and Privacy

- Until authentication is implemented, the gateway accepts only a loopback address and refuses to start on another address.
- **SSO only authenticates; the `Authorization` module authorizes.** Token roles, groups, or scopes do not grant access: `[Authorize(Roles = ...)]`, `IsInRole`, and reading those claims are forbidden.
- Every endpoint requires authentication and a module permission; exceptions are declared and tested. An authenticated caller without a grant receives 403. Deny on uncertainty or failure.
- Revocation applies to the next request, even with a valid token. Access changes are audited.
- Conversations, documents, tool arguments, tokens, and authorization headers never go to logs, metrics, traces, databases, or error messages created by the gateway. Metrics do not identify people or requests.
- The original error body from an engine may quote the conversation. Return it only to the caller who made the request, and never record it.
- The caller's credential is not forwarded to the engine. The network destination is always a configured backend, never an address from the request.
- Tokens are validated by the platform library. External processes start without a shell, from an approved profile.
- Report vulnerabilities privately to maintainers, not in a public issue. Revoke accidentally disclosed secrets immediately.

## Code

- **Language:** code is entirely in English: names, comments, XML documentation, tests, logs, messages and error codes, configuration keys, database, migrations, and scripts (`CapacityReservation`, `AccessPolicy`). Documentation, commits, and PRs are in English. Issues are in Portuguese. Portal interface text is in English and stored in a translation file outside code.
- **Names:** express intent without abbreviations. External protocol fields retain their original names.
- **C#:** `sealed` by default, file-scoped namespaces, `record` for immutable values, and no `!` to silence the compiler. A concept with its own rules is a type, not a loose `string`.
- **Failures:** expected failures return typed results; exceptions are for unexpected failures.
- **Async:** all I/O receives and forwards a `CancellationToken`. No `.Result`, `.Wait()`, or `async void`, and no I/O inside `lock`.
- **Time:** UTC through `TimeProvider`. **HTTP:** through `IHttpClientFactory`. **Logging:** only through `[LoggerMessage]`.
- **Comments** explain why, not what the code already says.
- **Database:** PostgreSQL with EF Core, `snake_case`, and `IEntityTypeConfiguration<T>`. Model changes include a migration that preserves data; never edit an integrated migration.

### Metrics

These apply to production and tests. Exceeding a limit is a **build error**.

| Rule | Limit |
|---|---|
| `MA0051` | 15 lines per method |
| `S104` | 400 lines of code per file |
| `S107` | 7 parameters |
| `S3776` | Cognitive complexity 15 |
| `S1541` | Cyclomatic complexity 10 (production only) |

- **Suppressions are forbidden:** `[SuppressMessage]`, `#pragma warning disable`, `GlobalSuppressions.cs`, `<NoWarn>`, and `WarningsNotAsErrors`. Fix the cause.
- Disable a rule that does not apply to an entire layer in `.editorconfig`, with the reason. Exempting a file or type is a suppression.
- Code written only to fit a metric is rejected, such as a method that only forwards a call or an object created only to reduce parameters.

## Tests

- Use xUnit, AwesomeAssertions (not FluentAssertions), NSubstitute, and Testcontainers. Projects are named `*.UnitTests`, `*.IntegrationTests`, `*.ArchTests`, and `*.AcceptanceTests`.
- Use `Method_Scenario_ExpectedResult` in English. A defect starts with a failing test.
- Use system-assigned free ports, synthetic data, and `FakeTimeProvider`. Do not depend on order, machine, internet, GPU, or an already running service, and do not use fixed waits.
- Test streaming with fragmentation, late errors, slow clients, and cancellation; test queues and reservations with concurrency.
- Minimum coverage is 80% in `Domain` and `Application`.
- Real-engine tests are separate and do not run in continuous integration.

## Checks Before Push

```bash
dotnet restore Unifesspa.Uai.slnx --locked-mode
dotnet format Unifesspa.Uai.slnx --verify-no-changes --no-restore
dotnet build Unifesspa.Uai.slnx --no-restore
dotnet test Unifesspa.Uai.slnx --no-build
```

Check the total number of tests: a filter with no matches also succeeds. Continuous integration repeats these checks and scans for secrets, hard-coded environment values, missing migrations, and vulnerable dependencies. Package versions are in `Directory.Packages.props`, with lock files kept up to date.

## Workflow

1. **Issue** describing the problem, acceptance criteria, and exclusions. No code without an issue.
2. **Branch** from `main`: `feature/{issue}-{summary}`, `fix/`, `refactor/`, `test/`, `chore/`, or `docs/`. Never work on `main`.
3. **Commits** follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), in English; each must build and pass tests.
4. **PR** small and complete, with `Closes #N` in the description, the reason, tests performed, risk, and rollback instructions.
5. **Review** by someone other than the author. Resolve all conversations before merging; do not approve on a promise to fix later.
6. **Integrate** by rebase with linear history. Repush your own branch only with `--force-with-lease`.

```text
<type>(<scope>): <short description>

<why the change is necessary>
```

- **Types:** `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`, `perf`, `build`.
- **Scopes:** `domain`, `application`, `infra`, `api`, `anthropic`, `openai`, `gemini`, `inference`, `host`, `auth`, `authorization`, `db`, `config`, `arch`, `ci`, `docker`, `deps`.
- **Subject:** present tense, lowercase, no final period, at most 72 characters. Describe the change, not the process: no `WIP`, `review fixes`, or PR number.
- Add files one at a time, check authorship, and do not use `--no-verify`.
- No `Co-Authored-By` or other AI tool attribution.

Examples: `feat(anthropic): preserve streaming event order` · `fix(auth): reject token issued for another audience`

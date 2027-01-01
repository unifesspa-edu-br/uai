# Claude Code Client Contract

What Claude Code sends to an Anthropic-protocol gateway, how it reacts to the answers, and what UAI does with each item.

- **Documented** statements come from the official pages listed in [Sources](#sources), read on 2026-12-31. They are the default here.
- **Measured** statements are marked as such. They cover what the pages do not say, and were observed on 2026-12-31 with Claude Code 2.1.358 on Linux, against a mock server, without network access and with a fake credential. They belong to that version.

What each engine supports is described separately.

## Main Consequences for UAI

1. **Forward by default.** New Claude Code releases add `anthropic-beta` values, body fields, and headers. A closed list would break them, so UAI forwards what it does not know.
2. **Reject only what the configured server is known not to support**, with status 400, before the queue, and with a message the client recognizes. The client then repeats the request without the feature.
3. **Do not buffer the stream.** Events, including `ping`, are forwarded in order as they arrive.
4. **The client gives up after about 5 minutes without a response.** Queue, connection, and time to the first event must fit in this time.
5. **A failure may cause a second generation.** The previous one must be confirmed as finished before its position is reused.
6. **The client assumes a context of 1 million tokens for an unknown model.** The real limit must be set in the client.
7. **Requests carry conversations, directory paths, and identifiers.** Headers and bodies are never logged.

## Routes

UAI receives these routes under `/anthropic`. *Measured:* the client keeps this prefix when it builds the address.

| Route | Use | UAI decision |
|---|---|---|
| `POST /v1/messages?beta=true` | Every generation | Forward |
| `POST /v1/messages/count_tokens?beta=true` | Optional. Without it, the client estimates the context from character counts | Forward |
| `GET /v1/models?limit=1000` | Only with `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` | Answer from the catalog |
| `HEAD /api/hello` | Connection warming at startup; rejecting it breaks nothing | Reject with 404 |

*Measured:* `/context` makes about 25 counting calls, many at the same time. A limit on counting must allow this burst or answer 429 without affecting generations.

## Request Headers

| Header | UAI decision |
|---|---|
| `anthropic-version`, `anthropic-beta`, and any other `anthropic-*` | Forward unchanged |
| `authorization`, `x-api-key` | Consume. Never log or forward; UAI uses the credential of the configured server |
| `x-claude-code-*` | Consume. They identify the session, the agent, and the kind of request, not a person |
| `user-agent`, `x-app`, `x-stainless-*` | Consume |
| `host`, `connection`, `content-length`, `accept-encoding` | Set by each connection |

Consumed headers never decide protocol, identity, or permission.

## Request Body

Every field and block type is forwarded unchanged, including those not listed here. UAI changes only `model`, from the public name to the server name.

An `anthropic-beta` value and its body field work as a pair. Forwarding one without the other causes a 400.

| Item | What to know | Extra care in UAI |
|---|---|---|
| `system` | A list whose first block identifies the client. Order and block form matter to caching | Do not add, move, or merge blocks |
| `messages` with role `system` | Sent to unknown models, without a beta value | None |
| `messages` with `thinking` blocks | The server may reject them if earlier content changed | Do not rewrite earlier content |
| `tools`, including `defer_loading` and `strict` | The last two are paired with beta values | None |
| `tool_use` and `tool_result` | Linked by identifier | Keep the identifiers unchanged |
| `thinking` | `adaptive` for unknown models, without a beta value | None |
| `output_config` | `effort`, `format`, and `task_budget`, each paired with its own beta value | None |
| `context_management` | Paired with a beta value | None |
| `cache_control` | In `system` and `messages`. If removed, nothing fails, but the input is processed again on every turn | None |
| `metadata` | `user_id` carries client data and keys the server may need | Never log |
| `safeguards` | Security review in automatic permission mode, paired with `dangerous-tool-use-2026-09-03`. *Measured:* it carries directory paths and Git state | Never log; return `safeguard_results` unchanged |
| `max_tokens` | 32,000 by default for an unknown model | None |

Requests with `safeguards` can be about 1 MB larger, which affects the request size limit.

## Responses and Errors

| Item | UAI decision |
|---|---|
| `content-type` | `text/event-stream` when streaming |
| Events | Forward in order through `message_delta` and `message_stop`, including unknown types |
| `retry-after` | Whole seconds, at most 60. A higher value stops the retries |
| `x-should-retry` | Forward unchanged. `false` marks the error as not retryable |
| `anthropic-ratelimit-unified-*` | Forward unchanged |
| Error body of an Anthropic-format server | Forward unchanged, because the client matches its wording. See [Open Decisions](#open-decisions) |
| Error created by UAI | Anthropic format: `type`, `error.type`, `error.message`, and `request_id` |

The client recognizes these messages in a 400:

| Cause | Message | Reaction |
|---|---|---|
| Context exceeded | `prompt is too long` or `capability_rejected: prompt_too_long` | Summarizes the conversation |
| `anthropic-beta` value | `capability_rejected: beta_header:` followed by the value | Repeats once without a value the retry covers |
| `context_management` | `context_management: Extra inputs are not permitted` | Repeats once without it |
| `output_config.effort` | The field name with `Extra inputs are not permitted` | Repeats once without it |
| Role `system` in `messages` | For example, `Unexpected role "system"` | Repeats once with the text in user messages |
| Reasoning signature | `capability_rejected: thinking_signature` | Repeats without earlier reasoning |
| `defer_loading` | A message that names tool search, or an unknown cause | Repeats without tool search |
| `safeguards` | A message that names the field or its beta value | Can use its own review requests, only until 2027-02-16 |

Other statuses:

- 404: *measured*, one repetition without streaming, then an error about the model.
- 413: *measured*, no repetition. The client asks for less content.
- 429, 529, and server errors: see the next section.

## Waiting, Retries, and Cancellation

### Time Limits

| Situation | Client limit |
|---|---|
| No response headers | 5 to 6 minutes. *Measured:* about 304 seconds |
| Response started, then silence | 300 seconds |
| Only `ping` | `ping` extends the limit by about 5 minutes. *Measured:* gives up after 610 seconds |
| Steady content | No total limit. *Measured:* 660 seconds without interruption |

A stuck server that keeps sending `ping` holds its position for about 10 minutes unless UAI has its own limit for time without content.

### Failure Before the Response

The client retries up to 10 times with increasing intervals. It waits at least the time in `retry-after`.

- *Measured:* the 10 retries took about 180 seconds in total with 429 and 529.
- *Measured:* `x-should-retry: false` prevented the retries with 429, 502, 503, 504, and 529.

### Failure During the Response

| Failure | Reaction |
|---|---|
| `error` event before content or in an unfinished text | *Measured:* immediate repetition without streaming |
| Connection closed before any complete block | Repetition. *Measured:* with streaming, after about 0.6 second |
| Any failure after a complete text block or tool call | No repetition. The client keeps what is complete, runs the finished tool calls, and continues |

`CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1` disables the repetition without streaming.

### Cancellation and Parallel Calls

- *Measured:* when the person interrupts, the client closes the connection at once and sends no other notice. UAI must treat the closed connection as a cancellation.
- *Measured:* the first terminal turn makes three calls almost at once. With one generation at a time, two of them wait in the queue.
- Subagents make their own calls, in parallel with the main one.

## Model Selection and Context

- The client sends the configured model name unchanged. UAI rejects an unknown name with 404 and never replaces it.
- Background tasks use the main model unless `ANTHROPIC_DEFAULT_HAIKU_MODEL` is set. That name must also exist in the catalog.
- `CLAUDE_CODE_MAX_CONTEXT_TOKENS` sets the real context. It works on its own only for a name the client does not recognize and that does not contain `[1m]`.
- A name that contains a known Claude model name is treated as that model. Local models must not use such names.
- Model discovery shows only names containing `claude` or `anthropic`, so local models are chosen by configuration. The list must arrive within 3 seconds and without a redirect.

## Client Configuration for UAI

| Variable | Value |
|---|---|
| `ANTHROPIC_BASE_URL` | UAI address with `/anthropic`, without `/v1` |
| `ANTHROPIC_AUTH_TOKEN` | UAI credential; a fake value while UAI has no authentication |
| `ANTHROPIC_MODEL`, `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Names from the UAI catalog |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | Proven context of the model |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1` | Avoids a second generation after a failure during the response |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL=1` | Avoid connections to other servers |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` | Only if the server rejects pre-release features. It does not remove `effort`, `thinking`, or the `system` role |

*Measured:* without the two traffic variables, the client looked up `api.anthropic.com`, `raw.githubusercontent.com`, `downloads.claude.ai`, and `github.com`. With them and `DISABLE_AUTOUPDATER=1`, it looked up no external name at startup, in one turn, or in `/context`. Fast mode and the web page tool also call `api.anthropic.com` directly.

UAI cannot depend on this configuration: it must handle the default behavior as well.

## Open Decisions

1. **Servers that ignore unknown fields.** If a server accepts a field it does not know without an error, neither the client nor UAI notices that a new feature had no effect. `CONTRIBUTING.md` forbids silently ignoring fields, but a closed list breaks new client versions.
2. **Error bodies from the server.** The client needs the original wording to recover, but the text may quote the conversation or reveal internal details. `CONTRIBUTING.md` forbids conversations in error messages.

## Not Verified

| Item | Impact |
|---|---|
| Images, documents, and redacted reasoning | Forwarded, but not observed |
| `x-should-retry: false` with 500 | The client may still retry |
| Internet tools and external tool servers | May add fields, calls, and destinations |
| Other operating systems and client versions | Measured values may differ |
| Models that are not Claude | Anthropic does not support this use; each engine needs its own test |

## Sources

- [Gateway compatibility guide](https://code.claude.com/docs/en/llm-gateway-protocol): routes, headers, body fields, recognized messages, and model discovery
- [Other LLM gateways](https://code.claude.com/docs/en/llm-gateway): support limits
- [Claude apps gateway configuration](https://code.claude.com/docs/en/claude-apps-gateway-config): `capability_rejected` messages
- [Client errors and retries](https://code.claude.com/docs/en/errors)
- [Streaming time limits](https://code.claude.com/docs/en/network-config)
- [Context of an unknown model](https://code.claude.com/docs/en/model-config)
- [Environment variables](https://code.claude.com/docs/en/env-vars)
- [API errors](https://platform.claude.com/docs/en/api/errors) and [streaming events](https://platform.claude.com/docs/en/build-with-claude/streaming)

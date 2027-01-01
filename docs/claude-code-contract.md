# Claude Code Client Contract

What Claude Code sends to an Anthropic-protocol gateway, how it reacts to the answers, and what UAI does with each item.

- **Documented** statements come from the official pages listed in [Sources](#sources), read on 2026-12-31. They are the default here.
- **Measured** statements are marked as such. They cover what the pages do not say, and were observed on 2026-12-31 with Claude Code 2.1.358 on Linux, against a mock server, without network access and with a fake credential. They belong to that version.

What each engine supports is described separately.

## Main Consequences for UAI

1. **Forward by default.** New Claude Code releases add `anthropic-beta` values, body fields, and headers. A closed list would break them, so UAI forwards what it does not know.
2. **Reject only what the configured server is known not to support**, with status 400 and before the queue. In the cases listed in [Responses and Errors](#responses-and-errors), the client can repeat the request without the feature. Do not assume recovery in any other case: the person may see the error.
3. **Do not buffer the stream.** Events, including `ping`, are forwarded in order as they arrive.
4. **By default, the client gives up after about 5 minutes without a response.** Queue, connection, and time to the first event must fit in this time.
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
| `anthropic-version`, currently `2023-06-01` | Forward unchanged |
| `anthropic-beta`, a list separated by commas | Forward unchanged |
| Any other `anthropic-*` | Forward unchanged |
| `authorization`, `x-api-key` | Consume. Never log or forward; UAI uses the credential of the configured server |
| `x-claude-code-*` | Consume. They identify the session, the agent, and the kind of request, not a person |
| `user-agent`, `x-app`, `x-stainless-*` | Consume |
| `host`, `connection`, `content-length`, `accept-encoding` | Set by each connection |

Consumed headers, except the credential, never decide protocol, identity, or permission.

*Measured:* these `anthropic-beta` values were sent. The list is a record of one version, **not** a list of allowed values.

| Situation | Values |
|---|---|
| Most generations | `claude-code-20250219`, `interleaved-thinking-2025-05-14`, `effort-2025-11-24`, `context-management-2025-06-27`, `thinking-token-count-2026-05-13`, `thinking-display-updates-2026-08-18`, `redact-thinking-2026-02-12`, `mid-conversation-tool-changes-2026-07-01`, `advanced-tool-use-2025-11-20` |
| Auxiliary terminal calls | `structured-outputs-2025-12-15` |
| Automatic permission mode | `dangerous-tool-use-2026-09-03`, `afk-mode-2026-01-31` |
| Context summary | `fallback-credit-2026-06-01` |
| Model known to the client | `per-turn-control-2026-07-01` |
| Token counting | `token-counting-2024-11-01` |

## Request Body

Every field and block type is forwarded unchanged, including those not listed here. UAI changes only `model`, from the public name to the server name. This includes servers that ignore unknown fields without an error. See [Decisions](#decisions).

Some features pair an `anthropic-beta` value with a body field, as shown below. Forwarding one without the other can cause a 400. Others use only the header, such as interleaved reasoning, or only the body, such as `cache_control`.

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
| `retry-after` | Whole seconds, at most 60. A higher value stops the retries, unless `CLAUDE_CODE_RETRY_WATCHDOG` is set |
| `x-should-retry` | Forward unchanged. `false` marks the error as not retryable |
| `anthropic-ratelimit-unified-*` | Forward unchanged |
| Error body of an Anthropic-format server | The client matches its wording, so forward it unchanged, only to the caller who made the request. Never record it. See [Decisions](#decisions) |
| Error created by UAI | Anthropic format: `type`, `error.type`, `error.message`, and `request_id` |

The client recovers from a 400 only in specific cases. Recovery from `context_management` requires version 2.1.304, from tool search 2.1.305, from the `effort` beta value 2.1.310, and from most other beta values 2.1.314.

| Cause | Message | Reaction |
|---|---|---|
| Context exceeded | `prompt is too long` or `capability_rejected: prompt_too_long` | Summarizes the conversation |
| `anthropic-beta` value | `capability_rejected: beta_header:` followed by the value | Repeats once without the value, if the client knows it. A value the person added stays, and the request keeps failing |
| `context_management` | `context_management: Extra inputs are not permitted` | Repeats once without it |
| `output_config.effort` | The field name with `Extra inputs are not permitted` | Repeats once without it |
| `thinking.type` | A message saying that `adaptive` or `enabled` is not supported | Repeats once with the other type and keeps the field |
| `cache_control` in a `system` message | A message that rejects only this marker | Repeats once with the marker on another message |
| Role `system` in `messages` | For example, `Unexpected role "system"` | Repeats once with the text in user messages |
| Reasoning signature | `capability_rejected: thinking_signature` | Repeats without earlier reasoning |
| `defer_loading` | A message that names tool search, or an unknown cause | Repeats without tool search |
| `safeguards` | A message that names the field or its beta value | May use its own review requests, or deny the action. See below |
| Other tool fields, such as `strict` | Any | No recovery: the person sees the error |

**Automatic permission mode** depends on the server review. Without it, the client's own review may not exist:

- it ends on 2027-02-16 in version 2.1.345 or later;
- since version 2.1.319, it may already be missing when `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` is set, because that variable turns off feature-flag fetching;
- an incomplete or unreadable response causes the action to be denied.

UAI must not promise this mode with a server that does not return `safeguard_results`.

Other statuses:

- 404: *measured*, one repetition without streaming, then an error about the model.
- 413: *measured*, no repetition. The client asks for less content.
- 429, 500, 502, 503, 504, and 529: see [Failure Before the Response](#failure-before-the-response).

## Waiting, Retries, and Cancellation

### Time Limits

These are the defaults through a configured address. `CLAUDE_STREAM_IDLE_TIMEOUT_MS`, `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS`, and `API_TIMEOUT_MS` change them in the client.

| Situation | Client limit |
|---|---|
| No response headers | 5 to 6 minutes. *Measured:* about 304 seconds |
| Response started, then silence | 300 seconds |
| Only `ping` | `ping` extends the limit by about 5 minutes. *Measured:* gives up after 610 seconds |
| Steady content | No total limit. *Measured:* 660 seconds without interruption |

A stuck server that keeps sending `ping` holds its position for about 10 minutes unless UAI has its own limit for time without content.

### Failure Before the Response

By default, the client retries up to 10 times with increasing intervals, and waits at least the time in `retry-after`. `CLAUDE_CODE_MAX_RETRIES` changes the number, up to 15. `CLAUDE_CODE_RETRY_WATCHDOG`, meant for unattended sessions, keeps retrying 429 and 529 beyond that number, with documented exceptions such as `x-should-retry: false`, and raises the default for other temporary errors to 300.

- *Measured:* the 10 retries took about 180 seconds in total with 429 and 529. With 500, 502, 503, and 504, the intervals were the same during the 40 seconds observed.
- *Measured:* `x-should-retry: false` prevented the retries with 429, 502, 503, 504, and 529.

### Failure During the Response

| Failure | Reaction |
|---|---|
| `error` event before content, or in an unfinished text without earlier reasoning | *Measured:* immediate repetition without streaming |
| Connection closed before any complete block, including reasoning | Repetition. *Measured:* with streaming, after about 0.6 second |
| Server error or closed connection after reasoning ends, before any text or tool call | Repetition, at most twice |
| Silence up to the time limit, before any content or at that same point | Repetition, at most once |
| Failure after a complete text block or tool call, or after one starts once reasoning has ended | No repetition. The client keeps what is complete, runs the finished tool calls, and continues |

`CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1` disables the repetition without streaming.

### Cancellation

*Measured:* when the person interrupts, the client closes the connection at once and sends no other notice. UAI must treat the closed connection as a cancellation.

### Auxiliary and Parallel Calls

*Measured:*

| Situation | Calls |
|---|---|
| Print mode (`-p`) | One per step, without auxiliary calls |
| First terminal turn | The main call and two without tools, almost at once |
| Later terminal turns | The main call and, in most cases, one without tools |
| Subagent | Its own call, in parallel with the main one |
| Context summary | Two identical calls at the same time, then the main one |
| Interrupted response | One without tools, right after the interruption |

With one generation at a time, the extra calls wait in the queue.

## Model Selection and Context

- The client sends the configured model name unchanged. UAI rejects an unknown name with 404 and never replaces it.
- Background tasks use the main model, with two exceptions. `ANTHROPIC_DEFAULT_HAIKU_MODEL` selects another name, which must exist in the catalog. When the credential comes from `ANTHROPIC_API_KEY` or `apiKeyHelper` and `ANTHROPIC_AUTH_TOKEN` is not set, they may use the default Haiku model, which UAI rejects if it is not in the catalog. Setting both variables below avoids this.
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
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1` | Avoids the repetition without streaming after a failure during the response |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `DISABLE_AUTOUPDATER=1`, `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL=1` | Reduce connections to other servers |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` | Only if the server rejects pre-release features. It does not remove `effort`, `thinking`, or the `system` role |

*Measured:* without the three traffic variables, the client looked up `api.anthropic.com`, `raw.githubusercontent.com`, `downloads.claude.ai`, and `github.com`. With them, it looked up no external name at startup, in one turn, or in `/context`. This is not a general block: internet tools were not measured, and the web page tool and the fast mode availability check call `api.anthropic.com` directly. Only a network rule guarantees isolation.

UAI cannot depend on this configuration: it must handle the default behavior as well.

## Decisions

1. **Servers that ignore unknown fields.** UAI forwards the field anyway, because a closed list breaks new client versions. The document for each engine lists the features UAI must reject. Until a new feature is listed, it may have no effect, and neither the client nor UAI notices.
2. **Error bodies from the server.** UAI returns the original text only to the caller who made the request, because the client needs the wording to recover. The text may quote the conversation, so it never goes to logs, metrics, traces, or databases. Errors created by UAI never contain conversations.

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

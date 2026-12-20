# dvara-rate-limiting

Rate limiting for the LLM gateway. This module provides in-process limits for API keys and concurrent streams, along with workspace-level rate-limit overrides.

## Features

- **Per-key rate limiting:** Separate token buckets for requests per minute and tokens per minute, implemented with Bucket4j.
- **Concurrent stream limiting:** Tracks open streams separately for each workspace and rejects new streams when the configured limit is reached.
- **Workspace overrides:** Resolves per-workspace request and token limits, using the typed limits store first and workspace metadata as a fallback.

## Classes

| Class | Responsibility |
| --- | --- |
| `InProcessRateLimiter` | Enforces per-key request and token limits, supports burst capacity, and fails open if an error occurs. |
| `InProcessConcurrentStreamLimiter` | Tracks open streams per workspace using thread-safe counters. A permit releases the count when the stream closes. |
| `MetadataWorkspaceRateLimitResolver` | Resolves workspace overrides from the typed limits store first, then from `Workspace.metadata`. Results are cached. |
| `InProcessRateLimiterAutoConfiguration` | Registers the in-process rate and concurrent stream limiters when custom beans are not present. |
| `WorkspaceRateLimitResolverAutoConfiguration` | Registers the default workspace resolver when a custom resolver is not present. |

## Configuration

| Property | Default | Description |
| --- | --- | --- |
| `dvara.llm-gateway.rate-limit.enabled` | `false` | Enables the per-key rate limiter. |
| `dvara.llm-gateway.rate-limit.per-key.requests-per-minute` | `100` | Request limit per minute for each API key. `0` disables this limit. |
| `dvara.llm-gateway.rate-limit.per-key.tokens-per-minute` | `100000` | Token limit per minute for each API key. `0` disables this limit. |
| `dvara.llm-gateway.rate-limit.per-key.requests-burst` | `0` | Request bucket burst capacity. `0` uses the request rate as the capacity. |
| `dvara.llm-gateway.rate-limit.per-key.tokens-burst` | `0` | Token bucket burst capacity. `0` uses the token rate as the capacity. |
| `dvara.llm-gateway.rate-limit.override-cache-ttl-seconds` | `5` | Workspace override cache duration in seconds. |

Workspace metadata overrides use these keys:

- `rate-limit.requests-per-minute`
- `rate-limit.tokens-per-minute`

The typed workspace limits store takes priority over metadata. Missing values do not override the corresponding global limit. Invalid metadata values (not positive whole numbers) are logged and ignored.

## In-process behavior and limitations

Counters and token buckets are stored in memory within one JVM. Each gateway replica maintains its own counts, so multiple replicas can collectively admit more traffic than a single configured limit. The limiter logs a warning when enabled because of this limitation.

The concurrent stream limiter also counts streams per process. A limit of `0` or less does not restrict stream acquisition. If a shared, distributed implementation is needed, provide your own `RateLimiter` or `ConcurrentStreamLimiter` bean; the corresponding in-process bean is then not registered.

If no workspace repository is available, the default workspace resolver provides no workspace override, so global defaults apply.

## Verification

Run the module tests and verification from the repository root:

```bash
./mvnw -pl dvara-rate-limiting verify
```

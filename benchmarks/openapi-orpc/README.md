# oRPC OpenAPI Runtime Benchmark

- Evaluates the performance of oRPC's OpenAPI runtime on a project with **6 procedures** and **3 routers**; every procedure is exposed as a RESTful `GET` endpoint that reads its input from query parameters, served by `OpenAPIHandler` from `@orpc/openapi/node` on a plain `node:http` server.
- Inputs use a no-op [Standard Schema](https://github.com/standard-schema/standard-schema) validator rather than a schema library such as Zod, so the result reflects oRPC itself.
- Load: `GET /nested/procedure_1?who=hello%20world`, the same request as the Hono benchmark; both return the same JSON body.

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench openapi` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

oRPC 2.0.1 — 2026-12-31 (@orpc/server@2.0.1, @orpc/openapi@2.0.1)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **25,447 req/s** (median; rounds 22,001 – 26,301, CV 5.3%)             |
| Latency       | p50 0.33 ms · p90 0.65 ms · p99 1.08 ms · p99.9 1.75 ms · mean 0.39 ms |
| Server CPU    | 38.0 µs per request (97% of one core)                                  |
| Server memory | 125 MiB peak RSS (124 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round |  Req/s |  Drift |     p50 |     p99 |     Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | -----: | -----: | ------: | ------: | ------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 23,430 |  +1.3% | 0.36 ms | 1.29 ms | 4.32 ms |        95% |   40.6 µs |  120 MiB |  0.8% |          46% |
|     2 | 25,362 |  -6.4% | 0.33 ms | 1.08 ms | 4.99 ms |        97% |   38.2 µs |  126 MiB |  0.4% |          45% |
|     3 | 26,301 |  +0.8% | 0.33 ms | 0.96 ms | 3.77 ms |        98% |   37.4 µs |  125 MiB |  0.2% |          45% |
|     4 | 25,662 |  +1.3% | 0.33 ms | 1.08 ms | 6.30 ms |        97% |   37.9 µs |  124 MiB |  0.3% |          46% |
|     5 | 24,496 |  -1.9% | 0.34 ms | 1.13 ms | 21.9 ms |        96% |   39.2 µs |  125 MiB |  0.4% |          46% |
|     6 | 25,868 |  -0.9% | 0.33 ms | 1.04 ms | 9.93 ms |        98% |   37.8 µs |  125 MiB |  0.2% |          46% |
|     7 | 22,001 | +13.1% | 0.38 ms | 1.36 ms | 23.5 ms |        96% |   43.5 µs |  125 MiB |  1.2% |          44% |
|     8 | 25,273 |  +3.3% | 0.33 ms | 1.08 ms | 6.10 ms |        96% |   38.2 µs |  123 MiB |  0.3% |          44% |
|     9 | 25,992 |  -1.6% | 0.33 ms | 1.05 ms | 3.95 ms |        97% |   37.4 µs |  124 MiB |  0.4% |          45% |
|    10 | 25,532 |  +0.2% | 0.33 ms | 1.04 ms | 6.42 ms |        97% |   37.9 µs |  124 MiB |  0.3% |          43% |

Request (plus a `host` header):

```http
GET /nested/procedure_1?who=hello%20world HTTP/1.1
user-agent: orpc-benchmarks
accept: */*
```

Response:

```
{"name":"nested/procedure_1","date":"2026-12-31T10:42:27.287Z","input":{"who":"hello world"}}
```

</details>

The whole `openapi` group, measured in the same session:

| Library                     | Version |       Throughput | Relative                    | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :-------------------------- | :------ | ---------------: | :-------------------------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [**oRPC**](../openapi-orpc) | 2.0.1   | **25,447 req/s** | fastest                     |   22,001 – 26,301 |     0.33 ms |     1.08 ms |          38.0 µs |  125 MiB |
| [Hono](../openapi-hono)     | 4.13.19 | **23,193 req/s** | 1.10× slower (within noise) |   21,848 – 23,716 |     0.36 ms |     1.20 ms |          42.1 µs |  127 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 10 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/openapi-orpc/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 96% on average
- Memory (RSS): 109 MiB – 130 MiB
- Event loop delay: 0.11 ms on average (max 16.7 ms)
- Detected issues: event loop utilization (performance; expected: the load keeps the server saturated)

Run on:

```
CPU: Intel(R) Xeon(R) Processor @ 2.10GHz (4 CPUs, no SMT, KVM VM)
Memory: 16087 MiB
OS: Ubuntu 24.04.5 LTS (Linux 6.18.44-fc-v5796 x64)
Node: v26.13.1 (V8 14.6.202.34-node.40)
pnpm: 12.21.0
```

<!-- result:end -->

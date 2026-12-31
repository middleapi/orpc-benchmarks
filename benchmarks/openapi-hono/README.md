# Hono OpenAPI Runtime Benchmark

- Evaluates the performance of Hono's runtime on a project with **6 routes** matching the procedures in [openapi-orpc](../openapi-orpc); every route is exposed as a RESTful `GET` endpoint that reads its input from query parameters, served by `@hono/node-server`.
- Each route uses a pass-through `hono/validator`, mirroring the no-op Standard Schema of the oRPC benchmark, so the result reflects Hono itself.
- Load: `GET /nested/procedure_1?who=hello%20world`, the same request as the oRPC benchmark; both return the same JSON body.

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench openapi` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

Hono 4.13.19 — 2026-12-31 (hono@4.13.19, @hono/node-server@2.1.9)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **23,193 req/s** (median; rounds 21,848 – 23,716, CV 2.4%)             |
| Latency       | p50 0.36 ms · p90 0.71 ms · p99 1.20 ms · p99.9 2.00 ms · mean 0.43 ms |
| Server CPU    | 42.1 µs per request (97% of one core)                                  |
| Server memory | 127 MiB peak RSS (125 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round |  Req/s |  Drift |     p50 |     p99 |     Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | -----: | -----: | ------: | ------: | ------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 23,716 |  +1.2% | 0.36 ms | 1.16 ms | 3.83 ms |        97% |   41.1 µs |  131 MiB |  0.4% |          44% |
|     2 | 23,645 |  +3.8% | 0.36 ms | 1.17 ms | 5.56 ms |        97% |   40.9 µs |  126 MiB |  0.3% |          42% |
|     3 | 23,073 |  -7.0% | 0.36 ms | 1.20 ms | 4.54 ms |        97% |   42.3 µs |  124 MiB |  0.4% |          43% |
|     4 | 21,848 |  -8.2% | 0.37 ms | 1.53 ms | 4.49 ms |        97% |   44.5 µs |  128 MiB |  0.2% |          41% |
|     5 | 23,341 |  -8.2% | 0.35 ms | 1.24 ms | 6.84 ms |        97% |   41.6 µs |  127 MiB |  0.4% |          42% |
|     6 | 23,084 |  +7.6% | 0.36 ms | 1.33 ms | 4.41 ms |        98% |   42.5 µs |  126 MiB |  0.3% |          43% |
|     7 | 23,197 |  -6.1% | 0.36 ms | 1.19 ms | 5.97 ms |        97% |   41.9 µs |  127 MiB |  0.6% |          42% |
|     8 | 22,482 | -11.8% | 0.36 ms | 1.36 ms | 6.59 ms |        98% |   43.7 µs |  127 MiB |  0.2% |          41% |
|     9 | 23,189 | -11.4% | 0.36 ms | 1.20 ms | 6.84 ms |        98% |   42.3 µs |  128 MiB |  0.2% |          41% |
|    10 | 23,401 |  -4.2% | 0.36 ms | 1.18 ms | 3.64 ms |        97% |   41.7 µs |  129 MiB |  0.3% |          43% |

Request (plus a `host` header):

```http
GET /nested/procedure_1?who=hello%20world HTTP/1.1
user-agent: orpc-benchmarks
accept: */*
```

Response:

```
{"name":"nested/procedure_1","date":"2026-12-31T10:42:47.487Z","input":{"who":"hello world"}}
```

</details>

The whole `openapi` group, measured in the same session:

| Library                     | Version |       Throughput | Relative                    | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :-------------------------- | :------ | ---------------: | :-------------------------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [oRPC](../openapi-orpc)     | 2.0.1   | **25,447 req/s** | fastest                     |   22,001 – 26,301 |     0.33 ms |     1.08 ms |          38.0 µs |  125 MiB |
| [**Hono**](../openapi-hono) | 4.13.19 | **23,193 req/s** | 1.10× slower (within noise) |   21,848 – 23,716 |     0.36 ms |     1.20 ms |          42.1 µs |  127 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 10 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/openapi-hono/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 96% on average
- Memory (RSS): 107 MiB – 131 MiB
- Event loop delay: 0.09 ms on average (max 9.72 ms)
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

# oRPC RPC Runtime Benchmark

- Evaluates the performance of oRPC's RPC runtime over HTTP on a project with **6 procedures** and **3 routers**, served by `RPCHandler` from `@orpc/server/node` on a plain `node:http` server.
- Inputs use a no-op [Standard Schema](https://github.com/standard-schema/standard-schema) validator rather than a schema library such as Zod, so the result reflects oRPC itself.
- Load: the `GET` request the official client (`RPCLink` with `method: "GET"`) sends for `nested.procedure_1("hello world")`, captured by [scripts/client.ts](./scripts/client.ts) at the start of each run.

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench rpc` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

oRPC 2.0.1 — 2026-12-31 (@orpc/server@2.0.1, @orpc/client@2.0.1)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **25,428 req/s** (median; rounds 24,699 – 27,446, CV 3.1%)             |
| Latency       | p50 0.33 ms · p90 0.66 ms · p99 1.08 ms · p99.9 1.75 ms · mean 0.39 ms |
| Server CPU    | 37.9 µs per request (96% of one core)                                  |
| Server memory | 124 MiB peak RSS (124 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round |  Req/s | Drift |     p50 |     p99 |     Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | -----: | ----: | ------: | ------: | ------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 25,823 | -0.8% | 0.33 ms | 1.07 ms | 6.40 ms |        96% |   37.2 µs |  121 MiB |  0.5% |          44% |
|     2 | 24,720 | +3.9% | 0.34 ms | 1.15 ms | 8.45 ms |        96% |   39.0 µs |  121 MiB |  0.4% |          44% |
|     3 | 25,338 | -5.4% | 0.33 ms | 1.07 ms | 11.7 ms |        96% |   38.0 µs |  116 MiB |  0.3% |          44% |
|     4 | 25,490 | +3.7% | 0.33 ms | 1.10 ms | 5.86 ms |        97% |   38.1 µs |  123 MiB |  0.5% |          44% |
|     5 | 24,699 | -3.3% | 0.33 ms | 1.17 ms | 12.1 ms |        94% |   38.3 µs |  125 MiB |  0.7% |          44% |
|     6 | 25,650 | +0.7% | 0.33 ms | 1.07 ms | 5.04 ms |        96% |   37.5 µs |  124 MiB |  0.7% |          45% |
|     7 | 26,182 | -2.4% | 0.32 ms | 1.03 ms | 6.53 ms |        97% |   36.9 µs |  124 MiB |  0.3% |          44% |
|     8 | 25,059 | +7.0% | 0.34 ms | 1.15 ms | 3.84 ms |        96% |   38.5 µs |  127 MiB |  0.1% |          43% |
|     9 | 27,446 | -2.4% | 0.32 ms | 0.88 ms | 3.50 ms |        99% |   36.0 µs |  120 MiB |  0.0% |          44% |
|    10 | 25,367 | -2.1% | 0.33 ms | 1.09 ms | 4.94 ms |        96% |   37.9 µs |  126 MiB |  0.2% |          46% |

Request (plus a `host` header):

```http
GET /nested/procedure_1?data=%7B%22json%22%3A%22hello+world%22%7D HTTP/1.1
user-agent: orpc-benchmarks
accept: */*
```

Response:

```
{"json":{"name":"nested/procedure_1","date":"2026-12-31T10:15:38.213Z","input":"hello world"},"meta":[["date","date"]]}
```

</details>

The whole `rpc` group, measured in the same session:

| Library                 | Version |       Throughput | Relative     | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :---------------------- | :------ | ---------------: | :----------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [**oRPC**](../rpc-orpc) | 2.0.1   | **25,428 req/s** | fastest      |   24,699 – 27,446 |     0.33 ms |     1.08 ms |          37.9 µs |  124 MiB |
| [tRPC](../rpc-trpc)     | 11.28.3 |  **6,968 req/s** | 3.65× slower |     4,889 – 7,479 |     1.10 ms |     6.19 ms |         143.1 µs |  356 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 30 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/rpc-orpc/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 96% on average
- Memory (RSS): 108 MiB – 133 MiB
- Event loop delay: 0.06 ms on average (max 16.9 ms)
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

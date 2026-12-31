# oRPC WebSocket Runtime Benchmark

- Evaluates the performance of oRPC's RPC runtime over **WebSocket** on a project with **6 procedures** and **3 routers**, served by `RPCHandler` from `@orpc/server/websocket` on a [`ws`](https://github.com/websockets/ws) server.
- Inputs use a no-op [Standard Schema](https://github.com/standard-schema/standard-schema) validator rather than a schema library such as Zod, so the result reflects oRPC itself.
- Load: the frame the official oRPC WebSocket client sends for `nested.procedure_1("hello world")`, captured by [scripts/client.ts](./scripts/client.ts) at the start of each run and replayed with a fresh id per request over 10 plain WebSocket connections, one request in flight each.

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench ws` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

oRPC 2.0.1 — 2026-12-31 (@orpc/server@2.0.1, @orpc/client@2.0.1, ws@8.23.0)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **24,907 req/s** (median; rounds 22,204 – 27,152, CV 6.4%)             |
| Latency       | p50 0.34 ms · p90 0.69 ms · p99 1.27 ms · p99.9 2.35 ms · mean 0.40 ms |
| Server CPU    | 38.5 µs per request (96% of one core)                                  |
| Server memory | 149 MiB peak RSS (138 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round |  Req/s | Drift |     p50 |     p99 |     Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | -----: | ----: | ------: | ------: | ------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 26,024 | +1.5% | 0.32 ms | 1.23 ms | 13.1 ms |        95% |   36.5 µs |  148 MiB |  0.3% |          49% |
|     2 | 25,499 | -3.4% | 0.33 ms | 1.24 ms | 40.9 ms |        95% |   37.3 µs |  145 MiB |  0.9% |          50% |
|     3 | 27,152 | +5.2% | 0.31 ms | 1.11 ms | 15.2 ms |        97% |   35.8 µs |  151 MiB |  0.4% |          50% |
|     4 | 25,063 | +2.1% | 0.33 ms | 1.29 ms | 19.6 ms |        96% |   38.3 µs |  150 MiB |  0.7% |          51% |
|     5 | 24,751 | -2.4% | 0.35 ms | 1.26 ms | 11.9 ms |        96% |   38.8 µs |  149 MiB |  0.9% |          50% |
|     6 | 24,344 | -5.5% | 0.35 ms | 1.33 ms | 18.7 ms |        97% |   40.1 µs |  143 MiB |  0.5% |          50% |
|     7 | 22,204 | +1.1% | 0.38 ms | 1.55 ms | 34.0 ms |        97% |   43.5 µs |  136 MiB |  0.4% |          48% |
|     8 | 22,510 | -0.4% | 0.40 ms | 1.37 ms | 17.6 ms |        97% |   42.9 µs |  155 MiB |  0.7% |          51% |
|     9 | 25,914 | -9.1% | 0.33 ms | 1.26 ms | 19.0 ms |        97% |   37.5 µs |  153 MiB |  0.4% |          51% |
|    10 | 23,431 | -4.7% | 0.37 ms | 1.37 ms | 16.8 ms |        96% |   41.0 µs |  148 MiB |  0.3% |          50% |

Frame (the id increments with each request):

```
{"id":"1","kind":"request","json":{"url":"/nested/procedure_1","body":{"json":"hello world"}}}
```

Response:

```
{"id":"1","kind":"response","json":{"body":{"json":{"name":"nested/procedure_1","date":"2026-12-31T10:29:03.245Z","input":"hello world"},"meta":[["date","date"]]}}}
```

</details>

The whole `ws` group, measured in the same session:

| Library                | Version |       Throughput | Relative     | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :--------------------- | :------ | ---------------: | :----------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [**oRPC**](../ws-orpc) | 2.0.1   | **24,907 req/s** | fastest      |   22,204 – 27,152 |     0.34 ms |     1.27 ms |          38.5 µs |  149 MiB |
| [tRPC](../ws-trpc)     | 11.28.3 | **18,113 req/s** | 1.38× slower |   15,564 – 20,199 |     0.46 ms |     1.53 ms |          54.3 µs |  117 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 30 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/ws-orpc/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 96% on average
- Memory (RSS): 107 MiB – 151 MiB
- Event loop delay: 0.08 ms on average (max 11.5 ms)
- Detected issues: none

Run on:

```
CPU: Intel(R) Xeon(R) Processor @ 2.10GHz (4 CPUs, no SMT, KVM VM)
Memory: 16087 MiB
OS: Ubuntu 24.04.5 LTS (Linux 6.18.44-fc-v5796 x64)
Node: v26.13.1 (V8 14.6.202.34-node.40)
pnpm: 12.21.0
```

<!-- result:end -->

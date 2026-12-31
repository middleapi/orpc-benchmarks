# tRPC WebSocket Runtime Benchmark

- Evaluates the performance of tRPC's RPC runtime over **WebSocket** on a project with **6 procedures** and **3 routers**, served by `applyWSSHandler` on a [`ws`](https://github.com/websockets/ws) server with the SuperJSON transformer.
- Inputs use a no-op [Standard Schema](https://github.com/standard-schema/standard-schema) validator rather than a schema library such as Zod, so the result reflects tRPC itself.
- Load: the frame the official tRPC WebSocket client sends for `nested.procedure_1.query("hello world")`, captured by [scripts/client.ts](./scripts/client.ts) at the start of each run and replayed with a fresh id per request over 10 plain WebSocket connections, one request in flight each. Driving the official client instead would mostly measure its send delay (a timer tick, at least 1 ms, before each batch).

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench ws` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

tRPC 11.28.3 — 2026-12-31 (@trpc/server@11.28.3, @trpc/client@11.28.3, superjson@2.2.6, ws@8.23.0)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **18,113 req/s** (median; rounds 15,564 – 20,199, CV 9.4%)             |
| Latency       | p50 0.46 ms · p90 0.88 ms · p99 1.53 ms · p99.9 2.39 ms · mean 0.55 ms |
| Server CPU    | 54.3 µs per request (98% of one core)                                  |
| Server memory | 117 MiB peak RSS (116 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round |  Req/s |  Drift |     p50 |     p99 |     Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | -----: | -----: | ------: | ------: | ------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 20,199 |  +1.2% | 0.42 ms | 1.21 ms | 3.72 ms |        98% |   48.6 µs |  119 MiB |  0.1% |          40% |
|     2 | 19,952 |  -1.9% | 0.42 ms | 1.32 ms | 4.31 ms |        98% |   49.2 µs |  114 MiB |  0.2% |          43% |
|     3 | 18,558 |  +2.0% | 0.46 ms | 1.37 ms | 5.53 ms |        98% |   53.0 µs |  119 MiB |  0.4% |          42% |
|     4 | 18,191 |  -1.4% | 0.45 ms | 1.60 ms | 5.37 ms |        98% |   54.1 µs |  118 MiB |  0.2% |          41% |
|     5 | 17,628 |  -0.0% | 0.51 ms | 1.46 ms | 7.92 ms |        99% |   55.9 µs |  117 MiB |  0.3% |          39% |
|     6 | 18,034 | -14.9% | 0.46 ms | 1.68 ms | 5.06 ms |        98% |   54.4 µs |  118 MiB |  0.6% |          40% |
|     7 | 15,618 | -12.4% | 0.57 ms | 1.74 ms | 7.13 ms |        97% |   62.2 µs |  117 MiB |  1.2% |          40% |
|     8 | 15,564 |  +8.8% | 0.57 ms | 1.73 ms | 10.5 ms |        98% |   63.2 µs |  116 MiB |  0.4% |          39% |
|     9 | 15,891 |  +1.7% | 0.57 ms | 1.65 ms | 6.68 ms |        98% |   61.7 µs |  113 MiB |  0.4% |          40% |
|    10 | 18,738 |  -5.3% | 0.45 ms | 1.36 ms | 3.86 ms |        98% |   52.3 µs |  117 MiB |  0.4% |          42% |

Frame (the id increments with each request):

```
{"id":1,"method":"query","params":{"input":{"json":"hello world"},"path":"nested.procedure_1"}}
```

Response:

```
{"id":1,"result":{"type":"data","data":{"json":{"name":"nested/procedure_1","date":"2026-12-31T10:29:43.439Z","input":"hello world"},"meta":{"values":{"date":["Date"]},"v":1}}}}
```

</details>

The whole `ws` group, measured in the same session:

| Library                | Version |       Throughput | Relative     | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :--------------------- | :------ | ---------------: | :----------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [oRPC](../ws-orpc)     | 2.0.1   | **24,907 req/s** | fastest      |   22,204 – 27,152 |     0.34 ms |     1.27 ms |          38.5 µs |  149 MiB |
| [**tRPC**](../ws-trpc) | 11.28.3 | **18,113 req/s** | 1.38× slower |   15,564 – 20,199 |     0.46 ms |     1.53 ms |          54.3 µs |  117 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 30 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/ws-trpc/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 96% on average
- Memory (RSS): 105 MiB – 117 MiB
- Event loop delay: 0.08 ms on average (max 7.32 ms)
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

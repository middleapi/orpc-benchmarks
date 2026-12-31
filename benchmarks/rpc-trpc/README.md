# tRPC RPC Runtime Benchmark

- Evaluates the performance of tRPC's RPC runtime over HTTP on a project with **6 procedures** and **3 routers**, served by tRPC's standalone adapter (`createHTTPServer`) with the SuperJSON transformer.
- Inputs use a no-op [Standard Schema](https://github.com/standard-schema/standard-schema) validator rather than a schema library such as Zod, so the result reflects tRPC itself.
- Load: the `GET` request the official client (`httpLink`) sends for `nested.procedure_1.query("hello world")`, captured by [scripts/client.ts](./scripts/client.ts) at the start of each run.

## How to run

```bash
pnpm bench          # this benchmark only (printed, not saved)
pnpm bench:profile  # Clinic.js Doctor report at .clinic/report.clinic-doctor.html
```

Committed results come from `pnpm bench rpc` at the repository root, which measures the whole group in one session; see the [methodology](../../README.md#methodology).

## Latest Result

<!-- result:start -->

tRPC 11.28.3 — 2026-12-31 (@trpc/server@11.28.3, @trpc/client@11.28.3, superjson@2.2.6)

| Metric        | Result                                                                 |
| :------------ | :--------------------------------------------------------------------- |
| Throughput    | **6,968 req/s** (median; rounds 4,889 – 7,479, CV 15%)                 |
| Latency       | p50 1.10 ms · p90 2.15 ms · p99 6.19 ms · p99.9 11.7 ms · mean 1.44 ms |
| Server CPU    | 143.1 µs per request (100% of one core)                                |
| Server memory | 356 MiB peak RSS (342 MiB average under load)                          |

<details>
<summary>Per-round results, request and response</summary>

Drift: throughput change from the first to the second half of the measurement window. A server still warming up rises in nearly every round.

| Round | Req/s |  Drift |     p50 |     p99 |      Max | Server CPU | CPU / req | Peak RSS | Steal | Load gen CPU |
| ----: | ----: | -----: | ------: | ------: | -------: | ---------: | --------: | -------: | ----: | -----------: |
|     1 | 7,346 |  +2.6% | 1.08 ms | 5.81 ms |  9.26 ms |       100% |  135.9 µs |  375 MiB |  0.0% |          17% |
|     2 | 5,271 | +11.3% | 1.29 ms | 7.20 ms | 400.6 ms |        99% |  188.6 µs |  337 MiB |  0.5% |          17% |
|     3 | 7,479 |  +2.9% | 1.02 ms | 5.72 ms | 205.3 ms |       100% |  133.6 µs |  378 MiB |  0.1% |          16% |
|     4 | 4,889 | -11.5% | 1.61 ms | 8.55 ms | 173.0 ms |       100% |  203.9 µs |  364 MiB |  0.2% |          16% |
|     5 | 5,434 | -34.6% | 1.35 ms | 7.15 ms |  84.0 ms |        99% |  182.4 µs |  306 MiB |  0.3% |          18% |
|     6 | 7,281 |  -4.7% | 1.10 ms | 5.66 ms |  10.9 ms |       100% |  137.3 µs |  347 MiB |  0.0% |          17% |
|     7 | 7,178 |  -9.1% | 1.09 ms | 6.29 ms |  18.0 ms |       100% |  138.7 µs |  425 MiB |  0.3% |          17% |
|     8 | 7,061 |  -3.7% | 1.12 ms | 5.70 ms |  13.5 ms |       100% |  141.2 µs |  325 MiB |  0.2% |          17% |
|     9 | 6,627 | +17.4% | 1.08 ms | 6.09 ms | 163.5 ms |       100% |  150.6 µs |  348 MiB |  0.1% |          16% |
|    10 | 6,874 |  +1.4% | 1.10 ms | 6.30 ms |  21.6 ms |       100% |  145.0 µs |  428 MiB |  0.3% |          17% |

Request (plus a `host` header):

```http
GET /nested.procedure_1?input=%7B%22json%22%3A%22hello%20world%22%7D HTTP/1.1
user-agent: orpc-benchmarks
accept: */*
```

Response:

```
{"result":{"data":{"json":{"name":"nested/procedure_1","date":"2026-12-31T10:16:18.423Z","input":"hello world"},"meta":{"values":{"date":["Date"]},"v":1}}}}
```

</details>

The whole `rpc` group, measured in the same session:

| Library                 | Version |       Throughput | Relative     | Range (min – max) | Latency p50 | Latency p99 | Server CPU / req | Peak RSS |
| :---------------------- | :------ | ---------------: | :----------- | ----------------: | ----------: | ----------: | ---------------: | -------: |
| [oRPC](../rpc-orpc)     | 2.0.1   | **25,428 req/s** | fastest      |   24,699 – 27,446 |     0.33 ms |     1.08 ms |          37.9 µs |  124 MiB |
| [**tRPC**](../rpc-trpc) | 11.28.3 |  **6,968 req/s** | 3.65× slower |     4,889 – 7,479 |     1.10 ms |     6.19 ms |         143.1 µs |  356 MiB |

<sub>Median of 10 rounds (fresh server each, order alternated) · 10 connections · 30 s warm-up + 10 s measured · server on CPU 3, load generator on CPUs 1-2.</sub>

Clinic.js Doctor profile from `pnpm bench:profile`, under the same load ([full report](./.clinic/report.clinic-doctor.html), [view in browser](https://htmlpreview.github.io/?https://github.com/middleapi/orpc-benchmarks/blob/main/benchmarks/rpc-trpc/.clinic/report.clinic-doctor.html)); it is a single round, so compare behaviour, not throughput:

- CPU usage: 100% on average
- Memory (RSS): 110 MiB – 331 MiB
- Event loop delay: 0.93 ms on average (max 109.4 ms)
- Detected issues: event loop delay (performance), memory heapUsed (performance), event loop utilization (performance; expected: the load keeps the server saturated)

Run on:

```
CPU: Intel(R) Xeon(R) Processor @ 2.10GHz (4 CPUs, no SMT, KVM VM)
Memory: 16087 MiB
OS: Ubuntu 24.04.5 LTS (Linux 6.18.44-fc-v5796 x64)
Node: v26.13.1 (V8 14.6.202.34-node.40)
pnpm: 12.21.0
```

<!-- result:end -->

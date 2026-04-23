# ChainCollect

> A production-grade multi-chain event listening and data collection service built in Go.

ChainCollect subscribes to EVM-compatible blockchain networks, parses on-chain events in real time, and broadcasts structured data to downstream services — replacing dependency on third-party indexing APIs with a self-hosted pipeline you fully control.

---

## Why I Built This

Most Web3 backend services rely on third-party APIs (Alchemy, Moralis, The Graph) for on-chain data. That works until it doesn't — rate limits, outages, data gaps, and costs that scale with your traffic.

ChainCollect is the infrastructure layer I built to own this pipeline end-to-end: from raw block ingestion to structured event delivery, with retry logic, reorg handling, and downstream fan-out.

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                   ChainCollect                      │
│                                                     │
│  BlockPoller ──► EventParser ──► Filter ──► Router  │
│       │               │                      │      │
│  (per chain)    (ABI decode)           Redis / DB   │
│                                              │      │
│                                           Pulsar    │
│                                         (fan-out)   │
└─────────────────────────────────────────────────────┘
         │
         ▼
  Downstream Services
  (AssetViewer / TokenOracle / CoreF / ...)
```

**Key design decisions:**

- **One goroutine pool per chain** — chains are isolated; a slow or reorging chain doesn't block others
- **Fixed-length priority queue** for broadcast buffer — bounds memory under backpressure while preserving ordering guarantees
- **Block confirmation window** — configurable confirmation depth per chain before emitting finalized events
- **Idempotent writes** — event records are keyed by `(chain_id, tx_hash, log_index)` to survive restarts and replays
- **Reorg detection** — tracks canonical block hashes; rolls back orphaned events automatically

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Go 1.22 |
| RPC | go-ethereum (ethclient), WebSocket subscription |
| Storage | MySQL (event store), Redis (dedup + cursor) |
| Messaging | Apache Pulsar (downstream fan-out) |
| API | gRPC + gRPC-Gateway |
| Deploy | Docker, Docker Compose |
| Codegen | sqlc, protoc |

---

## Supported Networks

EVM-compatible chains via standard JSON-RPC / WebSocket endpoint. Currently running against:

- Ethereum mainnet & testnets
- BSC, Polygon, Arbitrum, Base
- Movement (EVM-compatible layer)

Adding a new chain = one config entry. No code changes.

---

## Performance

Numbers from production environment:

- **Throughput**: 1,000+ transactions parsed per second (peak)
- **Latency**: on-chain event → downstream message delivery in **< 200ms**
- **Uptime**: continuous operation across chain upgrades and network instability

---

## Project Status

**Production** — running as the data foundation for a multi-chain asset management backend. Serving internal services and integrated with external projects.

---

## Related Services

This service is part of a self-hosted Web3 data infrastructure stack:

- [`asset-viewer`](../asset-viewer) — multi-chain asset balance aggregation and portfolio view
- [`token-oracle`](../token-oracle) — token metadata and USD price feed service
- `core-account` — tenant/account management with multi-chain wallet support
- `core-f` — on-chain yield product engine
- `vault-node` — custody and async settlement service

---

## Background

I originally built a version of this system at my previous job (one-point information / 一点资讯) as `ChainCollect` for a DID wallet product. When I started this independent project, I rebuilt it from scratch with lessons from that experience — better isolation, cleaner message contracts, and proper reorg handling.

The design patterns here are also informed by 1+ years working on Halo Social's chain listening infrastructure, which processed 1,000+ TPS in production for a 1M+ user platform.

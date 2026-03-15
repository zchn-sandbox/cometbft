# AGENTS.md — cometbft/cometbft

## What This Repo Is
CometBFT is a Byzantine Fault Tolerant (BFT) consensus engine for building distributed systems. It handles consensus, peer-to-peer networking, and the Application BlockChain Interface (ABCI) that connects the consensus engine to application logic. CometBFT is NOT where transaction execution, state machine logic, or IBC lives — those belong in cosmos/cosmos-sdk and cosmos/ibc-go respectively.

## Architecture Overview

| Package | Description | Key Types |
|---------|-------------|-----------|
| `consensus/` | BFT consensus state machine (Tendermint algorithm) | `State`, `RoundState`, `Reactor` |
| `p2p/` | Peer-to-peer networking (MConnTransport + experimental libp2p) | `Switch`, `Peer`, `Reactor` |
| `mempool/` | Transaction mempool (CList and AppMempool variants) | `Mempool`, `CListMempool`, `AppMempool` |
| `state/` | Blockchain state and block execution | `State`, `BlockExecutor`, `Store` |
| `store/` | Block and commit store (KV-backed) | `BlockStore` |
| `rpc/` | JSON-RPC and gRPC server | `ResultStatus`, `ResultBlock` |
| `abci/` | ABCI type definitions | `Application`, `RequestFinalizeBlock` |
| `types/` | Core types shared across packages | `Block`, `Tx`, `Vote`, `Validator` |
| `light/` | Light client implementation | `Client`, `Provider` |
| `evidence/` | Byzantine evidence handling | `Pool`, `Reactor` |
| `crypto/` | Cryptographic primitives (ed25519, secp256k1, BLS12-381) | `PrivKey`, `PubKey` |
| `libs/` | Utility libraries (log, service, pubsub, etc.) | `Logger`, `BaseService` |
| `config/` | Node configuration | `Config`, `P2PConfig`, `ConsensusConfig` |
| `lp2p/` | Experimental libp2p transport (QUIC-based, not default) | `Switch` |

## Scope Boundaries
- **BlockSTM (parallel tx execution)** lives in `cosmos/cosmos-sdk`, NOT here
- **IBC protocol** lives in `cosmos/ibc-go`, NOT here
- **Application state machine** lives in `cosmos/cosmos-sdk`, NOT here
- **libp2p transport** is experimental — guarded by config flag, NOT the default transport
- CometBFT only knows about `[]byte` transactions — it does NOT decode or execute them

## Development Workflow

### Build & Test
```bash
make build           # Build cometbft binary
make test            # Run all unit tests
make lint            # Run golangci-lint
make proto-gen       # Regenerate protobuf files (requires buf)
make e2e             # Run end-to-end tests (slow, requires Docker)
make benchmark       # Run benchmarks
```

### Pre-Push Checklist
1. `make lint` passes
2. `make test` passes
3. If `.proto` files changed: run `make proto-gen` and commit generated files
4. Add changelog entry in `CHANGELOG.md` under `Unreleased`

### Proto Changes
CometBFT uses `buf` for proto generation. After editing `.proto` files:
```bash
make proto-gen
make proto-lint
```
Do NOT edit generated `*.pb.go` files manually.

## Coding Conventions
- Follow `STYLE_GUIDE.md` for Go code style
- Use `libs/log` for logging — never `fmt.Println` in production code
- Services must embed `libs/service.BaseService` and implement `OnStart`/`OnStop`
- Reactors communicate via `p2p.Envelope` — never call other reactor methods directly
- All exported functions must have godoc comments

## Commit & PR Conventions
Conventional Commits with CometBFT scopes:
```
feat(consensus): add adaptive sync combined mode
fix(p2p): resolve peer connection race condition
fix(lp2p): enforce stream max size
chore(deps): bump go-libp2p to v0.38
docs(spec): update ABCI application lifecycle
test(mempool): add high-contention stress test
```

Breaking changes: append `!` e.g. `feat(abci)!: rename RequestBeginBlock`

## Key Invariants
| Invariant | Description |
|-----------|-------------|
| BFT safety | No two correct nodes commit different blocks at the same height |
| Monotonic height | `CommitHeight` is strictly increasing; never goes backward |
| Vote uniqueness | A validator signs at most one vote per height/round/step |
| Block hash consistency | All votes in a commit reference the same block hash |
| Mempool ordering | Transactions are delivered to the app in the order they were added (CListMempool) |

## Known Footguns
- **libp2p is experimental**: Do NOT enable it in production. Config: `p2p.use_libp2p = true`. Default is false.
- **AdaptiveSync (combined_mode)**: Replaces follower_mode. Lets nodes run blocksync and consensus simultaneously. Stable since March 2026.
- **Legacy Tendermint ADRs**: `docs/archive/adr/tendermint-core/` contains ~76 ADRs from before the CometBFT fork. Many may be outdated — verify against current code before trusting.
- **Two-repo history**: The CometBFT git history starts from the Tendermint fork point. Pre-fork history is in `tendermint/tendermint`.
- **RPC method `BroadcastTxSync` vs `BroadcastTxAsync`**: Async is deprecated; prefer Sync. With nop/AppMempool, behavior of broadcast methods changes.

## Test Patterns
- Unit tests: same package as code (`consensus/state_test.go` tests `consensus/state.go`)
- Integration tests: `test/` directory
- E2E tests: `test/e2e/` — requires Docker, slow, run on CI only
- Mock generation: `mockgen` via `make mocks`
- Never use `time.Sleep` in tests — use `require.Eventually` or channel-based synchronization

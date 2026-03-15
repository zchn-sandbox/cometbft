# Design: consensus

> Last updated: 2026-03-15 | Status: current

## What This Is
The consensus package implements the Tendermint BFT consensus algorithm for CometBFT. It drives the state machine that takes a set of validators through proposal, prevote, precommit, and commit phases to finalize blocks.

## Key Design Decisions
- **Reactor pattern:** The consensus engine communicates with peers through the p2p `Reactor` interface — it sends and receives `p2p.Envelope` messages. It never calls peer methods directly.
- **WAL (Write-Ahead Log):** All consensus state transitions are written to a WAL before being applied, enabling crash recovery without losing progress within a round.
- **AdaptiveSync (combined_mode):** Nodes can now run blocksync and consensus simultaneously. This replaced `follower_mode` (March 2026) to prevent lagging peers from getting stuck.
- **Timeouts are configurable:** All round timeouts (propose, prevote, precommit) are in `config.ConsensusConfig`. They are NOT hardcoded.

## What Was Considered and Rejected
- **Fully async consensus:** Synchronous round management (with timeouts via goroutines) was preferred over fully async because it makes crash recovery and WAL replay deterministic.

## Invariants
- No two correct validators commit different blocks at the same height
- A validator signs at most one vote per height/round/step
- Heights are strictly monotonically increasing
- The commit for height H contains ≥ ⅔ voting power of validators

## Known Limitations
- Single-threaded consensus core — the `receiveRoutine` processes all messages sequentially. This is intentional for correctness but limits throughput.
- AdaptiveSync is new (March 2026) — may have edge cases in adversarial network conditions.

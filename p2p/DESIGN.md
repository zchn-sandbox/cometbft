# Design: p2p

> Last updated: 2026-03-15 | Status: current

## What This Is
The p2p package implements peer-to-peer networking for CometBFT. It manages peer connections, message routing to reactors, and peer discovery (via PEX reactor). The default transport is MConnTransport (TCP + multiplexing). An experimental libp2p/QUIC transport is in `lp2p/`.

## Key Design Decisions
- **Switch-centric routing:** All peer connections are managed by a central `Switch`. Reactors register channel IDs with the Switch and send/receive via the Switch rather than directly to peers.
- **MConnTransport:** Uses a custom multiplexed connection protocol over TCP. Each logical channel gets a dedicated goroutine pair for send/receive.
- **libp2p as experimental alternative:** QUIC-based transport via go-libp2p lives in `lp2p/`. Enabled via `p2p.use_libp2p = true` config. Uses QUIC streams instead of TCP channels. NOT the default.

## What Was Considered and Rejected
- **gRPC for p2p:** gRPC adds HTTP/2 overhead for high-frequency small messages. MConn's custom framing is more efficient for consensus gossip patterns.

## Invariants
- A peer appears in PeerSet at most once (by NodeID)
- Reactors receive messages only on channels they registered

## Known Limitations
- MConnTransport has head-of-line blocking across logical channels — a large message on one channel can delay smaller messages on others.
- libp2p integration is experimental; not all MConn features are parity-implemented yet.

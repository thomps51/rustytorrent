# RustyTorrent

A BitTorrent client written from scratch in Rust. No BitTorrent libraries — every protocol component (bencoding, peer wire protocol, tracker communication, µTP) is implemented by hand.

## What's implemented

- **Full BitTorrent Peer Wire Protocol** (BEP0003) — handshake, choke/unchoke, interested/not-interested, bitfield, piece request/transfer, keep-alive
- **Bencoding** — custom parser and encoder for `.torrent` file parsing and tracker responses
- **HTTP and UDP tracker clients** — both announce protocols implemented per spec (BEP15 for UDP)
- **µTP (BEP29)** — micro transport protocol over UDP with sliding window reliability, retransmission, and sequence/ack tracking
- **Multi-torrent support** — download and upload multiple torrents concurrently
- **Piece verification** — SHA-1 hash validation with automatic re-request on failure
- **Endgame mode** — duplicate requests across peers to minimize tail latency on the final pieces

## Architecture

Three threads coordinate via channels:

1. **Controller** — single-threaded mio event loop handling all network I/O and protocol logic for both TCP and µTP connections
2. **Disk manager** — handles file reads (for uploads) and writes (for completed pieces) on a dedicated thread
3. **Tracker manager** — periodic announces to HTTP/UDP trackers

The deliberate choice of **non-blocking I/O with mio** over an async runtime keeps the networking tight and avoids runtime complexity. All connection state (handshaking, established, buffer management) is managed explicitly.

### Key internals

- **PieceAssigner** — distributes pieces across peers, switches to endgame mode when the queue empties
- **BlockCache** — in-memory write buffer that collects blocks per-piece and validates the hash before flushing to disk
- **ReadBuffer** — ring buffer for TCP reads with shift-left compaction to avoid allocation churn
- **BlockReader** — ensures block data flows directly from receive buffer to cache without intermediate copies
- **recvmmsg/sendmmsg** — batched UDP syscalls (Linux) to reduce overhead on µTP traffic

## Usage

```
cargo run --release --bin torrent_client -- <path-to-torrent-file>
```

Logging is controlled via `RUST_LOG`:

```
RUST_LOG=debug cargo run --release --bin torrent_client -- file.torrent
```

## "From scratch" scope

Everything defined in the BitTorrent spec is hand-written: bencoding, peer wire protocol, tracker protocols, piece/block management. Standard libraries are used where the spec doesn't define something new (e.g., `reqwest` for HTTP, `sha-1` for hashing, `mio` for I/O polling).

The one exception is µTP — BEP29 is underspecified enough that I had to resort to Wireshark captures of qBittorrent traffic to figure out the actual protocol behavior.

## References

- [BEP 0003 — The BitTorrent Protocol](https://www.bittorrent.org/beps/bep_0003.html)
- [Unofficial BitTorrent Specification](https://wiki.theory.org/index.php/BitTorrentSpecification)
- [BitTorrent Economics Paper](http://bittorrent.org/bittorrentecon.pdf)

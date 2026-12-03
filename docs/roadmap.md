# Roadmap

Each milestone ends with a test that has to pass. A milestone is not done because the code exists.

| # | Milestone | Scope | Exit test |
| --- | --- | --- | --- |
| M0 | Plan | Repository, `go.mod` on the newest stable Go, `golangci-lint`, CI on Linux, macOS and Windows, `docs/design.md`, first ADRs (the stream multiplexer: a library or our own framing; the control protocol; one binary for client and server). | CI green on a binary that prints its name and version. |
| M1 | One TCP tunnel | `culvert server` and `culvert tcp <port>`. One outbound TLS connection, a control channel, one stream per public connection, half-close carried in both directions. | 100 MB sent through the tunnel arrives with the same SHA-256, in both directions at once. Closing the write side on one end is seen as end of file on the other while the opposite direction keeps flowing. After the test `goleak` finds no goroutine left. |
| M2 | HTTP by hostname | `culvert http <port>`. The server routes by `Host`, assigns subdomains, passes WebSockets and streamed responses through, and sets the forwarding headers. | Two clients on two hostnames under load: no request reaches the wrong client. A WebSocket echo works through the tunnel. A response streamed over ten seconds arrives as it is written, not at the end. A request for an unknown hostname gets a 404 from the server and reaches no client. |
| M3 | Auth and reconnect | Tokens checked before anything is opened, heartbeats, reconnect with backoff and jitter, a hostname reserved for its client across reconnects, flow control per stream. | A wrong token is refused and no listener is opened. After a server restart the client is back on the same hostname within a stated time. With one stream's reader stalled, the server's memory stays under a stated bound and the other streams keep their throughput. |
| M4 | TLS at the edge | Certificates through ACME for the server's hostnames, renewal, a fallback to a provided wildcard certificate. | Against Pebble, the ACME test server: a new hostname is served with an issued certificate, and a certificate close to expiry is renewed without dropping open connections. |
| M5 | Limits and observability | Per-tunnel connection and rate limits, Prometheus metrics, a request log on the client, graceful shutdown that drains streams. A load test with results committed under `docs/benchmark-results/`. | A tunnel over its limit gets 429 and the others are unaffected. SIGTERM on the server finishes in-flight requests within the deadline. The throughput and latency overhead against a direct connection is published, with the hardware and the command. |
| M6 | Hardening | Fuzz targets for the control protocol and the frame parser. Hostile clients: oversized frames, streams never closed, a flood of opens, a slow handshake. | One hour of fuzzing per target without a crash or a hang. Each hostile client is cut off within a stated time and costs the server a bounded amount of memory. The whole suite passes under `-race`. |
| M7 | Documentation and release | README with a quickstart on one machine, a deployment guide for a small VPS, an architecture diagram as light and dark PNG, release binaries for six targets, `CHANGELOG.md`. Tag v0.1.0 only after the owner says yes. | The quickstart works from a clean clone. Building twice gives the same SHA-256. Every number in the README names the command that produced it. |

## Not planned

A hosted service, UDP, and anything that turns this into a VPN.

## Progress

Nothing yet. This file gets one dated entry per milestone, with what was tested and what was not.

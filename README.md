# culvert

A self-hosted reverse tunnel: put a service running on your laptop behind a public hostname, through a server you run yourself.

```
culvert http 3000
```

The client dials out to your culvert server over TLS and keeps one connection open. The server accepts public traffic for a hostname and sends each request down that connection as its own stream. Nothing on your side has to listen on a public address or open a port.

A culvert is the pipe that carries a stream under a road, so neither has to stop for the other.

## Status

Planned. The repository holds the roadmap and nothing runs yet. Work starts at M0; see [docs/roadmap.md](docs/roadmap.md).

## What it will do

- TCP tunnels and HTTP tunnels routed by hostname, WebSockets included.
- Many streams over one outbound TLS connection, with backpressure so a slow reader cannot fill the server's memory.
- Token authentication, reconnects that keep the same hostname, heartbeats.
- Certificates at the edge through ACME.
- Per-tunnel limits, Prometheus metrics and a request log.

## What it will not do

- A hosted service. You run the server.
- UDP.
- A replacement for a VPN or a mesh network.

## Built with

Go 1.27 and mostly the standard library: `net`, `crypto/tls`, `net/http`.

## Licence

Apache-2.0. See [LICENSE](LICENSE).

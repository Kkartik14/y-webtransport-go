# y-webtransport-go

> WebTransport server for Y.js real-time collaboration — QUIC streams + unreliable datagrams.

[![Go Reference](https://pkg.go.dev/badge/github.com/Kkartik14/y-webtransport-go.svg)](https://pkg.go.dev/github.com/Kkartik14/y-webtransport-go)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- 🚀 **WebTransport/HTTP3** — Modern QUIC-based transport
- ⚡ **19ms latency** — Tested over real network conditions
- 🎯 **Unreliable datagrams** — For cursor/presence sync
- 🔄 **Reliable streams** — For document sync
- 🏠 **Room-based** — Multiple collaboration rooms
- 🔌 **Works with y-web-transport** — JavaScript client

## Installation

```bash
go install github.com/Kkartik14/y-webtransport-go@latest
```

Or clone and build:

```bash
git clone https://github.com/Kkartik14/y-webtransport-go.git
cd y-webtransport-go
go build -o y-webtransport-server .
```

## Quick Start

### 1. Get TLS Certificate

**Production (Let's Encrypt):**
```bash
sudo certbot certonly --standalone -d your-domain.com
```

**Development (Self-Signed):**
```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout localhost.key -out localhost.pem -days 14 -nodes \
  -subj "/CN=localhost"
```

### 2. Run Server

```bash
export CERT_FILE=/etc/letsencrypt/live/your-domain.com/fullchain.pem
export KEY_FILE=/etc/letsencrypt/live/your-domain.com/privkey.pem
export QUIC_PORT=4433
export HTTP_PORT=443

sudo ./y-webtransport-server
```

### 3. Connect Client

```typescript
import { WebTransportProvider } from 'yjs-webtransport';
import * as Y from 'yjs';

const doc = new Y.Doc();
const provider = new WebTransportProvider(
  'https://your-domain.com',
  'my-room',
  doc
);
```

## Configuration

| Environment Variable | Default | Description |
|---------------------|---------|-------------|
| `CERT_FILE` | (required) | Path to TLS certificate |
| `KEY_FILE` | (required) | Path to TLS private key |
| `QUIC_PORT` | `4433` | WebTransport port (UDP) |
| `HTTP_PORT` | `443` | HTTPS health check port (TCP) |
| `DOMAIN` | `localhost` | Domain name (for logs) |

## Endpoints

| Endpoint | Protocol | Description |
|----------|----------|-------------|
| `/collab/{room}` | WebTransport | Collaboration room |
| `/health` | HTTPS | Health check |

## Protocol

### Streams (Reliable - for document sync)

1. Client opens bidirectional stream
2. First byte: stream type (`0x01` = sync)
3. Messages: `[length:2 bytes][payload]`
4. Payload: Y.js sync protocol messages

### Datagrams (Unreliable - for cursors)

- 8-byte packets: echoed back (latency measurement)
- Other packets: broadcast to room

## Firewall

```bash
# UFW
sudo ufw allow 4433/udp
sudo ufw allow 443/tcp

# iptables (if UFW not enough)
sudo iptables -I INPUT 1 -p udp --dport 4433 -j ACCEPT
```

### Cloud Providers

- **Oracle Cloud**: Add UDP 4433 to Security List
- **AWS**: Add UDP 4433 to Security Group
- **GCP**: Add UDP 4433 firewall rule

## Systemd Service

Create `/etc/systemd/system/y-webtransport.service`:

```ini
[Unit]
Description=y-webtransport WebTransport Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/y-webtransport
ExecStart=/opt/y-webtransport/y-webtransport-server
Restart=always
RestartSec=5
Environment=CERT_FILE=/etc/letsencrypt/live/your-domain.com/fullchain.pem
Environment=KEY_FILE=/etc/letsencrypt/live/your-domain.com/privkey.pem
Environment=QUIC_PORT=4433
Environment=HTTP_PORT=443

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable y-webtransport
sudo systemctl start y-webtransport
```

## Benchmarks

Real network test (India → Oracle Cloud India):

```
Average RTT: 19.4ms
P50: 17.7ms
P99: 46.1ms
Delivery: 99.8%
```

## Related

- [yjs-webtransport](https://www.npmjs.com/package/yjs-webtransport) — JavaScript client (npm)
- [quic-go](https://github.com/quic-go/quic-go) — Go QUIC implementation
- [Y.js](https://github.com/yjs/yjs) — CRDT library

## License

MIT © Kartik Gupta

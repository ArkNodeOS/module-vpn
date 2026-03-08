# WireGuard VPN — Ark Node Module

> WireGuard VPN one-click setup — manage peers, generate QR codes for phone setup

**Icon:** 🔒  
**Version:** 1.0.0  
**Author:** ArkNodeOS

## Installation

Install via the Ark Node dashboard or CLI:

```bash
ark install vpn
```

Or from the registry directly:

```bash
ark install https://github.com/ArkNodeOS/module-vpn
```

## What it does

WireGuard VPN one-click setup — manage peers, generate QR codes for phone setup.

This module integrates with the Ark Node platform to provide a self-hosted `vpn` service on your personal server.

## Permissions Required

```json
["docker", "network", "system"]
```

## API Routes

See `src/index.ts` for all available routes. All routes are served under `/modules/vpn/`.

## Development

```bash
# Clone ark-node-core for local dev
git clone https://github.com/ArkNodeOS/ark-node-core
cd ark-node-core
npm install

# Run tests for this module
node --experimental-strip-types --test tests/apps/vpn.test.ts
```

## Contributing

Open issues or PRs at [ArkNodeOS/module-vpn](https://github.com/ArkNodeOS/module-vpn).  
For platform issues, visit [ArkNodeOS/ark-node-core](https://github.com/ArkNodeOS/ark-node-core).

## License

MIT © ArkNodeOS

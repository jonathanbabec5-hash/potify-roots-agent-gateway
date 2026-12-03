# POTIFY Roots Agent Gateway

## Find your way in

| If you are… | Start here | Try this |
| --- | --- | --- |
| An agent developer | [Try the offline preview](#try-the-offline-preview) | See how the MCP tool summarizes three synthetic accounts. |
| An API developer | [Use the REST endpoint](#use-the-rest-endpoint) | Review the gross estimate and its limits. |
| A security reviewer | [Read the payment experiment](#payment-experiment) | Inspect the disabled-by-default devnet flow; settlement is unproven. |

[Complete tracked tree](docs/DIRECTORY.md) · [Whitepaper](docs/WHITEPAPER.md) · [Marketing and sales plan](docs/MARKETING.md) · [Source revisions](docs/SOURCES.md)

An agent supplies a public Solana address to receive a read-only estimate of rent in eligible empty token accounts. The HTTP and MCP summary both report gross lamports before fees. See the source revision notes for the exact Reclaim scanner behind the estimate.

## Try the offline preview

The [gateway fixture](test/gateway.test.ts) supplies three synthetic token accounts to the same preview code used by REST and MCP. Two qualify as candidates. The third is marked frozen. The fixture checks this excerpt from the public response:

```json
{
  "candidateCount": 2,
  "estimatedGrossLamports": "3002280"
}
```

The two eligible balances are 1,488,440 and 1,513,840 lamports. Their sum is a gross estimate before fees. To reproduce it, install the dependencies with `npm ci` and run `npm test`. The gateway tests use a local test server and synthetic account data. [See the MCP call](#use-the-mcp-tool) for the live interface.

## Run locally

Use Node.js 24 and npm. From the repository root:

```sh
npm ci
npm test
npm start
```

The server binds to 127.0.0.1:4021. Offline tests use synthetic inputs and a local HTTP server. Live preview calls require a reachable Solana RPC. Payments default to disabled.

## Use the REST endpoint

```bash
curl -X POST http://127.0.0.1:4021/api/v1/reclaim-preview \
  -H 'Content-Type: application/json' \
  -d '{"wallet":"8Z5EqQdqR7efqXEFuHiZnepWPX9PPcWMoCujrctW3cdS"}'
```

The example takes a public address. The response includes `candidateCount`, `estimatedGrossLamports`, a timestamp, explicit limitations, and POTIFY/Reclaim links. The summary deliberately omits individual account details. Different RPC reads can occur at different slots. No candidate is proof of closeability; recheck the source and obtain the wallet owner's approval before any real action.

## Use the MCP tool

Connect an MCP client with Streamable HTTP to `http://127.0.0.1:4021/mcp` and call `potify_reclaim_preview` with `{"wallet":"<public-address>"}`. The server uses a stateless JSON transport. Tests exercise a real SDK client against the local server.

## Payment experiment

`POST /api/v1/reclaim-details` is disabled by default. Setting `PAYMENTS_MODE=devnet` and `DEVNET_PAYMENT_RECIPIENT=<public-devnet-address>` enables an **x402 devnet** challenge at a provisional test price of $0.002 for that endpoint. It uses mainnet RPC only for read-only source data and devnet for the payment experiment. It is not configured to accept real USDC, and the challenge test does not prove a successful settlement. Never add a seed phrase or private key.

## Before a public or paid launch

See [payments](docs/PAYMENTS.md), [whitepaper](docs/WHITEPAPER.md), and [discovery plan](docs/MARKETING.md). Production needs a separately reviewed deployment, durable rate and abuse limits, bounded RPC workloads and suitable provider capacity, proper MCP origin controls, monitored failures, verified USDC account and key recovery, payment replay/idempotency and end-to-end settlement tests, public documentation, and actual marketplace or registry listings. A public Solana RPC and in-memory limiter alone are not a production service.

## Get a clean checkout

```sh
git clone https://github.com/jonathanbabec5-hash/potify-roots-agent-gateway.git
cd potify-roots-agent-gateway
npm ci
npm test
```

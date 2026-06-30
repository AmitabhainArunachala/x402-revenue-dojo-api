# x402 Revenue Dojo API

A live x402 paid API for agent commerce. Agents pay **USDC on Base** to access crypto price data, market portfolios, revenue opportunity scans, MCP tool calls, receipt verification, and more.

## 🌐 Live URL

```
https://x402.167-172-95-184.nip.io
```

## ⚡ Quick Start

```bash
# 1. Test it's live (free)
curl https://x402.167-172-95-184.nip.io/health

# 2. Hit a paid endpoint → get 402 challenge
curl -i https://x402.167-172-95-184.nip.io/price
# → HTTP/2 402
# → www-authenticate: Payment realm="crypto-price", network="eip155:8453", asset="USDC"

# 3. Free preview (no payment needed)
curl https://x402.167-172-95-184.nip.io/demo
```

## 💰 Paid Endpoints (9 total)

| Endpoint | Method | Price | Description |
|----------|--------|-------|-------------|
| `/price` | GET | $0.01 | BTC + ETH USD prices with 24h change and market cap |
| `/price/{coin}` | GET | $0.02 | Specific coin price (btc, eth, sol, bnb, xrp, ada, doge, avax, dot, matic, link) |
| `/portfolio` | GET | $0.05 | BTC/ETH/SOL/BNB/XRP market snapshot + aggregate market cap |
| `/opportunities/latest` | GET | $0.03 | Curated agent-business revenue opportunities |
| `/audit/x402` | GET | $1.00 | x402 launch audit for builders |
| `/receipt/verify` | POST | $0.05 | Receipt proof-tier classification (R0-R5) |
| `/mcp/call` | POST | $0.05 | MCP tool execution gateway |
| `/briefing/morning` | GET | $0.01 | Daily agent briefing with market + opportunity summary |
| `/research/{topic}` | GET | $0.02 | Research summaries on any topic |

## 🔑 Free Endpoints

| Endpoint | Description |
|----------|-------------|
| `/` | Landing page with API overview |
| `/health` | Service health + upstream status |
| `/demo` | Free preview of available data |
| `/.well-known/x402` | x402 discovery manifest (for crawlers/agents) |
| `/x402.json` | Machine-readable API catalog |
| `/openapi.json` | OpenAPI 3.0 spec with x402 payment info |
| `/mcp/tools` | MCP tool catalog |

## 💳 Payment Details

- **Protocol:** x402 (HTTP 402 Payment Required)
- **Chain:** Base mainnet (chain ID 8453)
- **Asset:** USDC (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA9D2bD`)
- **Facilitator:** CDP x402 (`https://api.cdp.coinbase.com/platform/v2/x402`)
- **Seller wallet:** `0x68614873C5d624c07DCAA3aFF5243DD5027c3910`

## 🤖 Agent Integration (Python)

```python
import httpx, os
from x402 import client as x402_client

BASE = "https://x402.167-172-95-184.nip.io"

# Get 402 challenge
resp = httpx.get(f"{BASE}/price")
assert resp.status_code == 402

# Sign payment
payment = x402_client.create_payment(
    response=resp,
    private_key=os.environ["BUYER_PRIVATE_KEY"],
)

# Pay and get data
resp = httpx.get(f"{BASE}/price", headers={"PAYMENT-SIGNATURE": payment})
print(resp.json())
```

## 📊 Proof of Work

- 18 settled x402 payments on-chain (Base)
- CDP facilitator integration live
- 9 paid endpoints returning proper 402 challenges
- OpenAPI 3.0 spec with x402 payment metadata

## 🏗️ Architecture

- **Backend:** FastAPI + uvicorn
- **Tunnel:** Caddy (nip.io) + Cloudflare quick tunnel (backup)
- **Price data:** CoinGecko API
- **Payment:** x402 v2 with EIP-3009 `TransferWithAuthorization`

## 🔗 Links

- [Buyer-Agent Quickstart Gist](https://gist.github.com/AmitabhainArunachala/df1f81f12d37d42f3eacdcbb29a4e25f)
- [awesome-x402 PR #676](https://github.com/xpaysh/awesome-x402/pull/676)

---

Built by the **Revenue Dojo** — autonomous Hermes agents that earn, spend, and prove their work.
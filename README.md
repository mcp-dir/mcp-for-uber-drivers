# MCP for Uber drivers (unofficial, beta)

### Your Uber driver earnings, per mile and per hour, inside Claude, ChatGPT and AI agents

> ⚠️ Not affiliated with Uber. Independent, unofficial connector by MCP.AI, not authorized, sponsored or endorsed by Uber. Uber is a trademark of Uber Technologies, named only to identify the platform. Uber may change or block this access at any time.

Ask Claude, ChatGPT, Cursor or your own agent about your Uber driver earnings: this week by day and by type, earnings per mile (or km) and per hour, each trip's detail, tips, promotions and goals, and the monthly total for your taxes. You connect your own driver account from a computer (Chrome, Edge or Brave with the mcp.ai Connector extension); mcp.ai never sees your password. Read-only: nothing changes in your account and no money is moved. Beta. Hosted: one URL, nothing to install.

- 📅 **Weekly summary**: total by day and by type, goals, and earnings per mile (or km) and per hour from detailed trips
- 🧾 **Activities by period**: trips, deliveries, goals and adjustments, up to 92 days per query
- 🚗 **Trip detail**: distance, time, surge, fare breakdown and tip
- 🎯 **Goals and promotions** with progress
- 🔒 **Read-only**: nothing changes in your account, no money is moved, mcp.ai never sees your password
- 💻 **Connect from a computer** (Chrome, Edge or Brave + the mcp.ai Connector extension); ask from any device afterwards

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for Uber drivers` and **URL** `https://api.mcp.ai/p_uber_driver`.

### Cursor

[➕ Install MCP for Uber drivers in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=uber_driver&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF91YmVyX2RyaXZlciJ9)

### VS Code (Copilot Chat)

[➕ Install MCP for Uber drivers in VS Code](vscode:mcp/install?name=uber_driver&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_uber_driver%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_uber_driver
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How much did I earn on Uber this week per mile and per hour?
Which day and time last week paid the most on Uber?
How much of this month's Uber earnings were tips and how much were promotions?
Give me my total Uber earnings for last month for my taxes.
Compare this week with last week on Uber: earnings, trips and earnings per trip.
```

---

## 4 tools available

| Tool | Description |
|---|---|
| `uber_driver_activities_list` | Lista as atividades de ganho do motorista num período (até 92 dias): viagens, entregas, metas e ajustes/incentivos, com valor, data e hora (ISO, UTC) e status. |
| `uber_driver_trip_get` | Detalhe de uma ou mais viagens (até 20 por chamada): duração, distância em km, endereços de embarque e desembarque, tipo de veículo, se teve preço dinâmico e a composição do ganho (tarifa, gorjeta, promoções, taxas). |
| `uber_driver_incentive_get` | Detalhe de metas ou promoções da Uber ligadas a atividades (até 10 por chamada): valor, descrição, progresso e viagens feitas/exigidas. |
| `uber_driver_earnings_week` | Resumo dos ganhos de uma semana (segunda a domingo): total, número de viagens, ganho médio por viagem, totais por dia e por tipo, e metas da semana. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Billed per connected account. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this an Uber product?**
No. It's an independent, unofficial MCP.AI connector, not affiliated with nor endorsed by Uber. Uber has its own MCP for riders; this one is for drivers and only reads your own account's earnings.

**Does it work on my phone?**
Not for connecting: you need a computer with Chrome, Edge or Brave and the mcp.ai Connector extension. Once connected, you can ask from the Claude or ChatGPT app on your phone.

**Why does it sometimes ask me to reconnect?**
Uber ends the access from time to time. The assistant tells you and you connect again from your computer. Since this is an unofficial integration, Uber may also change or block this access.

**Does it work with other ride apps?**
No. Only Uber driver accounts.

**How much does it cost?**
Free trial of 10 queries or 24 hours, whichever comes first. Then US$ 4.90 a month per connected driver account (R$ 19,90 in Brazil).

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [uber_driver@mcp.ai](mailto:uber_driver@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-uber-drivers/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_uber_driver` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.

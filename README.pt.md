# MCP for Uber drivers

### Os seus ganhos de motorista Uber, por km e por hora, dentro do Claude, ChatGPT e agentes de IA

> ⚠️ Não é afiliado à Uber. Conector independente e não oficial da MCP.AI, não autorizado, patrocinado nem endossado pela Uber. Uber é marca da Uber Technologies, citada só para identificar a plataforma. A Uber pode mudar ou bloquear esse acesso a qualquer momento.

Pergunte ao Claude, ao ChatGPT, ao Cursor ou ao seu agente sobre os seus ganhos de motorista Uber: a semana por dia e por tipo, ganho por km e por hora, o detalhe de cada viagem, gorjetas, promoções e metas, e o total do mês para o carnê-leão. Você conecta a sua própria conta de motorista pelo computador (Chrome, Edge ou Brave com a extensão mcp.ai Connector); a mcp.ai nunca vê a sua senha. Só leitura: nada muda na sua conta e nenhum dinheiro é movimentado. Beta. Hospedado: uma URL, nada para instalar.

- 📅 **Resumo da semana**: total por dia e por tipo, metas e ganho por km e por hora das viagens detalhadas
- 🧾 **Atividades por período**: viagens, entregas, metas e ajustes, até 92 dias por consulta
- 🚗 **Detalhe da viagem**: distância, tempo, dinâmico, composição do valor e gorjeta
- 🎯 **Metas e promoções** com o progresso
- 🔒 **Só leitura**: nada muda na sua conta, nenhum dinheiro é movimentado, a mcp.ai nunca vê a sua senha
- 💻 **Conecte pelo computador** (Chrome, Edge ou Brave + a extensão mcp.ai Connector); depois pergunte de qualquer aparelho

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `MCP for Uber drivers` e **URL** `https://api.mcp.ai/p_uber_driver`.

### Cursor

[➕ Instalar MCP for Uber drivers no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=uber_driver&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF91YmVyX2RyaXZlciJ9)

### VS Code (Copilot Chat)

[➕ Instalar MCP for Uber drivers no VS Code](vscode:mcp/install?name=uber_driver&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_uber_driver%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_uber_driver
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quanto eu ganhei essa semana na Uber por km e por hora?
Qual dia e qual horário da semana passada rendeu mais na Uber?
Quanto foi gorjeta e quanto foi promoção neste mês na Uber?
Me dá o total que ganhei na Uber no mês passado para eu lançar no carnê-leão.
Compara essa semana com a passada na Uber: ganhos, viagens e ganho por viagem.
```

---

## 4 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `uber_driver_activities_list` | Lista as atividades de ganho do motorista num período (até 92 dias): viagens, entregas, metas e ajustes/incentivos, com valor, data e hora (ISO, UTC) e status. |
| `uber_driver_trip_get` | Detalhe de uma ou mais viagens (até 20 por chamada): duração, distância em km, endereços de embarque e desembarque, tipo de veículo, se teve preço dinâmico e a composição do ganho (tarifa, gorjeta, promoções, taxas). |
| `uber_driver_incentive_get` | Detalhe de metas ou promoções da Uber ligadas a atividades (até 10 por chamada): valor, descrição, progresso e viagens feitas/exigidas. |
| `uber_driver_earnings_week` | Resumo dos ganhos de uma semana (segunda a domingo): total, número de viagens, ganho médio por viagem, totais por dia e por tipo, e metas da semana. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**É um produto da Uber?**
Não. É um conector independente e não oficial da MCP.AI, não é afiliado nem endossado pela Uber. A Uber tem um MCP próprio para passageiros; este é do lado do motorista e só lê os ganhos da sua conta.

**Funciona pelo celular?**
Para conectar, não: precisa de um computador com Chrome, Edge ou Brave e a extensão mcp.ai Connector. Depois de conectado, você pode perguntar pelo app do Claude ou do ChatGPT no celular.

**Por que às vezes pede para reconectar?**
A Uber encerra o acesso de tempos em tempos. O assistente avisa e você conecta de novo pelo computador. Como é uma integração não oficial, a Uber também pode mudar ou bloquear esse acesso.

**Funciona com a 99, o inDrive ou o iFood?**
Não. Só conta de motorista da Uber.

**Quanto custa?**
Teste grátis de 10 consultas ou 24 horas, o que vier primeiro. Depois, R$ 19,90 por mês por conta de motorista conectada (US$ 4,90 fora do Brasil).

**O servidor é open source?**
O servidor é proprietário (hospedado). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [uber_driver@mcp.ai](mailto:uber_driver@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-uber-drivers/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_uber_driver` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.

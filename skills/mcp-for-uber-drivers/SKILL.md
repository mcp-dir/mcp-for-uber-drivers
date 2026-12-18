---
name: mcp-for-uber-drivers
description: The user's own Uber driver earnings (unofficial, read-only, beta): weekly summary with earnings per km and per hour (uber_driver_earnings_week), activities by period (uber_driver_activities_list), trip detail (uber_driver_trip_get), goals and promotions (uber_driver_incentive_get). Convert km to miles when the user asks per mile. If the connection expired, tell the user to reconnect from a computer. Remote server at https://api.mcp.ai/p_uber_driver.
---

# MCP for Uber drivers — REST API skill

Você tem acesso à **MCP for Uber drivers** REST API na MCP.AI.

> Pergunte ao Claude, ao ChatGPT, ao Cursor ou ao seu agente sobre os seus ganhos de motorista Uber: a semana por dia e por tipo, ganho por km e por hora, o detalhe de cada viagem, gorjetas, promoções e metas, e o total do mês para o carnê-leão. Você conecta a sua própria conta de motorista pelo computador (Chrome, Edge ou Brave com a extensão mcp.ai Connector); a mcp.ai nunca vê a sua senha. Só leitura: nada muda na sua conta e nenhum dinheiro é movimentado. Beta. Hospedado: uma URL, nada para instalar.

## Base URL

```
https://api.mcp.ai/api/uber_driver
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/uber_driver/activities/list \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"inicio":"...","fim":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/uber_driver/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (4)

#### `uber_driver_activities_list`

Lista as atividades de ganho do motorista num período (até 92 dias): viagens, entregas, metas e ajustes/incentivos, com valor, data e hora (ISO, UTC) e status. _(POST /api/uber_driver/activities/list)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `inicio` | string | Sim | Primeiro dia do período (AAAA-MM-DD). |
| `fim` | string | Sim | Último dia do período, incluído (AAAA-MM-DD). |
| `cursor` | string | Não | proximo_cursor da chamada anterior, para a página seguinte. |
| `paginas` | integer | Não | Quantas páginas ler nesta chamada (1 a 5, padrão 1). Cada página é uma consulta à Uber. |
| `tipos` | string[] | Não | Filtra por tipo: TRIP = viagem, CT = entrega, QUEST = meta, MISC = ajuste/incentivo pago. (TRIP, CT, QUEST, MISC) |

#### `uber_driver_earnings_week`

Resumo dos ganhos de uma semana (segunda a domingo): total, número de viagens, ganho médio por viagem, totais por dia e por tipo, e metas da semana. _(POST /api/uber_driver/earnings/week)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `semana` | string | Não | Qualquer dia da semana desejada (AAAA-MM-DD). Padrão: a semana atual. |
| `fuso_horario` | string | Não | Fuso para agrupar por dia (IANA). Padrão America/Sao_Paulo. |
| `detalhar_viagens` | boolean | Não | Ler o detalhe das viagens para km, horas e gorjetas. Mais lento: cerca de 3 s por viagem. |
| `max_detalhes` | integer | Não | Quantas viagens detalhar (1 a 20, padrão 10). |

#### `uber_driver_incentive_get`

Detalhe de metas ou promoções da Uber ligadas a atividades (até 10 por chamada): valor, descrição, progresso e viagens feitas/exigidas. _(POST /api/uber_driver/incentive/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `incentivos` | object[] | Sim | Os objetos `incentivo` das atividades. |

#### `uber_driver_trip_get`

Detalhe de uma ou mais viagens (até 20 por chamada): duração, distância em km, endereços de embarque e desembarque, tipo de veículo, se teve preço dinâmico e a composição do ganho (tarifa, gorjeta, pr _(POST /api/uber_driver/trip/get)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `trip_ids` | string[] | Sim | Ids das viagens (campo `id` das atividades TRIP/CT). |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_uber_driver` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

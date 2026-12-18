# Ferramentas

MCP for Uber drivers expõe 4 ferramentas (todas somente leitura).

### 1. `uber_driver_activities_list`
**Input**: `inicio`, `fim`, `cursor` (opcional), `paginas` (opcional), `tipos` (opcional)

Lista as atividades de ganho do motorista num período (até 92 dias): viagens, entregas, metas e ajustes/incentivos, com valor, data e hora (ISO, UTC) e status.

### 2. `uber_driver_trip_get`
**Input**: `trip_ids`

Detalhe de uma ou mais viagens (até 20 por chamada): duração, distância em km, endereços de embarque e desembarque, tipo de veículo, se teve preço dinâmico e a composição do ganho (tarifa, gorjeta, promoções, taxas).

### 3. `uber_driver_incentive_get`
**Input**: `incentivos`

Detalhe de metas ou promoções da Uber ligadas a atividades (até 10 por chamada): valor, descrição, progresso e viagens feitas/exigidas.

### 4. `uber_driver_earnings_week`
**Input**: `semana` (opcional), `fuso_horario` (opcional), `detalhar_viagens` (opcional), `max_detalhes` (opcional)

Resumo dos ganhos de uma semana (segunda a domingo): total, número de viagens, ganho médio por viagem, totais por dia e por tipo, e metas da semana.

## Prompts de exemplo

```
Quanto eu ganhei essa semana na Uber por km e por hora?
Qual dia e qual horário da semana passada rendeu mais na Uber?
Quanto foi gorjeta e quanto foi promoção neste mês na Uber?
Me dá o total que ganhei na Uber no mês passado para eu lançar no carnê-leão.
Compara essa semana com a passada na Uber: ganhos, viagens e ganho por viagem.
```

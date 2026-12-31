# Observabilidade

O sistema precisa responder "o que aconteceu com esta requisição?" sem publicar código novo.

Com IA, funcionalidades chegam mais rápido e em maior volume, e a revisão humana não cresce junto. O monitoramento é o que mostra cedo o que passou.

| Sinal | Responde |
| --- | --- |
| **Métrica** | há um problema? desde quando? de que tamanho? |
| **Rastreamento** | em que parte do caminho? |
| **Log** | o que exatamente aconteceu? |

## Log

- Estruturado, em JSON, na saída padrão.
- Todo registro tem horário UTC, nível, mensagem fixa, serviço, versão e `traceId`.
- Dados em campos, não dentro da frase: `{"msg":"pedido cancelado","pedidoId":"…"}`.
- O `traceId` atravessa HTTP, fila e chamada externa e volta na resposta de erro.

| Nível | Uso |
| --- | --- |
| `error` | alguém precisa agir |
| `warn` | anormal, mas o sistema se recuperou |
| `info` | fato de negócio e ciclo de vida |
| `debug` | desligado em produção |

Não registre o mesmo erro em cada camada. Registre onde ele é tratado. O que nunca entra: [segurança](seguranca.md).

## Métricas

Para cada serviço: volume, erros, tempo de resposta (p50, p95, p99) e uso de recursos. Para cada fila: tamanho, idade do item mais antigo, falhas. Mais uma ou duas métricas do negócio.

Não use id de pessoa como rótulo de métrica: o custo explode.

## Objetivos (SLO)

Defina o que é "bom o suficiente", do ponto de vista da pessoa, para um período:

> 99,5% das compras respondem sem erro, em até 2 s, em 30 dias.

O que sobra (0,5%) é o **orçamento de erro**. Com folga, publique mais. Esgotado, a prioridade passa a ser estabilidade. Comece com um ou dois objetivos. 100% não é objetivo: custa caro e a pessoa não percebe a diferença.

## Rastreamento

OpenTelemetry quando houver mais de um processo ou integração importante.

## Saúde

- **Vivo:** o processo responde. Não consulta dependências, para não reiniciar tudo quando o banco cai.
- **Pronto:** consegue atender. Consulta o essencial.

## Alertas

Alerte pelo que a pessoa sente: erro, lentidão, fila parada. Cada alerta diz o que fazer. Alerta ignorado é removido ou corrigido. Orçamento na nuvem tem alerta e, quando existir, limite que corta o gasto: alerta sozinho não interrompe a cobrança.

## Depois de publicar

Compare com a versão anterior: erros, tempo de resposta e a métrica do negócio. Queda brusca de uma ação comum (nenhuma venda em uma hora) é alerta tão importante quanto erro. Critério de volta: [deploy seguro](deploy-seguro.md#3-volta-rollback).

## Incidente

Avaliar o impacto → conter (voltar a versão, desligar a função) → comunicar → corrigir a causa → registrar. O registro traz linha do tempo, causa, o que demorou a ser visto e ações com responsável, sem procurar culpado.

## Verificar

- [ ] Provoquei um erro e o encontrei pelo `traceId`
- [ ] Um alerta de teste chegou a alguém
- [ ] Os logs não têm segredo nem dado pessoal
- [ ] O painel mostra a versão no ar

## Proporção

Script: log. Aplicação pequena: log, captura de erros e verificação de disponibilidade. Vários serviços: o guia inteiro.

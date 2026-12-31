# Redes e resiliência

A rede atrasa, perde, repete e cai. Uma chamada externa tem **três** resultados: deu certo, deu errado e **não sei**. O terceiro causa a cobrança em dobro.

## O "não sei"

```text
Seu sistema  ──cobrar R$ 100──▶  Gateway cobra
Seu sistema  ◀──── ✗ resposta perdida
Tempo esgotado. Cobrou ou não?
```

Repetir sem cuidado cobra de novo. Desistir perde a venda. A saída:

1. Grave a intenção com estado `pendente` e uma chave de idempotência.
2. Chame com a chave.
3. Sem resposta: mantenha `pendente`. Não marque como falha.
4. Consulte o estado no fornecedor ou repita com a **mesma chave**.
5. Uma rotina de conciliação resolve os pendentes antigos.

## Tempo limite

- Toda chamada tem: conexão e resposta. Confira o padrão da biblioteca, porque muitas esperam para sempre.
- Use o que a pessoa aceita esperar e o tempo real do serviço (p99 com folga).
- O limite de quem chama é maior que o de quem é chamado, somadas as repetições.
- Chamada externa nunca fica dentro de transação do banco.

## Repetição

| Resultado | Repetir? |
| --- | --- |
| falha de conexão, 502, 503, 504 | sim, se a operação for idempotente |
| 429 | sim, respeitando `Retry-After` |
| tempo esgotado | só se for idempotente |
| 400, 401, 403, 404, 422 | não: o resultado será o mesmo |

- Poucas tentativas, com espera crescente **e parte aleatória**. Sem isso, todos voltam juntos e derrubam o serviço de novo.
- Repita em **uma** camada só. Três camadas com três tentativas viram 27 chamadas.
- `GET`, `PUT` e `DELETE` devem ser idempotentes por definição. `POST` precisa de chave.

## Conter a falha

- **Circuit breaker:** depois de várias falhas, para de chamar por um tempo e testa a volta aos poucos.
- **Bulkhead:** limite próprio de conexões por serviço, para um lento não consumir tudo.
- **Alternativa:** último valor conhecido com a data, função desligada, pedido aceito para depois. Nunca inventar sucesso.
- **Contrapressão:** fila cheia recusa com 429 ou 503, em vez de aceitar até cair.

Pagamento, permissão e estoque não têm alternativa "otimista": na dúvida, não conclua.

## Protocolos, o essencial

- **DNS** tem cache: troca de endereço não é imediata.
- **TLS** com certificado verificado sempre. Desligar a verificação para "funcionar" é falha de segurança. Renovação automática com alerta.
- **HTTP:** reaproveite conexões. Configure o proxy para o IP real e confie só no seu proxy.
- **WebSocket e SSE** caem: reconexão com espera e recuperação do que foi perdido.
- **Celular:** sem conexão é estado normal. Guarde o que a pessoa digitou.

## Receber webhooks

Assinatura no corpo bruto → grava o evento com id único → responde rápido → processa depois. Regras em [API](api.md#segurança).

## Testar

Com um falso do serviço que saiba: demorar, cair no meio, responder 500, responder 429, **executar e não responder**, responder lixo. O penúltimo encontra a cobrança em dobro.

## Verificar

- [ ] Toda chamada externa tem tempo limite
- [ ] Repetição só em operação idempotente, em uma camada
- [ ] O estado "não sei" existe e tem conciliação
- [ ] Está escrito o que a pessoa vê se cada serviço cair
- [ ] As falhas foram testadas

Relacionados: [concorrência](concorrencia.md), [system design](system-design.md), [observabilidade](observabilidade.md).

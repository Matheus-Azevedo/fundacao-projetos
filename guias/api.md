# API

Padrão: **REST com JSON, descrito em OpenAPI**. Exemplo em [modelos/openapi.yaml](../modelos/openapi.yaml).

## Rotas

- Recurso no plural, em kebab-case, com versão: `/api/v1/pedidos/{id}`. O idioma dos recursos é um só e fica nas convenções do projeto.
- Ação de negócio que não é CRUD vira sub-recurso: `POST /api/v1/pedidos/{id}/cancelamento`.
- No máximo um nível de aninhamento.
- JSON em camelCase. Identificador exposto não sequencial, de preferência UUIDv7.

| Método | Uso | Resposta |
| --- | --- | --- |
| `GET` | ler, sem efeito | 200 |
| `POST` | criar ou executar ação | 201 com `Location`, 200, ou 202 se for processado depois |
| `PUT` | substituir inteiro | 200 ou 204 |
| `PATCH` | alterar parte | 200 |
| `DELETE` | remover | 204 |

## Erros

O status HTTP diz a verdade. Erro nunca volta como 200.

| Status | Quando |
| --- | --- |
| 400 | formato inválido |
| 401 | sem autenticação válida |
| 403 | autenticado, sem permissão para a ação |
| 404 | não existe, ou é de outra pessoa e isso não deve ser revelado |
| 409 | conflito com o estado atual |
| 422 | formato certo, regra de negócio recusou |
| 429 | limite excedido, com `Retry-After` |
| 500 / 503 | defeito / indisponível |

Corpo em Problem Details ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)), tipo `application/problem+json`:

```json
{
  "type": "https://exemplo.dev/problemas/pedido-ja-enviado",
  "title": "Pedido já enviado",
  "status": 422,
  "detail": "O pedido saiu para entrega e não pode mais ser cancelado.",
  "instance": "/api/v1/pedidos/0197c1a0/cancelamento",
  "code": "PEDIDO_JA_ENVIADO",
  "traceId": "4bf92f3577b34da6"
}
```

`code`, `traceId` e `errors` (lista por campo) são extensões nossas. O `code` é estável e a tela decide por ele, nunca pelo texto. Sem stack trace, SQL ou nome interno.

## Listas

- Limite padrão e máximo sempre.
- Cursor em lista grande ou que muda muito. Página em tela administrativa pequena.
- Ordenação estável, com desempate por id.
- Filtro e ordenação só por campos permitidos.

```json
{ "data": [], "page": { "nextCursor": "…", "hasMore": true } }
```

Recurso único volta direto, sem envelope.

## Repetição segura

`POST` com efeito que não pode duplicar aceita `Idempotency-Key`:

- a chave é gerada pelo cliente, uma por operação, e reaproveitada na nova tentativa;
- o banco garante com chave única por conta e operação, na mesma transação do efeito;
- mesma chave e mesmo corpo: devolve a resposta original;
- chave ausente em rota que a exige: 400;
- mesma chave com outro corpo: 422;
- a primeira ainda em andamento: 409.

O cabeçalho ainda é um [rascunho do IETF](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/); confira antes de publicar uma API para terceiros.

Edição concorrente: `ETag` com `If-Match`, ou campo de versão. Versão antiga recebe 412 ou 409.

## Dados

- Data e hora em ISO 8601 com fuso, em UTC. Data pura (`2026-12-31`) para aniversário e vencimento.
- Dinheiro em centavos inteiros ou texto decimal, com moeda. Nunca float.
- A resposta tem formato próprio. A entidade do banco não sai direto.
- Campo desconhecido na escrita é recusado, para não aceitar `role` ou `ownerId`.

## Segurança

- Rota fechada por padrão. Rota pública fica em lista, com motivo.
- Permissão conferida por ação **e por registro**.
- Limite de requisições e de tamanho do corpo. Mais rígido em login e recuperação de senha.
- CORS com origens nomeadas.
- Webhook: assinatura conferida no corpo bruto antes de tudo, id do evento gravado com chave única, resposta rápida e trabalho pesado depois. Não confie na ordem de chegada.

Detalhes em [segurança](seguranca.md).

## Evolução

Campo opcional novo não muda a versão. Remover, renomear, mudar tipo ou tornar obrigatório cria a `v2`. A antiga ganha data de fim, avisada, e só sai depois de medir o uso.

## Outros estilos

Com ADR: **GraphQL** se vários clientes pedem recortes muito diferentes; **gRPC** entre serviços internos de alto volume; **SSE** se só o servidor envia; **WebSocket** se os dois lados enviam; **202 com consulta de andamento** para trabalho demorado.

## Verificar

- Cada rota tem teste com servidor e banco reais: sucesso, inválido, sem login, registro de outra pessoa.
- A CI valida o OpenAPI e compara as respostas reais com ele.
- O cliente usa tipos gerados do OpenAPI, não escritos à mão.

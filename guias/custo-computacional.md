# Custo computacional

Código gerado por IA costuma funcionar com 10 registros e travar com 100 mil. Esta é a triagem.

## Big O na prática

Ordem de grandeza das operações conforme `n` cresce:

| Custo | n = 100 | n = 100.000 | Exemplo |
| --- | --- | --- | --- |
| O(1) | 1 | 1 | buscar em mapa por chave |
| O(log n) | 7 | 17 | índice do banco, busca binária |
| O(n) | 100 | 100 mil | percorrer uma lista |
| O(n log n) | 700 | 1,7 milhão | ordenar |
| O(n²) | 10 mil | 10 bilhões | laço dentro de laço |
| O(2ⁿ) | inviável | inviável | testar todas as combinações |

Conte também a **memória**: carregar a tabela inteira é O(n) de memória e derruba o processo.

## O caso mais comum

```ts
// O(n × m): para cada pedido, percorre todos os clientes
for (const order of orders) {
  order.customer = customers.find((c) => c.id === order.customerId);
}

// O(n + m): monta o mapa uma vez
const byId = new Map(customers.map((c) => [c.id, c]));
for (const order of orders) {
  order.customer = byId.get(order.customerId);
}
```

Laços escondidos: `find`, `filter`, `includes` e `indexOf` dentro de laço; espalhar objeto ou lista a cada volta de um `reduce`; concatenar texto em laço; expressão regular com repetição aninhada em texto externo.

## O laço que mais custa

Uma ida ao banco ou à rede custa milhares de vezes mais que uma operação em memória. Laço com consulta (N+1) é a primeira coisa a procurar. Troque por junção, `IN` ou operação em lote.

Chamadas externas em paralelo precisam de limite: 10 mil ao mesmo tempo derrubam o outro lado ou o seu processo.

## Escolher a estrutura

| Preciso de | Estrutura |
| --- | --- |
| buscar por chave | mapa |
| saber se existe, remover repetidos | conjunto |
| ordem de chegada | fila; não remova do início de um vetor grande |
| desfazer, o último primeiro | pilha |
| sempre o menor ou o mais urgente | heap, fila de prioridade |
| faixa de valores em ordem | árvore ordenada, índice do banco |
| relações e caminhos | grafo: lista de adjacência |
| volume maior que a memória | processamento em partes ou stream |

## Triagem do código da IA

1. Qual é o `n` real hoje e em dois anos?
2. Há laço dentro de laço, ainda que escondido em função?
3. Há banco ou rede dentro de laço?
4. Carrega tudo para depois filtrar?
5. Tem limite de quantidade, tamanho e tempo?
6. Recalcula o que poderia calcular uma vez?

Dado que vem de pessoa externa sem limite, com custo quadrático, é também falha de segurança: derruba o serviço.

## Medir antes de otimizar

- Meça com volume realista, use um perfilador e corrija o maior gargalo.
- O(n²) com `n` sempre menor que 50 está bom. Clareza vale mais.
- Otimização que piora a leitura leva comentário com o número antes e depois.

## Verificar

- [ ] O volume esperado está escrito
- [ ] Nenhuma consulta ou chamada externa dentro de laço
- [ ] Toda lista tem limite
- [ ] Trecho crítico testado com volume parecido com o de produção

Consultas e índices: [banco de dados](banco-de-dados.md).

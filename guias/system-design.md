# System design

Como as peças se organizam para o sistema continuar de pé, crescer e poder ser alterado. A organização **do código** está em [arquitetura](arquitetura.md).

## Três metas

| Meta | Significa | Pergunta |
| --- | --- | --- |
| **Confiabilidade** | funciona mesmo quando uma peça falha | O que acontece se isto cair agora? |
| **Escalabilidade** | aguenta crescer em pessoas, dados e picos | O que satura primeiro com 10 vezes mais? |
| **Manutenibilidade** | dá para mudar sem medo | Alguém novo consegue alterar e publicar em um dia? |

Elas competem. Mais máquinas aumentam a capacidade e também os pontos de falha e o trabalho de operar. Declare qual pesa mais no projeto e o que está sendo cedido.

## Começar simples

```mermaid
flowchart LR
  app[Aplicativo] --> srv[Servidor] --> db[(Banco)]
```

Isso atende a maioria dos projetos por muito tempo. Peça nova só entra quando um sintoma **medido** aparece.

| Sintoma medido | Primeiro tente | Depois |
| --- | --- | --- |
| Consulta lenta | índice e consulta melhor | cache, réplica |
| Mesma leitura cara repetida | reduzir a leitura | **cache** |
| Busca por texto ruim | busca textual do próprio PostgreSQL | **buscador** |
| Requisição presa em trabalho pesado | otimizar o trabalho | **fila** e worker |
| Servidor saturado | corrigir o gargalo, máquina maior | mais instâncias |
| Banco saturado de leitura | índice, cache | réplica de leitura |
| Banco saturado de escrita | lotes, menos índices, máquina maior | particionamento |

## Conta rápida

Antes de desenhar, estime:

- requisições por segundo = pessoas ativas por dia × ações ÷ 86.400; o pico costuma ser várias vezes a média;
- armazenamento = registros por dia × tamanho × tempo de guarda;
- proporção entre leitura e escrita;
- custo mensal hoje e com 10 vezes mais uso.

Exemplo: 10.000 pessoas por dia × 20 ações ÷ 86.400 ≈ 2,3 por segundo. Com pico de 10 vezes, cerca de 23. Um servidor comum atende. Não é caso para microsserviços.

## Cache

Troca atualidade por velocidade. Antes de usar, responda:

- Por quanto tempo o dado pode estar desatualizado?
- Quem apaga o cache quando o dado muda?
- O que acontece se o cache cair? O sistema fica lento, não errado.

Regras:

- Padrão: ler do cache; se não houver, ler do banco e guardar com prazo (**cache-aside**).
- Todo item tem prazo de validade, com pequena variação aleatória para não vencerem juntos.
- Quando um item muito acessado vence, só um processo o recalcula.
- A chave inclui tudo o que muda a resposta: conta, idioma, versão. Esquecer a conta vaza dado.
- Cache nunca é a fonte da verdade nem garante invariante.
- Meça a taxa de acerto. Se for baixa, remova.

Antes do cache no servidor, use o que já existe: cache HTTP, `ETag` e CDN para arquivos estáticos.

## Fila

Para o que pode esperar: e-mail, relatório, imagem, integração. A resposta volta na hora (202) e a pessoa acompanha o andamento.

- A entrega é "pelo menos uma vez": o consumidor precisa ser [idempotente](concorrencia.md#idempotência).
- Repetição limitada, com espera crescente. Depois, fila de falhas com alerta.
- A mensagem leva id e versão, não o objeto inteiro.
- Não conte com a ordem, a menos que a ferramenta garanta por chave.
- Limite a concorrência para não derrubar o banco.
- Meça a idade do item mais antigo, não só a quantidade.

Volume baixo cabe em uma tabela no PostgreSQL com `FOR UPDATE SKIP LOCKED`, sem ferramenta nova.

## Buscador

Só quando a busca textual do banco não basta: tolerância a erro, relevância, filtros combinados em volume alto. Ele é uma **cópia**: atualize por evento, aceite atraso e saiba reconstruir do zero. Permissão continua valendo na busca.

## Tudo quebra

O objetivo não é impedir toda falha. É **cair pequeno e levantar rápido**.

| Origem | Exemplo | Defesa |
| --- | --- | --- |
| Física | disco, energia, rede | cópia de segurança, réplica, mais de uma zona quando o requisito pedir |
| Software | bug raro que se espalha em cadeia | limites, isolamento, circuit breaker, reinício automático |
| Humana | comando errado em produção | menor privilégio, script revisado, ensaio, confirmação, volta rápida |

Para cada peça do desenho, escreva o que a pessoa vê quando ela cai. Prefira perder uma função (recomendações) a perder o sistema (compra). Detalhes em [redes e resiliência](redes-e-resiliencia.md).

## Crescer

**Vertical:** máquina maior. Simples, com limite físico e parada na troca. Comece por aqui.
**Horizontal:** várias máquinas. Exige que o servidor não guarde estado próprio.

Para ter mais de uma instância:

- sessão, arquivo e trava ficam fora do processo;
- tarefa agendada roda em uma só por vez;
- migration não roda em todas ao iniciar;
- encerramento termina o que está em andamento.

| Peça | Resolve | Cuidado |
| --- | --- | --- |
| **Balanceador** | distribui requisições e tira a instância ruim | verificação de saúde correta |
| **Réplica de leitura** | alivia consultas | atraso: depois de gravar, leia do principal |
| **Particionar tabela** | tabela enorme no mesmo banco | a consulta precisa usar a chave de partição |
| **Sharding** | escrita além de um banco | chave difícil de mudar; junção e transação entre partes ficam caras. Último recurso |
| **CDN** | conteúdo estático perto da pessoa | nome de arquivo com versão |

Coordenar custa. Trava distribuída, eleição de líder e consenso são difíceis: use o do banco ou de serviço gerenciado, nunca um próprio.

## Consistência

Com dados em mais de um lugar, decida por operação:

- **Forte:** todos veem o último valor. Pagamento, estoque, permissão.
- **Eventual:** converge em instantes. Contador, busca, recomendação.

Durante uma falha de rede entre as partes, o sistema recusa a operação ou aceita com risco de divergência. Escolha antes e escreva no ADR.

## Verificar

- [ ] As três metas têm prioridade declarada
- [ ] Há conta de volume e de custo
- [ ] Cada peça além de servidor e banco tem um sintoma medido
- [ ] Cada peça tem comportamento de falha escrito
- [ ] Nada guarda estado no processo, se houver mais de uma instância

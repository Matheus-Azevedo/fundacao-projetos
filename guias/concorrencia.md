# Concorrência e idempotência

Duas perguntas para toda escrita: **e se acontecer ao mesmo tempo?** **E se acontecer de novo?**

## O problema

```text
Pessoa A lê: 1 ingresso       Pessoa B lê: 1 ingresso
Pessoa A decide: posso        Pessoa B decide: posso
Pessoa A grava                Pessoa B grava       →  2 vendas, 1 ingresso
```

Toda sequência **ler → decidir → gravar** tem essa janela: estoque, saldo, cupom, vaga, convite, contador, "criar se não existe".

`async/await` **não protege**. Ele organiza a espera, e cada `await` é um ponto em que outra requisição pode entrar. Trava em memória também não resolve com mais de uma instância.

## Resolver no banco

Nesta ordem de preferência:

### 1. Restrição única

```sql
ALTER TABLE vendas ADD CONSTRAINT vendas_ingresso_unico UNIQUE (ingresso_id);
```

A segunda gravação falha. O código trata esse erro como conflito (409), não como defeito.

### 2. Operação atômica

```sql
UPDATE lotes SET disponivel = disponivel - 1
WHERE id = $1 AND disponivel > 0;
```

Confira as linhas afetadas. Zero significa esgotado.

### 3. Versão na linha (otimista)

```sql
UPDATE documentos SET texto = $1, versao = versao + 1
WHERE id = $2 AND versao = $3;
```

Zero linhas: alguém alterou antes. Bom para edição por pessoas, em que conflito é raro.

### 4. Trava na linha (pessimista)

```sql
BEGIN;
SELECT saldo FROM contas WHERE id = $1 FOR UPDATE;
-- decide e grava
COMMIT;
```

Para regra complexa e disputa frequente. Trave **sempre na mesma ordem**, por exemplo pelo menor id, para evitar deadlock. Transação curta, sem chamada externa dentro.

### 5. Isolamento serializável

Quando a regra depende de um conjunto de linhas ("pelo menos um médico de plantão"). O banco pode abortar a transação, e o código precisa repeti-la inteira.

Redis, fila ou trava distribuída só depois de explicar por que o banco não basta. Trava com prazo pode vencer no meio do trabalho.

## ACID

| Letra | Garante | Atenção |
| --- | --- | --- |
| **Atomicidade** | tudo ou nada | só dentro da mesma transação e do mesmo banco |
| **Consistência** | as regras declaradas continuam valendo | só as que você **declarou** como restrição ou programou |
| **Isolamento** | transações simultâneas não se atropelam | **depende do nível** |
| **Durabilidade** | confirmado não se perde | depende de disco, réplica e cópia |

"Está em transação" não basta. No PostgreSQL, o nível padrão é `READ COMMITTED`: duas transações ainda podem ler o mesmo valor e decidir errado. Por isso as técnicas acima.

## Idempotência

Rede falha, pessoa clica duas vezes, fila reentrega, webhook repete. O efeito deve acontecer uma vez só.

"Exatamente uma vez" na entrega não existe na prática. O que funciona é **entrega repetida com efeito único**:

```sql
BEGIN;
INSERT INTO eventos_processados (origem, evento_id) VALUES ($1, $2)
ON CONFLICT DO NOTHING;
-- zero linhas inseridas: já foi tratado, encerre com sucesso
-- uma linha: aplique o efeito aqui, na mesma transação
COMMIT;
```

- O registro e o efeito ficam na **mesma transação**. Separados, uma queda no meio perde ou duplica.
- A chave representa a **operação do negócio** e é reaproveitada na nova tentativa. Gerar uma por tentativa não protege.
- Não use dado pessoal como chave.
- Guarde pelo tempo em que a repetição ainda é possível. Cache que expira em minutos não basta para webhook que volta horas depois.
- Efeito fora do banco (e-mail, cobrança): envie a mesma chave ao fornecedor, se ele aceitar. Se não, registre antes e confira o estado antes de repetir.
- Status que chega fora de ordem é validado pela transição permitida, não pela ordem de chegada.

O contrato HTTP está em [API](api.md#repetição-segura).

## No servidor e na tela

- Estado compartilhado em memória é evitado ou protegido.
- Tarefa agendada com duas instâncias: trava consultiva do banco ou agendador único.
- Na tela, desabilitar o botão é conforto. Resposta antiga que chega depois da nova é descartada.

## Testar

Dispare de verdade ao mesmo tempo, com o banco real:

```ts
const results = await Promise.allSettled([buy(ticketId, ana), buy(ticketId, bia)]);

expect(results.filter((r) => r.status === 'fulfilled')).toHaveLength(1);
expect(await countSales(ticketId)).toBe(1);
```

- Rode com mais de duas e repita algumas vezes: corrida pode passar por sorte.
- Confira se o teste **falha** quando a proteção é retirada.
- Teste também o mesmo evento duas vezes, em sequência e em paralelo.

## Verificar

- [ ] Toda sequência ler-decidir-gravar foi listada
- [ ] Cada uma tem proteção no banco
- [ ] Travas seguem uma ordem única
- [ ] Efeitos repetíveis têm chave única permanente
- [ ] Há teste simultâneo para cada recurso disputado

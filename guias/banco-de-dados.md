# Banco de dados

Padrão: **PostgreSQL**. SQLite para aplicação local de uma pessoa. Outros tipos: [escolher o armazenamento](escolha-de-armazenamento.md).

## Modelar

- O banco defende a regra: `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`. A validação do código pode ser contornada. A restrição, não.
- Dinheiro em `numeric` ou centavos inteiros. Instante em `timestamptz`, em UTC.
- Chave técnica própria. CPF e e-mail são dados com `UNIQUE`, não chave primária.
- Normalize primeiro. Duplique só com medida e com dono definido para a atualização.
- `created_at` e `updated_at` em toda tabela de negócio. Exclusão lógica só com motivo, e lembrada em todo `UNIQUE` e consulta.
- JSON para dado realmente variável, não para fugir da modelagem.

## Transação

- Mudança em mais de um registro que precisa ser inteira usa uma transação. Exemplo: criar o pedido, baixar o estoque e registrar o pagamento.
- Chamada externa fica **fora** dela. Se as duas coisas precisam acontecer, use outbox.
- Transação curta: não espere pessoa nem rede com ela aberta.
- Transação sozinha não impede disputa. Restrição única, operação atômica e travas estão em [concorrência](concorrencia.md).

## Índices

Funcionam como o índice no fim de um livro: vão direto à página, sem ler tudo. Em troca, ocupam espaço e deixam cada gravação mais lenta. Crie para uma consulta que existe e pesa.

| Situação | Índice |
| --- | --- |
| chave estrangeira usada em busca ou junção | o PostgreSQL **não** cria sozinho |
| filtro por igualdade e depois faixa ou ordem | composto, com a igualdade primeiro: `(cliente_id, criado_em)` |
| só uma parte das linhas interessa | parcial: `WHERE status = 'aberto'` |
| busca sem diferenciar maiúsculas | sobre a expressão `lower(email)` |
| texto, JSON, listas | GIN |

- Composto `(a, b)` serve para buscar por `a` ou por `a` e `b`. Para `b` sozinho, em geral não.
- Coluna com poucos valores diferentes raramente ajuda sozinha.
- Remova índice sem uso, depois de conferir as estatísticas por tempo suficiente.

## Consultas

```sql
-- não usa o índice comum em criado_em
WHERE date(criado_em) = '2026-12-31'

-- usa (informe o fuso do negócio)
WHERE criado_em >= '2026-12-31T00:00:00-03:00'
  AND criado_em <  '2027-01-01T00:00:00-03:00'
```

- `EXISTS` para saber se existe, em vez de `COUNT`.
- Sem consulta dentro de laço. Sem lista sem limite. Só as colunas necessárias.
- Cursor no lugar de `OFFSET` alto: `WHERE (criado_em, id) < ($1, $2) ORDER BY criado_em DESC, id DESC LIMIT 20`.
- Meça com `EXPLAIN (ANALYZE, BUFFERS)` e volume realista, antes e depois. `ANALYZE` **executa** o comando: em escrita, use dentro de uma transação desfeita.
- Defina tempo máximo de consulta e tamanho do conjunto de conexões. Mais conexões não é mais velocidade.

## Migrations

- Uma ferramenta, em ordem, versionada. Nada manual em produção.
- Aplicada é imutável. Erro se corrige com outra.
- Mudança que quebra vai em etapas: acrescentar → gravar nos dois → preencher → trocar a leitura → remover em outra entrega.
- Antes de criar restrição, conte as linhas que a violam. Não apague dado para ela passar.
- Tabela grande: índice com `CREATE INDEX CONCURRENTLY` e preenchimento em lotes.
- Toda migration tem caminho de volta ou a explicação de por que não tem.

## Acesso

- A aplicação usa um usuário sem poder de alterar o esquema. A migration usa outro.
- Banco fora da internet pública.
- Agente de IA não executa nada em produção: entrega o comando e a pessoa roda.

## Verificar

Teste de integração com o mesmo banco e a mesma versão de produção. Migrations aplicadas do zero na CI. Teste de concorrência onde houver recurso disputado. Restauração da cópia testada.

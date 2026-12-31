# Escolher o armazenamento

Na dúvida, **PostgreSQL**. Ele resolve relacional, JSON, busca textual, fila pequena e geografia. Cada banco a mais é outra cópia de segurança, outro monitoramento e dados para sincronizar.

## Tabelas ou documentos

| | Tabelas | Documentos |
| --- | --- | --- |
| Forma | cada fato em um lugar, ligado por chaves | ficha completa em um registro |
| Bom quando | os dados têm **muitas ligações** | cada ficha é **autossuficiente** e lida inteira |
| Atualizar dado compartilhado | um lugar | todas as cópias |
| Pergunta nova | fácil, com junção | difícil se a ficha não foi pensada para ela |
| Regras | restrições fortes | mais regra no código |
| Exemplo | pedidos, financeiro, permissões | catálogo variado, configuração, formulário |

Teste: "vou precisar perguntar algo que cruza os registros?" Quase sempre sim. Por isso, tabelas.

Meio-termo: tabelas com uma coluna `jsonb` para a parte realmente variável.

Banco de documentos não é "sem esquema": o esquema fica espalhado no código que lê.

## Bancos especializados

Entram quando uma consulta específica ficou lenta **depois** de índice e ajuste no principal.

| Tipo | Para quê | Antes, tente |
| --- | --- | --- |
| **Chave-valor em memória** | cache, limite de requisições, sessão | cache HTTP, tabela |
| **Busca** (índice invertido) | texto com relevância e tolerância a erro | busca textual e `pg_trgm` |
| **Séries temporais** | medições contínuas, por horário | tabela particionada por data |
| **Colunar** | somar e agrupar milhões de linhas em relatórios | visão materializada, réplica |
| **Vetorial** | semelhança de sentido, para IA | extensão `pgvector` |
| **Grafo** | caminhos longos entre relações | consulta recursiva |
| **Arquivos** (objeto) | imagem, PDF, vídeo | é o padrão: arquivo não vai para o banco |

O especializado é uma **cópia derivada**: a verdade continua no principal, atualizada por outbox ou captura de mudanças, com atraso aceito e reconstrução possível.

## Por dentro: árvore B e LSM

Ajuda a entender por que um banco é bom em uma coisa.

| | Árvore B | LSM |
| --- | --- | --- |
| Ideia | páginas organizadas, alteradas no lugar | escreve em sequência e organiza depois |
| Forte em | leitura previsível e faixas | volume alto de escrita |
| Preço | cada gravação atualiza páginas e índices | a leitura pode olhar vários arquivos; a reorganização consome disco |
| Exemplos | PostgreSQL, MySQL (InnoDB), SQLite | Cassandra, RocksDB |

**WAL** (diário de escrita antecipada): a mudança é registrada antes de ir para o lugar definitivo, e o banco se recupera de uma queda. É usado nos dois tipos e também alimenta réplicas.

Isso raramente decide um projeto pequeno. Decide quando a escrita é contínua e enorme.

## Decidir

1. Quais são as cinco consultas mais importantes?
2. Quais [invariantes](requisitos-e-invariantes.md#invariantes) o banco precisa garantir?
3. Que volume e que proporção de leitura e escrita?
4. Quanto atraso cada leitura aceita?
5. Quem opera, quanto custa e como se restaura?

Registre em ADR. Trocar de banco depois é uma das mudanças mais caras.

## Verificar

- [ ] Só há um dono da verdade para cada dado
- [ ] Cada banco extra tem uma consulta medida que o justifica
- [ ] Toda cópia derivada pode ser reconstruída
- [ ] Todos entram na cópia de segurança e no monitoramento, ou são descartáveis por decisão

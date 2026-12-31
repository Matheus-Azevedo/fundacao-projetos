# <Projeto>

<Uma ou duas frases: o que é e para quem.>

Decisões em `docs/CONVENCOES.md` e `docs/adr/`. Este arquivo não as repete.

## Antes de agir

1. Leia `docs/CONVENCOES.md` e o ADR do assunto.
2. Comportamento novo ou alterado pede uma change em `openspec/changes/`.
3. Se o pedido contradiz uma decisão registrada, aponte o conflito e pergunte.

## Comandos

| Ação | Comando |
| --- | --- |
| Instalar | `<comando>` |
| Subir | `<comando>` |
| Testar um arquivo | `<comando>` |
| Testar tudo | `<comando>` |
| Lint e tipos | `<comando>` |

## Regras deste projeto

- <Só o que um agente erraria sem ler.>
- Tela segue `docs/design/DIRECAO.md`. O que ela não responder, pergunte.
- Não invente: sem evidência, `TBD` ou pergunta.
- Mudança de comportamento vem com teste.
- Push, merge, deploy e ação em produção só com pedido.
- `testar` autoriza o teste manual. `prosseguir` autoriza commit e arquivamento.

## Se mexer em, lembre de

| Mudança | Também |
| --- | --- |
| esquema do banco | migration nova e teste do zero |
| contrato da API | OpenAPI e tipos do cliente |
| variável de ambiente | `.env.example` e validação |

## Armadilhas

- <Fato que não aparece no código.>

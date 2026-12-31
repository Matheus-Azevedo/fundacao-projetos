# Escolher a stack

Não há stack fixa. Escolha pela necessidade do projeto e registre em ADR.

## Critérios, em ordem

1. Restrição real: plataforma, cliente, hospedagem, integração.
2. Quem vai manter já conhece?
3. Suporte: versão estável ou LTS com prazo que cobre o projeto.
4. Maturidade: documentação, comunidade, histórico de segurança.
5. Custo de operar.

No máximo **uma** tecnologia nova por projeto, exceto em projeto de estudo.

## Pontos de partida

| Projeto | Sugestão |
| --- | --- |
| Site de conteúdo | gerador estático, sem servidor |
| Aplicação web com login e regras | [TypeScript](typescript.md): NestJS, PostgreSQL e [React](react.md) ou [Angular](angular.md) |
| Sistema corporativo de vida longa | [Java](java.md) com Spring Boot e PostgreSQL, ou NestJS |
| Automação, dados, ferramenta local | [Python](python.md) |
| Aplicativo de celular | PWA se bastar; nativo quando precisar do aparelho |
| Ferramenta de uma pessoa | processo local e SQLite |

**React ou Angular:** Angular quando estrutura única e padrão pronto importam mais. React quando ecossistema e flexibilidade importam mais. Na dúvida, o que a pessoa já domina.

Antes de fixar versões, confira na internet a versão estável, o fim do suporte e os avisos de segurança. Não confie na memória nem nestes arquivos.

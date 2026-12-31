# TypeScript

- Node.js em versão LTS, igual em `.nvmrc`, `engines`, contêiner e CI.
- Um gerenciador de pacotes. Lockfile no git.
- `strict` e `noUncheckedIndexedAccess` ligados. Checagem de tipos como etapa própria da CI.
- ESLint com regras de tipos, Prettier para formatação, Husky com lint-staged e commitlint.
- `.npmrc`: scripts de instalação bloqueados e idade mínima de versão, conforme a versão do npm em uso.

## Servidor (NestJS)

- Um módulo por área do negócio. Controller fino e um caso de uso por ação.
- Validação global: remove ou recusa campo desconhecido.
- Autenticação como guard global. Rota pública marcada de propósito.
- Filtro global transforma erro de domínio em Problem Details.
- `process.env` só no módulo de configuração, validado ao iniciar.
- `forwardRef` indica fronteira errada entre módulos.
- `synchronize` do ORM desligado. Só migrations.
- Tarefa em segundo plano com fila: id estável do job, repetição limitada e destino para falhas.

## Tela

Regras em [frontend](../guias/frontend.md). Escolhas em [React](react.md), [Angular](angular.md) ou [Vue](vue.md).

## Testes

Vitest ou Jest, conforme o framework. Banco real em contêiner na integração.

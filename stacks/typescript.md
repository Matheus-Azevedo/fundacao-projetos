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

- Dado do servidor em biblioteca própria para isso (TanStack Query, no React). Estado global só para o que é global.
- Pastas por funcionalidade. Componente não chama HTTP direto.
- Tipos da API gerados do OpenAPI.
- Filtro, página e aba ficam na URL.
- Código do servidor não pode ser importado pela tela. O lint impede.

## Testes

Vitest ou Jest, conforme o framework. Testing Library para componentes, Playwright para ponta a ponta, banco real em contêiner na integração.

# Angular

Regras gerais em [frontend](../guias/frontend.md) e [TypeScript](typescript.md).

Bom quando se quer estrutura única, com rotas, formulários, HTTP e testes de uma fonte só. Combina com sistema corporativo de vida longa.

## Escolhas

| Necessidade | Padrão |
| --- | --- |
| Estado local e derivado | `signal` e `computed` |
| Fluxo de eventos no tempo | RxJS |
| Estado compartilhado | serviço com signals; NgRx só se a complexidade pedir |
| Formulário | tipado; confira qual API é a estável na versão escolhida |
| Componentes complexos | Angular CDK, com a aparência do projeto |
| Testes | o executor padrão da CLI da versão, e Playwright |

## Código

- Componentes standalone, `inject()`, `input()` e `output()`.
- `@if`, `@for` com `track` por id, e `@switch`.
- `OnPush` ou sem Zone.js, conforme o padrão da versão.
- `effect` só para sincronizar com algo de fora. Valor derivado usa `computed`.
- `Observable` assinado à mão tem fim: `takeUntilDestroyed`. Prefira converter com `toSignal`.
- Rotas com carregamento sob demanda. `@defer` para parte pesada fora da primeira visão.
- Interceptor funcional para sessão e erro. Guard de rota melhora a experiência, mas não protege: quem protege é o servidor.
- Estratégia de montagem definida [por rota](https://angular.dev/guide/routing/rendering-strategies).
- `bypassSecurityTrust…` só com revisão de segurança.

## Atualizar

Uma versão maior por vez, com `ng update`, lendo as migrações. Todos os pacotes do Angular na mesma versão. Confira o fim do suporte antes de fixar.

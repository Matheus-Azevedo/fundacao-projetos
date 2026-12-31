# React

Regras gerais em [frontend](../guias/frontend.md) e [TypeScript](typescript.md).

## Ponto de partida

| Projeto | Escolha |
| --- | --- |
| Sistema com login, API separada | Vite e React Router ou TanStack Router |
| Site público com dados e busca | framework com servidor: Next.js ou React Router |
| Conteúdo com pouca interação | Astro com ilhas de React |

O [site oficial](https://react.dev/learn/creating-a-react-app) recomenda começar por um framework e aceita ferramentas como Vite. Para área logada com API própria, Vite é mais simples: um servidor a menos para operar.

## Escolhas

| Necessidade | Padrão |
| --- | --- |
| Dados do servidor | TanStack Query |
| Formulário | React Hook Form com Zod |
| Estado global | contexto; Zustand se crescer |
| Componentes | shadcn/ui sobre Base UI, [padrão da ferramenta desde julho de 2026](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default) |
| Estilo | Tailwind com as variáveis do projeto |
| Testes | Vitest, Testing Library, MSW, Playwright |

- Projeto com Radix continua com Radix. Migre só com motivo.
- Componente do shadcn/ui passa a ser código seu. **Troque as variáveis pelas da direção aprovada**: a aparência original é reconhecível em qualquer lugar.

## Código

- Efeito (`useEffect`) sincroniza com algo de fora. Não serve para calcular valor nem reagir a clique.
- Busca de dados não vai em efeito escrito à mão.
- `key` estável, vinda do dado. Nunca o índice em lista que muda.
- Para reiniciar um componente, troque a `key`.
- `memo` e `useMemo` só depois de medir, ou deixe para o React Compiler se o projeto o usar.
- Limite de erro por área da tela, com opção de tentar de novo.
- Com componentes de servidor: `"use client"` o mais perto possível da interação. Ação de servidor é rota pública e confere permissão.
- Regras de hooks do ESLint ligadas como erro.

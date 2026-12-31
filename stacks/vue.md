# Vue

Regras gerais em [frontend](../guias/frontend.md) e [TypeScript](typescript.md).

Bom quando se quer começar rápido, com HTML, lógica e estilo claros no mesmo arquivo e as peças principais mantidas pela equipe oficial.

## Ponto de partida

| Projeto | Escolha |
| --- | --- |
| Sistema com login, API separada | `create-vue`, com Vite e Vue Router |
| Site público com dados e busca | Nuxt |
| Conteúdo com pouca interação | Nuxt estático, ou Astro com ilhas de Vue |

Em 31/12/2026, as versões estáveis eram Vue 3.5 e Nuxt 4. Vue 3.6, com o Vapor Mode, era candidata, e Nuxt 5 era alfa: não use em produção antes da versão estável.

## Escolhas

| Necessidade | Padrão |
| --- | --- |
| Dados do servidor | TanStack Query para Vue; no Nuxt, `useFetch` e `useAsyncData` |
| Estado global | Pinia, só para o que é global |
| Formulário | VeeValidate com Zod; confira a compatibilidade das versões |
| Componentes | shadcn-vue sobre Reka UI, com as variáveis da direção aprovada |
| Tipos | `vue-tsc` na CI, porque o `tsc` não lê `.vue` |
| Testes | Vitest, Vue Test Utils ou Testing Library, Playwright |

Em projeto novo, não use Vuex nem Vue CLI: os dois estão [em manutenção](https://vuejs.org/guide/scaling-up/state-management.html#pinia).

## Código

- Composition API com `<script setup lang="ts">`. Um estilo por projeto.
- `defineProps` e `defineEmits` com tipos. `defineModel` para `v-model`.
- A prop não é alterada pelo filho: ele emite um evento.
- `ref` por padrão. Desestruturar um `reactive` perde a reatividade. Em store do Pinia, use `storeToRefs`.
- Prop desestruturada só é reativa a partir do Vue 3.5. Em `watch`, passe uma função: `watch(() => id, …)`.
- Valor derivado usa `computed`, sem efeito colateral. `watch` é para sincronizar com algo de fora, e a busca antiga é cancelada.
- Lógica reaproveitada vira composable (`useOrders`), não mixin. O que ele abre (evento, timer), ele fecha.
- `v-for` com `:key` estável, vinda do dado. Nunca `v-if` e `v-for` no mesmo elemento.
- `v-html` só com conteúdo sanitizado.
- Estilo com `scoped`, usando as variáveis do projeto.
- Rotas com carregamento sob demanda. Guard de rota melhora a experiência, mas não protege: quem protege é o servidor.
- `eslint-plugin-vue` com as regras recomendadas.

## Com servidor (Nuxt ou SSR próprio)

- Estado criado no topo de um módulo é compartilhado entre requisições e pode [vazar dado de uma pessoa para outra](https://vuejs.org/guide/scaling-up/ssr.html#cross-request-state-pollution). No Nuxt, use `useState` ou Pinia.
- Segredo fica no `runtimeConfig` privado. O que está em `public` vai para o navegador.
- Rota em `server/api` é pública até conferir sessão e permissão.
- `window` e `localStorage` só depois de montar.

## Projeto que já existe

- **Options API** continua suportada. Não reescreva por gosto: componente novo em Composition API, antigo só quando for alterado de verdade.
- **Vuex → Pinia:** uma store por vez, com os dois convivendo.
- **Vue 2** não recebe mais correções da equipe oficial: planeje a migração, com testes dos fluxos críticos antes.
- Terminou uma migração? Atualize os documentos na mesma mudança.

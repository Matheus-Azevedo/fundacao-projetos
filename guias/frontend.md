# Engenharia de frontend

Como construir a tela. Aparência em [design visual](design-visual.md). Uso e acesso em [interface e acessibilidade](interface-e-acessibilidade.md).

## Onde a página é montada

Decida **por rota**:

| Conteúdo | Estratégia |
| --- | --- |
| igual para todos e muda pouco: site, blog, documentação | **estático (SSG)** |
| conteúdo com pequenas partes interativas | **ilhas**: HTML pronto e JavaScript só onde precisa |
| público, muda sempre ou depende da pessoa, e precisa aparecer em buscas | **servidor (SSR)** |
| área com login, muito interativa | **navegador (SPA)** |

SSR exige servidor, cuidado com cache por pessoa e com diferença entre o HTML do servidor e o do navegador. Não use sem precisar.

## Começar pela plataforma

Antes de instalar, veja se o navegador já faz: `dialog`, `popover`, `details`, validação de formulário, `:has()`, container queries, grid, `Intl` para datas e moeda.

Confira o suporte em [Baseline](https://web.dev/baseline) no momento do uso. Recurso recente só entra se a tela continuar funcionando sem ele.

## Pastas

```text
src/
  app/            rotas, provedores, layout
  features/       uma pasta por funcionalidade: tela, componentes, dados, testes
  components/ui/  botões, campos, diálogos; não conhecem o negócio
  lib/            cliente da API, datas, moeda
  styles/         tokens e estilos globais
```

- Uma `feature` não importa o interior de outra.
- `components/ui` não importa `features`. O lint cobra.
- Comece dentro da funcionalidade. Mova para `components/ui` quando o segundo uso aparecer.

## Componentes

- Um motivo para mudar. Tela busca dados, componente mostra.
- Prefira composição a uma lista de opções booleanas.
- Variações fechadas e com tipo: `variant="danger"`, não uma classe qualquer.
- Componente complexo (menu, combobox, diálogo, calendário) parte de base acessível pronta. Foco e teclado são difíceis de acertar.
- Exemplos com todos os estados em uma página interna. Storybook quando houver várias pessoas ou projetos usando.

## Estado

| Tipo | Onde fica |
| --- | --- |
| dado do servidor | cache da biblioteca de busca |
| filtro, página, aba, busca | URL |
| campo de formulário | no formulário |
| aberto, selecionado | no componente mais próximo |
| sessão, tema | contexto global pequeno |

- Não copie dado do servidor para estado global.
- O que dá para calcular não se guarda.
- Atualização otimista só em ação simples de desfazer. Nunca em pagamento ou estoque.

## Dados da API

- Cliente e tipos gerados do OpenAPI, em um lugar só.
- Resposta 401 é tratada em um ponto. A tela decide pelo `code` do erro, conforme a [API](api.md#erros).
- Cancele a busca que ficou velha.
- Evite cascata: peça em paralelo o que não depende um do outro.

## Formulários

- Um esquema de validação para tipo e mensagem. O servidor valida de novo.
- Erro do servidor volta para o campo certo.
- Formulário longo avisa antes de perder o que foi digitado.

## Estilo

Tailwind, CSS Modules ou estilo do próprio framework: um por projeto. Todos usam as [variáveis](design-visual.md#variáveis-tokens). Layout adapta-se ao espaço do componente antes de depender do tamanho da janela.

## Desempenho

Metas em 75% das visitas: conteúdo principal (LCP) em até 2,5 s, resposta à interação (INP) em até 200 ms, mudança de layout (CLS) até 0,1.

- Limite de tamanho do JavaScript inicial, conferido na CI.
- Código dividido por rota. Biblioteca pesada só quando a tela pedir.
- Imagem no tamanho certo, em formato moderno, com dimensões declaradas. A principal carrega primeiro, as de baixo depois.
- Lista longa: paginação ou virtualização.
- Script de terceiros tem dono, motivo e custo medido.
- Meça em celular comum e rede lenta.

## Segurança

Regras em [segurança](seguranca.md). Na tela: nada de segredo no código, HTML externo sempre sanitizado, token fora do `localStorage`, esconder botão não é permissão.

## Ser encontrado

Em página pública: título e descrição próprios, um `h1`, endereço legível, imagem de compartilhamento, `sitemap.xml`, endereço canônico e `lang="pt-BR"`. Página inexistente responde 404 de verdade.

## Testes

| O quê | Como |
| --- | --- |
| cálculo, formatação, validação | unitário |
| componente e formulário | como a pessoa usa: papel, rótulo, teclado |
| fluxo crítico | ponta a ponta, com a API real |
| acessibilidade | verificação automática nos fluxos, mais teclado à mão |
| aparência | comparação de imagem só em telas estáveis |

Regras gerais em [testes](testes.md).

## Verificar

- [ ] A direção visual foi aprovada antes da primeira tela
- [ ] Estratégia de montagem registrada, por tipo de rota
- [ ] Tipos da API gerados
- [ ] Nenhuma dependência faz o que o navegador já faz bem
- [ ] Metas de desempenho medidas
- [ ] Console limpo

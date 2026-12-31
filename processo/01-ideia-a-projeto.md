# Da ideia ao projeto

Seis etapas. Cada uma termina com a aprovação da pessoa.

## 1. Entender

Pergunte só o que muda a solução, em blocos curtos. Para o resto, proponha um padrão e avise.

- Quem usa e que problema resolve? Como a pessoa resolve isso hoje?
- O que precisa existir na primeira versão? O que fica de fora?
- Guarda dado pessoal, dinheiro, saúde ou arquivo de terceiros?
- Quantas pessoas usam, de onde e em que aparelho?
- Integra com o quê? O que acontece se essa integração cair?
- Onde vai rodar e quanto pode custar por mês?
- Quem vai manter?

Procure também o motivo para **não** construir: produto pronto, planilha ou automação simples.

## 2. Escrever o produto

- `docs/01-visao-e-escopo.md`, pelo [modelo](../modelos/visao.md).
- `docs/02-requisitos.md`, pelo [modelo](../modelos/requisitos.md).

Separe o que o sistema faz, quão bem faz e o que nunca pode ser falso: [requisitos e invariantes](../guias/requisitos-e-invariantes.md). Requisito que não vira teste ainda está ambíguo.

## 3. Decidir a técnica

- Volume, custo e peças: [system design](../guias/system-design.md).
- Estrutura do código: [arquitetura](../guias/arquitetura.md).
- Onde os dados ficam: [armazenamento](../guias/escolha-de-armazenamento.md).
- Stack: [stacks](../stacks/README.md). Confira na internet a versão estável e o fim do suporte.
- Ameaças: [modelo de ameaças](../modelos/ameacas.md), proporcional ao risco.
- `docs/03-arquitetura.md` e um ADR para cada decisão cara de reverter.

Apresente uma recomendação e a principal alternativa, com o motivo.

## 4. Descobrir a aparência

Se houver tela, siga a [descoberta visual](06-descoberta-visual.md): perguntas, direções e escolha da pessoa. Sem tela, pule.

## 5. Montar a fundação do repositório

A primeira change se chama `fundacao` e não tem regra de negócio:

- estrutura de pastas, formatador, lint e tipos;
- hooks de commit e CI;
- `.env.example` e validação das variáveis ao iniciar;
- um teste de cada nível que o projeto vai usar;
- verificação de saúde e log estruturado, se houver servidor;
- `README.md` com os comandos realmente executados;
- `AGENTS.md`, `CLAUDE.md` e `docs/CONVENCOES.md`, pelos [modelos](../modelos/).

Termina quando um clone limpo instala, testa e sobe seguindo só o README.

## 6. Construir em fatias

Cada change entrega um comportamento que a pessoa consegue ver, da tela ao banco. Comece pela fatia de maior risco, não pela mais fácil. Siga o [OpenSpec](02-openspec.md).

## Estrutura do projeto

```text
AGENTS.md            regras do projeto, curto
CLAUDE.md            contém só @AGENTS.md
README.md
docs/
  01-visao-e-escopo.md
  02-requisitos.md
  03-arquitetura.md
  CONVENCOES.md
  PENDENCIAS.md
  design/            direção visual aprovada
  adr/
openspec/
  config.yaml
  specs/             comportamento em vigor
  changes/           mudanças em curso
```

Crie só o que o projeto usa. Um script pequeno pode ter apenas README, testes e AGENTS.md.

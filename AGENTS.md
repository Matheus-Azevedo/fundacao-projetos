# Fundação de projetos

Versão 1.2.0. Base para criar qualquer projeto, em qualquer stack. Este arquivo é o índice: leia-o inteiro e abra só os guias que a tarefa exige.

## Como usar

1. A pessoa traz uma ideia e o caminho desta pasta. Siga [processo/01-ideia-a-projeto.md](processo/01-ideia-a-projeto.md).
2. Não gere código antes de a pessoa aprovar visão, requisitos e arquitetura.
3. O projeto criado não depende desta pasta. Copie para ele só as regras que se aplicam e registre a versão da fundação usada.
4. Não altere esta pasta durante um projeto. Aprendizado novo vira proposta para [licoes/](licoes/README.md).

Precedência: pedido da pessoa → ADR do projeto → convenções do projeto → esta fundação. Se um pedido contradiz uma decisão registrada, aponte o conflito antes de agir.

## Regras inegociáveis

1. **Não inventar.** Sem evidência, escreva `TBD` ou pergunte. Vale para regra de negócio, caminho, API e resultado de teste.
2. **O servidor decide.** Nada que vem do cliente é prova de identidade, permissão, preço ou estado.
3. **Segredo fora do git, do bundle, do log e do chat.** Se vazou, é preciso trocar a credencial.
4. **Mudança de comportamento vem com teste.** Bug corrigido vem com teste de regressão.
5. **Invariante é garantida no banco sempre que possível**, e tem teste que tenta violá-la.
6. **Migration aplicada é imutável.** Corrija com uma nova.
7. **Biblioteca nova só com motivo escrito.**
8. **Relate o que aconteceu.** Teste que falhou ou não rodou é dito com todas as letras.
9. **Ação externa ou irreversível só com pedido:** push, merge, deploy, apagar dado, enviar mensagem.
10. **Uma regra mora em um lugar só.** Os outros arquivos apontam para ela.
11. **A aparência é da pessoa.** Não defina cor, fonte ou estilo sem a [descoberta visual](processo/06-descoberta-visual.md).

## Processo

| Momento | Arquivo |
| --- | --- |
| Projeto novo | [da ideia ao projeto](processo/01-ideia-a-projeto.md) e [checklist de início](checklists/inicio.md) |
| Antes da primeira tela | [descoberta visual](processo/06-descoberta-visual.md) |
| Funcionalidade ou mudança de comportamento | [OpenSpec](processo/02-openspec.md) |
| Commit, branch, PR | [commits e branches](processo/03-commits-e-branches.md) |
| Revisar código | [revisão](processo/04-revisao.md) |
| Bug | [investigar um bug](processo/05-investigar-bug.md) |
| Antes de dizer que terminou | [checklist de entrega](checklists/entrega.md) |

## Áreas

Um arquivo detalhado por área. Abra o que a tarefa toca, não todos.

| Área | Abra quando |
| --- | --- |
| **Planejar** | |
| [Requisitos e invariantes](guias/requisitos-e-invariantes.md) | definir o que o sistema faz e o que nunca pode acontecer |
| [System design](guias/system-design.md) | estimar volume, usar cache, fila ou busca, crescer, tolerar falhas |
| [Arquitetura de software](guias/arquitetura.md) | organizar módulos e camadas, decidir dependências |
| [Microsserviços e comunicação](guias/microsservicos.md) | pensar em separar serviços ou trocar mensagens |
| [Stacks](stacks/README.md) | escolher tecnologia: [TypeScript](stacks/typescript.md), [React](stacks/react.md), [Angular](stacks/angular.md), [Vue](stacks/vue.md), [Java](stacks/java.md), [Python](stacks/python.md) |
| **Construir** | |
| [Engenharia de software](guias/engenharia.md) | escrever, refatorar ou aceitar código de IA |
| [Design patterns](guias/design-patterns.md) | um problema de estrutura se repete |
| [Custo computacional](guias/custo-computacional.md) | há laço, lista grande ou lentidão |
| [Concorrência e idempotência](guias/concorrencia.md) | há estoque, saldo, vaga, pagamento, webhook ou fila |
| [API](guias/api.md) | criar ou mudar um contrato HTTP |
| [Redes e resiliência](guias/redes-e-resiliencia.md) | chamar qualquer serviço externo |
| [IA](guias/ia.md) | o produto chama modelo, ou ao escrever instruções para agentes |
| **Frontend** | |
| [Engenharia de frontend](guias/frontend.md) | montar rotas, componentes, estado, formulários, desempenho |
| [Design visual](guias/design-visual.md) | aplicar cor, tipografia, espaço, movimento, tema escuro |
| [Interface e acessibilidade](guias/interface-e-acessibilidade.md) | criar ou mudar tela |
| **Dados** | |
| [Escolher o armazenamento](guias/escolha-de-armazenamento.md) | decidir entre tabelas, documentos ou banco especializado |
| [Banco de dados](guias/banco-de-dados.md) | modelar, consultar, indexar, migrar |
| **Proteger e verificar** | |
| [Segurança da informação](guias/seguranca.md) | login, permissão, upload, segredo, integração; [checklist](checklists/seguranca.md) |
| [Privacidade e LGPD](guias/privacidade-lgpd.md) | há dado pessoal |
| [Testes automatizados](guias/testes.md) | escrever ou avaliar testes |
| **Operar** | |
| [CI/CD](guias/ci-cd.md) | montar pipeline, contêiner, dependências |
| [Deploy seguro](guias/deploy-seguro.md) | publicar, liberar aos poucos, voltar |
| [Observabilidade](guias/observabilidade.md) | log, métrica, alerta, incidente |

Também: [modelos](modelos/) para copiar e [lições](licoes/README.md) de projetos anteriores.

## Tamanho do processo

| Mudança | O que exige |
| --- | --- |
| Pequena: texto, estilo, bug com causa clara | teste, quando houver comportamento, e commit |
| Média: comportamento novo ou alterado | change do OpenSpec |
| Grande ou difícil de reverter: stack, dados, segurança, integração | change do OpenSpec e ADR |

Na dúvida entre dois tamanhos, escolha o menor e suba se a mudança crescer.

## Idioma

Documentos, commits e tela em português do Brasil. Identificadores de código em inglês. Termo do domínio sem boa tradução fica em português e entra no glossário do projeto.

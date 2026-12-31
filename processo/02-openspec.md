# OpenSpec

A spec descreve o comportamento. O código o realiza. Conferido na versão 2.5.0, que exige Node.js 22.20 ou superior.

## Instalar no projeto

```bash
npx @fission-ai/openspec@2.5.0 init --tools claude --scope project --language "Brazilian Portuguese"
```

Use sempre `--scope project`. Nesta versão, sem essa opção, as skills foram instaladas na pasta pessoal e passaram a valer para todos os projetos da máquina.

Depois, complete o `openspec/config.yaml` com o [modelo](../modelos/openspec-config.yaml). O `context` entra em todos os artefatos: ponha só restrições que não dá para descobrir lendo o código e aponte para `docs/`, sem copiar.

## Quando usar

Usar em comportamento novo ou alterado. Dispensar em ajuste de texto, estilo e bug que só devolve o comportamento já especificado. Refatoração sem mudança de comportamento usa `skip_specs: true` no `.openspec.yaml` da change.

## Fluxo

| Passo | Skill | Resultado |
| --- | --- | --- |
| Explorar, se houver dúvida | `/openspec-explore` | entendimento, sem código |
| Propor | `/openspec-propose` | `proposal.md`, `specs/`, `design.md`, `tasks.md` |
| Detalhar | manual | `code-spec.md`, pelo [modelo](../modelos/code-spec.md) |
| Implementar | `/openspec-apply-change` | código, testes e tarefas marcadas |
| Revisar | [revisão](04-revisao.md) | tabela de conferência, sem editar |
| Arquivar | `/openspec-archive-change` | spec em vigor atualizada |

O `design.md` é opcional em mudança simples. O `code-spec.md` é uma extensão desta fundação, não do OpenSpec: use quando a change alterar código que já existe.

## Paradas

O agente para e espera em três momentos:

1. **Depois da proposta**, para a pessoa aprovar o escopo.
2. **Depois da revisão.** A palavra `testar` autoriza o teste manual.
3. **Depois do teste.** A palavra `prosseguir` autoriza o commit e o arquivamento.

"Ok" e "certo" não valem como `testar` nem `prosseguir`. Push e PR precisam de pedido próprio.

## Escrever bem

- Nome da change em kebab-case, pelo resultado: `recuperar-senha`.
- Nome da capacidade pelo comportamento duradouro: `autenticacao`, não `tela-de-login`.
- Um comportamento por requisito, com `SHALL` e pelo menos um cenário.
- Títulos estruturais (`Requirement`, `Scenario`) e `WHEN`/`THEN` ficam em inglês. `Scenario` usa exatamente quatro `#`.
- A spec não cita classe, tabela nem biblioteca. Isso fica no `design.md`.
- Inclua cenários de erro, permissão negada e dado vazio.
- Em `MODIFIED`, copie o requisito inteiro e edite. Conteúdo parcial se perde ao arquivar.

```markdown
### Requirement: Cancelar pedido
O sistema SHALL permitir que a pessoa cancele o próprio pedido enquanto ele não foi enviado.

#### Scenario: Pedido ainda não enviado
- **WHEN** a pessoa dona do pedido solicita o cancelamento
- **THEN** o pedido fica cancelado e o estoque é devolvido

#### Scenario: Pedido de outra pessoa
- **WHEN** alguém solicita o cancelamento de um pedido que não é seu
- **THEN** o sistema responde como se o pedido não existisse
```

## Tarefas

Cada tarefa cabe em uma sessão e diz como verificar. O teste fica no mesmo grupo do código que ele cobre, nunca em um grupo final de testes.

## Se a construção divergir

Pare, atualize spec, design e tarefas e só então continue. Registre em `alteracoes.md`, dentro da change, o que mudou e por quê. Spec e código diferentes impedem o arquivamento.

## Verificar

```bash
npx @fission-ai/openspec@2.5.0 validate --all --strict --no-interactive
```

Uma change por vez, por pessoa. Change parada há semanas é dividida, retomada ou descartada.

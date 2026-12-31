# Commits e branches

## Commits

[Conventional Commits](https://www.conventionalcommits.org/pt-br/) em português:

```text
<tipo>(<escopo opcional>): <o que muda, em minúsculas, sem ponto final>

<por que mudou, quando não for óbvio>

Refs: <issue ou change>
```

| Tipo | Uso |
| --- | --- |
| `feat` | comportamento novo |
| `fix` | correção de bug |
| `refactor` | muda o código, não o comportamento |
| `perf` | melhora de desempenho |
| `test` | só testes |
| `docs` | documentação e specs |
| `build` / `ci` | dependências e build / pipeline |
| `chore` | manutenção que não cabe acima |

Quebra de contrato leva `!` e o rodapé `BREAKING CHANGE:`.

```text
feat(pedidos): permite cancelar antes do envio
fix(login): recusa sessão expirada na renovação
feat(api)!: troca o formato de erro para problem details
```

Verbo no presente: "permite", "corrige", "remove".

## Regras

- Um assunto por commit. O teste entra junto com o código que ele cobre.
- Adicione arquivos pelo nome. Não use `git add -A`.
- Leia o diff antes: segredo, arquivo gerado, código de depuração.
- Não pule hooks com `--no-verify`. Não reescreva histórico compartilhado.
- O formato é conferido por hook e pela CI, com [commitlint](../modelos/commitlint.config.mjs).

## Branches

GitHub Flow: a `main` está sempre pronta para publicar.

1. Parta da `main` atualizada.
2. Branch curta, de poucos dias: `feat/cancelar-pedido`, `fix/123-sessao-expirada`.
3. Abra o PR com o [modelo](../modelos/pull-request.md).
4. Faça merge com a CI verde e apague a branch.

Commit direto na `main` só em projeto pessoal sem CI. Se o projeto já tem outro fluxo, siga o dele.

## Versões

Versionamento semântico quando outra pessoa ou sistema consome o projeto. A tag sai da `main`.

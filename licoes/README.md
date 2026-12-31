# Lições

O que projetos anteriores ensinaram. Sem nomes, código ou falhas identificáveis.

## Formato

Uma linha por lição. Entra quando pode evitar um erro em outro projeto. Se virar regra, o guia recebe a regra e a lição aponta para ele.

| Lição | O que aconteceu | Regra |
| --- | --- | --- |
| Mock não prova contrato | mais de cem testes passaram com a tela e a API usando nomes diferentes | [testes](../guias/testes.md#mocks) |
| Dois documentos, duas regras | um arquivo pedia um formato de commit e outro proibia | uma regra em um lugar só: [AGENTS.md](../AGENTS.md) |
| Regra acumulada fica ilegível | cada decisão nova anulava, no fim do parágrafo, frases do começo | substituir, não acrescentar: [README](../README.md#manter) |
| Documento envelhece na migração | o guia dizia a versão nova no início e mandava seguir a antiga no fim | revisar documentos na mesma mudança |
| Proteção contra repetição com prazo | a trava ficava em cache e expirava ou falhava aberta | registro permanente no banco: [concorrência](../guias/concorrencia.md#idempotência) |
| Nova tentativa repetiu o envio | o job não tinha id estável e recomeçou do zero | consumidor idempotente: [patterns](../guias/design-patterns.md#entre-sistemas) |
| Evento fora de ordem | "lido" chegou antes de "entregue" e foi sobrescrito | validar a transição de estado: [arquitetura](../guias/arquitetura.md#estados) |
| Erro com status 200 | monitoramento e clientes entendiam falha como sucesso | [API](../guias/api.md#erros) |
| Passa local, falha na CI | recursos do navegador só funcionam em origem segura, e `localhost` conta como segura | [testes](../guias/testes.md#teste-instável) |
| Deadlock entre operações | duas operações travavam as mesmas tabelas em ordem diferente | ordem única de travas: [concorrência](../guias/concorrencia.md#resolver-no-banco) |
| Verificação obrigatória com filtro | o PR esperava para sempre uma etapa que não rodava | [CI/CD](../guias/ci-cd.md#pipeline) |
| Ferramenta instalou fora do projeto | o comando de início gravou arquivos na pasta pessoal | testar ferramenta nova isolada e usar escopo de projeto: [OpenSpec](../processo/02-openspec.md#instalar-no-projeto) |

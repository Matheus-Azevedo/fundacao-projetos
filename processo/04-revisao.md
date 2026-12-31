# Revisão de código

A revisão lê e relata. Não edita.

## Ordem

1. **Comportamento:** cada cenário da spec tem código e teste?
2. **Segurança:** [checklist](../checklists/seguranca.md).
3. **Dados:** invariantes, transação, [concorrência e repetição](../guias/concorrencia.md), migration.
4. **Falhas:** o que acontece se a rede, o banco ou o [serviço externo](../guias/redes-e-resiliencia.md) cair?
5. **Volume:** [custo](../guias/custo-computacional.md) com a quantidade real de dados.
6. **Testes:** falhariam se o código estivesse errado?
7. **Estrutura:** camadas respeitadas, duplicação, biblioteca nova sem motivo.
8. **Documentos:** spec, contrato e README iguais ao código.

Formatação é trabalho do formatador, não da revisão.

## Relato

| Item | Estado | Evidência |
| --- | --- | --- |
| Cenário "pedido de outra pessoa" | ✅ Completo | `arquivo:linha` e nome do teste |
| Migration reversível | ⚠️ Parcial | o que falta |
| Teste de concorrência | ❌ Incompleto | o que falta |

Para cada problema: gravidade, `arquivo:linha`, situação concreta em que falha e correção sugerida.

- **Bloqueia:** perda de dado, falha de segurança, comportamento errado.
- **Corrigir:** vai causar problema em situação plausível.
- **Sugestão:** melhora opcional.

Sem evidência no código, escreva "não verificado". Se nada foi encontrado, diga isso e não invente achados.

## Auditorias temáticas

Em projeto que já existe, faça uma por vez, só leitura, e corrija um item por vez. Ordem: testes de integração → confiança no cliente → concorrência → idempotência → responsabilidades → padrão de código.

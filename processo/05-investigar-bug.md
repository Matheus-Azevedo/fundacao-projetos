# Investigar um bug

Não corrija antes de saber a causa.

1. **Fato.** Esperado, ocorrido, ambiente, versão, desde quando e com que frequência.
2. **Reprodução.** O menor caminho que mostra o erro, de preferência um teste que falha.
3. **Caminho.** Siga da entrada até o efeito: tela → rota → caso de uso → banco ou fila → resposta.
4. **Hipóteses.** Liste, ordene pela probabilidade e tente derrubar uma por vez. Mude uma coisa de cada vez.
5. **Causa.** Explique por que acontece e por que não acontecia antes.
6. **Correção.** A menor que resolve a causa. Procure o mesmo erro em outros lugares.
7. **Regressão.** O teste falha sem a correção e passa com ela.

## Relato

- **Problema:** o que a pessoa vê.
- **Causa:** `arquivo:linha` e explicação, com o grau de certeza.
- **Solução:** o que muda e o risco.
- **Validação:** o que foi executado e o resultado.

Sem log ou dado real, não afirme o que acontece em produção. O texto do chamado descreve o sintoma, não a causa.

Bug que escapou para produção deixa uma pergunta: que teste, tipo, restrição de banco ou alerta o teria pego? Se a resposta serve para outros projetos, vai para [licoes/](../licoes/README.md).

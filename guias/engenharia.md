# Engenharia de software

## Código

- **Nome diz a intenção.** Se precisa de comentário para explicar o quê, renomeie.
- **Função faz uma coisa** e sai cedo quando a condição não serve.
- **Comentário explica o porquê:** restrição externa, decisão estranha, risco.
- **Tipos impedem o erro.** Modo estrito ligado. `any` e conversão forçada pedem motivo.
- **Estado inválido não se representa.** Prefira `status: 'sent', sentAt` a dois booleanos independentes.
- **Valide na borda** e confie no tipo depois dela.
- **Efeito colateral nas pontas**, cálculo puro no meio.
- **Abstração esconde o como.** Quem usa conhece o comportamento, não a implementação. Boa abstração tem interface pequena e muito trabalho por trás. Se quem usa precisa saber o que há dentro, ela falhou.
- **Dependa de contrato na fronteira.** Regra de negócio recebe uma interface (`PaymentGateway`), não o SDK do fornecedor. Assim dá para trocar e testar isolado.
- **Relógio, aleatoriedade e rede entram por parâmetro ou interface**, para o teste controlar.

## Princípios, com medida

| Princípio | Use assim | Exagero |
| --- | --- | --- |
| DRY | uma regra de negócio em um lugar só | juntar códigos parecidos que mudam por motivos diferentes |
| KISS | a solução mais simples que atende ao requisito | ignorar erro e segurança em nome da simplicidade |
| YAGNI | construir quando houver uso | adiar o que é caro mudar depois: identidade, permissão, auditoria |
| SOLID | uma razão para mudar; depender de interface na borda | interface com uma só implementação e sem necessidade de teste |

Duplicar duas vezes é aceitável. Na terceira, avalie extrair.

Evite a pasta `utils` genérica. Dê ao código o nome do assunto: `money`, `dates`.

## Erros

- Diferencie **erro esperado** (regra de negócio, entrada inválida) de **defeito**. O primeiro é tratado. O segundo sobe até um tratador central, que registra.
- Nunca engula exceção. Se decidiu ignorar, escreva o motivo.
- Mensagem para a pessoa: o que houve e o que fazer. Detalhe técnico vai para o log.
- Falhou no meio? O sistema fica no estado anterior, não pela metade.
- Na dúvida sobre permissão, negue.

## Configuração

- Vem de variáveis de ambiente, validadas ao iniciar. Faltou uma obrigatória, o sistema não sobe.
- Um só módulo lê o ambiente.
- `.env.example` lista todas, sem valores reais.

## Dívida técnica

Pendência que fica aberta entra em `docs/PENDENCIAS.md`, com impacto e como resolver. Resolvida, a linha sai no mesmo commit. `TODO` no código aponta para uma pendência ou issue.

## Código escrito por IA

Quem faz o commit responde por ele. Antes de aceitar:

- [ ] Entendo cada linha e consigo explicar
- [ ] Os métodos e bibliotecas citados existem nesta versão
- [ ] Reaproveita o que o projeto já tem
- [ ] Não resolve mais do que foi pedido
- [ ] Trata erro, e não o esconde com valor padrão
- [ ] Aguenta o volume real: [custo computacional](custo-computacional.md)
- [ ] Aguenta simultaneidade e repetição: [concorrência](concorrencia.md)

## Refatorar

Primeiro o teste que fixa o comportamento atual, depois a mudança, em passos pequenos. Não misture refatoração com comportamento novo no mesmo commit.

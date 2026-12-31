# Testes automatizados

O teste existe para dar segurança ao mudar. O que ele prova importa mais que a porcentagem de cobertura.

## Níveis

| Nível | Prova | Dependências |
| --- | --- | --- |
| **Unitário** | regra de domínio, cálculo, transformação, componente | nenhuma real |
| **Integração** | rota, consulta, transação, fila | servidor e banco **reais**, em contêiner |
| **Contrato** | a resposta bate com o OpenAPI | a aplicação real |
| **Ponta a ponta** | os poucos fluxos que não podem quebrar | sistema inteiro |

Em sistema com banco e API, concentre esforço na integração. Em biblioteca ou regra complexa, no unitário.

## Mocks

- Simule só o que está fora do seu controle: serviço externo, e-mail, relógio.
- Não simule o próprio banco nem a própria API no teste de integração. O mock sai da mesma suposição que pode estar errada, e a suíte passa com o contrato quebrado.
- Prefira um falso simples, com comportamento, a uma lista de chamadas esperadas.
- Fluxo crítico testado com API simulada precisa também de um teste com a API real.

## O mínimo por funcionalidade

- 1 caminho feliz;
- 2 ou mais caminhos de erro;
- os casos do domínio: sem permissão, registro de outra pessoa, estado inválido, vazio, limite;
- cada cenário `WHEN`/`THEN` da spec com um teste identificável;
- cada bug corrigido com um teste que falhava antes;
- cada [invariante](requisitos-e-invariantes.md#invariantes) com um teste que tenta violá-la.

Recurso disputado ou repetível: [teste simultâneo](concorrencia.md#testar). Onde houver transação, force o erro no meio e prove que nada foi gravado.

## TDD

Use em regra de negócio e correção de bug: teste que falha → código mínimo → refatorar. Em protótipo e ajuste visual, o teste pode vir depois, mas antes da entrega.

## Teste escrito por IA

O modelo que escreveu o código tende a escrever o teste que confirma esse código, inclusive o erro. Passa e não prova nada.

- O resultado esperado vem **da spec**, não da leitura da implementação.
- Defina os cenários antes do código. A pessoa confere a lista.
- **Veja o teste falhar.** Quebre o código de propósito (troque `>` por `>=`, retire a verificação de permissão) e confirme que fica vermelho.
- Desconfie de teste que repete a conta do código, confere só que "foi chamado", simula o que deveria testar ou aceita qualquer resultado.
- Teste que falha não é ajustado para passar sem explicar quem estava errado: o teste, o código ou a spec.
- Nunca apague, pule ou enfraqueça teste para a suíte ficar verde.
- Em regra crítica, use teste de mutação (Stryker, PIT) para medir se os testes percebem erros.

## Teste por propriedade

Bom para invariantes: a ferramenta gera centenas de entradas e procura a que viola a regra. Exemplo: "para qualquer sequência de compras e cancelamentos, vendidos + disponíveis = total". Use fast-check, Hypothesis ou jqwik.

## O agente testa o sistema de verdade

Teste verde não encerra a tarefa. O agente sobe a aplicação, percorre o fluxo como a pessoa faria (navegador, HTTP ou terminal), confere o efeito no banco, o console e o log, e relata o que viu. Usa ambiente local e dados fictícios.

## Escrever

- O nome descreve o comportamento: `recusa cancelamento de pedido já enviado`.
- Preparar, agir, conferir. Um motivo para falhar.
- Cada teste cria os próprios dados e não depende da ordem.
- Teste sem conferência não vale.
- Confira o efeito, não só a reação: a tela mostrou sucesso **e** o dado chegou.
- Sem espera fixa. Aguarde a condição.
- Na tela, localize por papel, rótulo ou texto. `data-testid` só quando não houver opção. Nunca por posição.
- Sem credencial nem dado pessoal real.

## Teste instável

É defeito. Descubra a causa: tempo, ordem, dado compartilhado, rede. Repetição automática não é correção. Se isolar o teste, abra uma pendência com prazo.

Passar na sua máquina não prova que passa na CI: ambiente local tem `.env`, `localhost` conta como origem segura e o fuso pode ser outro.

## Cobertura

Use para achar o que ninguém testou, sem meta geral. Regra crítica (dinheiro, permissão, estado) precisa de todos os ramos cobertos.

## Carga

Só com número a cumprir, vindo do requisito. Meça em ambiente parecido com produção e com volume realista. Nunca em produção sem autorização.

## Rodar

Durante o trabalho, os testes do que mudou. Antes de entregar, a suíte inteira. Relate o comando e o resultado.

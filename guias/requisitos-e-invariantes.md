# Requisitos e invariantes

O modelo de IA preenche lacuna com o que é provável, não com o que é verdade no seu negócio. Escrever antes é o que evita a suposição.

## Três tipos

| Tipo | Pergunta | Exemplo | Como se prova |
| --- | --- | --- | --- |
| **Funcional** (RF) | O que o sistema faz? | A pessoa compra um ingresso | teste do cenário |
| **Qualidade** (RNF) | Quão bem faz? | 95% das compras confirmam em até 2 s, com 500 pessoas simultâneas | medição, teste de carga, auditoria |
| **Invariante** (INV) | O que nunca pode ser falso? | Um ingresso pertence a no máximo uma pessoa | restrição no banco e teste que tenta violar |

## Requisito funcional

Formato: quem, ação, resultado que dá para observar.

- Ruim: "O sistema deve ter um bom controle de ingressos."
- Bom: "A pessoa autenticada reserva um ingresso disponível por 10 minutos e vê o tempo restante."

Pergunte sempre pelo que não foi dito: e se já acabou? E se a pessoa fechar a tela? E se clicar duas vezes? E se o pagamento demorar? Quem não pode fazer isso?

## Requisito de qualidade

Precisa de número, condição e forma de medir. Cubra o que importa ao projeto: tempo de resposta, volume, disponibilidade, recuperação, segurança, acessibilidade, custo.

## Invariantes

É a parte mais esquecida e a mais cara de errar. Para achar, pergunte:

- O que geraria prejuízo, processo ou perda de confiança se acontecesse uma única vez?
- Que soma sempre tem que bater? (saldo = entradas − saídas)
- O que é único? O que não pode ficar negativo?
- Que ordem é obrigatória? (não envia antes de pagar)
- Quem nunca pode ver ou fazer o quê?

### Onde garantir

Do mais forte ao mais fraco. Use o mais forte que conseguir:

1. **Banco:** `UNIQUE`, `CHECK`, `FOREIGN KEY`, `NOT NULL`. Vale para todo caminho, inclusive script manual.
2. **Tipo:** o estado inválido não pode ser escrito no código.
3. **Domínio:** a única função que muda o estado confere a regra.
4. **Transação:** quando a regra envolve vários registros.
5. **Verificação periódica:** consulta que procura violações e alerta. É detecção, não proteção.

A tela pode ajudar, mas nunca garante.

### Registrar

| ID | Invariante | Garantia | Teste |
| --- | --- | --- | --- |
| INV-001 | Um ingresso pertence a no máximo uma pessoa | `UNIQUE (ingresso_id)` em `vendas` | duas compras simultâneas: uma vence |
| INV-002 | Estoque nunca fica negativo | `CHECK (quantidade >= 0)` | vender mais do que existe é recusado |

## Do requisito ao código

```text
RF / RNF / INV  →  requisito SHALL na spec  →  cenário WHEN/THEN  →  teste  →  código
```

Requisito sem teste é intenção. Teste sem requisito é suspeito: ou falta escrever a regra, ou o teste confere detalhe interno.

## Verificar

- [ ] Cada RF tem caminho feliz e caminhos de erro
- [ ] Cada RNF tem número e forma de medir
- [ ] Cada INV tem garantia no nível mais forte possível e teste que tenta violar
- [ ] As dúvidas estão em "Em aberto", com quem decide

Relacionados: [OpenSpec](../processo/02-openspec.md), [concorrência](concorrencia.md), [testes](testes.md), [modelo de requisitos](../modelos/requisitos.md).

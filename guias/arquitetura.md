# Arquitetura de software

Como o código se organiza. As peças em execução (cache, fila, réplicas) estão em [system design](system-design.md).

Sem estrutura definida, a IA gera arquivos grandes, misturados e difíceis de testar. A estrutura vem antes do primeiro pedido de código.

## Padrão

**Monólito modular**, com um banco e um deploy. Cada módulo é dono de uma parte do negócio e dos seus dados.

```text
entrada (HTTP, fila, CLI)  →  aplicação (casos de uso)  →  domínio (regras)
                                      ↓ interfaces
                              adaptadores (banco, e-mail, serviços externos)
```

- O domínio não conhece HTTP, SQL, framework nem SDK.
- Um caso de uso por ação da pessoa: `CancelOrder`, não `OrderManager`.
- A entrada valida o formato, chama o caso de uso e traduz a resposta.
- Um módulo fala com outro pela interface pública. Não lê a tabela do vizinho.
- Dependência circular entre módulos é sinal de fronteira errada.

Exemplo de um módulo:

```text
src/modules/orders/
  domain/        Order, regras e estados; não importa nada de fora
  application/   CancelOrder; interfaces OrderRepository e PaymentGateway
  adapters/      HTTP, PostgreSQL, SDK do pagamento
  index.ts       o que os outros módulos podem usar
```

```ts
// application: conhece contratos, não fornecedores
export class CancelOrder {
  constructor(private readonly orders: OrderRepository, private readonly clock: Clock) {}

  async execute(input: { orderId: string; accountId: string }) {
    const order = await this.orders.findOwned(input.orderId, input.accountId);
    if (!order) throw new OrderNotFound();
    order.cancel(this.clock.now()); // a regra mora no domínio
    await this.orders.save(order);
  }
}
```

O teste usa um repositório falso e um relógio fixo, sem banco e sem rede.

CRUD simples não precisa de todas as camadas. Comece com rota, serviço e repositório e separe o domínio quando surgir regra de verdade.

## Decidir pelos atributos

Escolha os três atributos mais importantes e escreva um número para cada um. "Rápido" não decide nada. "95% das buscas em até 300 ms com 50 pessoas" decide.

Desempenho, disponibilidade, segurança, custo, facilidade de mudança, operação, acessibilidade, funcionamento sem internet.

## Quando sair do padrão

| Opção | Sinal de que vale | Preço |
| --- | --- | --- |
| Processo separado para tarefas (worker) | trabalho demorado ou em horário marcado | fila, repetição, monitoramento |
| [Microsserviço](microsservicos.md) | equipes, escala ou isolamento realmente diferentes | rede, consistência eventual, operação |
| Serverless | uso irregular e tarefas curtas | início lento, limite de tempo, dependência do provedor |
| Eventos | vários interessados no mesmo fato | rastrear o fluxo fica difícil |
| CQRS | leitura e escrita com modelos muito diferentes | dois modelos para manter |
| Event sourcing | o histórico é o produto (auditoria, contabilidade) | alto; quase nunca no início |

Cada saída do padrão pede um ADR com o sinal observado, não previsto.

## Integrações

Cada serviço externo tem um adaptador próprio, para o SDK não se espalhar, e um comportamento de falha escrito. Tempo limite, repetição e circuit breaker: [redes e resiliência](redes-e-resiliencia.md).

Gravar no banco e publicar um evento são duas operações. Se as duas precisam acontecer, use **outbox**: grave o evento na mesma transação e publique depois.

## Estados

Processo com etapas usa máquina de estados explícita: estados, transições permitidas, quem pode acionar. O servidor valida a transição e o banco guarda o estado. A tela só mostra as ações que o servidor permitiu.

## Registrar

- ADR para decisão cara de reverter: stack, banco, autenticação, hospedagem, estilo. [Modelo](../modelos/adr.md).
- ADR aceito não se reescreve. Um novo o substitui e os dois se apontam.
- Diagrama em Mermaid, em um lugar só: contexto (quem usa e com o que fala) e contêineres (o que roda onde).

## Verificar

- Teste de arquitetura ou regra de lint impede importação proibida entre camadas.
- O domínio é testado sem banco e sem rede.
- Dá para explicar o sistema em uma página.

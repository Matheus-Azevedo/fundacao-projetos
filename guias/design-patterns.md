# Design patterns

Pattern responde a um problema que já apareceu. Comece com função e tipo. Se não consegue dizer qual mudança o pattern facilita, não use.

## Os que mais valem

| Problema | Pattern | Não use se |
| --- | --- | --- |
| Trocar ou simular um serviço externo | **Adapter** atrás de uma interface (port) | é uma biblioteca estável e sem rede |
| Regras alternativas para a mesma ação | **Strategy**; em muitas linguagens, um mapa de funções | há só duas variações simples: use `if` |
| Criar o objeto certo conforme o tipo | **Factory** | o construtor basta |
| Acesso a dados com linguagem do domínio | **Repository** | só repassa chamadas ao ORM, sem consulta própria |
| Simplificar um subsistema complicado | **Facade** | vira um objeto que faz tudo |
| Acrescentar log, cache ou permissão sem mudar o núcleo | **Decorator**, middleware, interceptor | a ordem das camadas ficou difícil de entender |
| Vários interessados em um fato | **Observer** ou evento interno | precisa da resposta agora: chame direto |
| Etapas com transições controladas | **State** ou máquina de estados | há dois estados e uma transição |
| Passos fixos com uma parte variável | função que recebe a parte variável; **Template Method** se já houver herança | a hierarquia passa de dois níveis |
| Montar objeto com muitas opções | objeto de opções ou **Builder** | são poucos parâmetros |
| Enfileirar, desfazer ou registrar ações | **Command** | é uma chamada direta |

## Exemplos

**Strategy como mapa.** Regra nova entra sem mexer nas outras, e o tipo obriga a tratar todas:

```ts
type Shipping = 'standard' | 'express' | 'pickup';

const shippingCost: Record<Shipping, (weightKg: number) => number> = {
  standard: (kg) => 1000 + kg * 200,
  express: (kg) => 2500 + kg * 400,
  pickup: () => 0,
};
```

**Adapter atrás de interface.** O SDK fica em um arquivo só, e o erro dele é traduzido:

```ts
export interface PaymentGateway {
  charge(input: { amountCents: number; key: string }): Promise<ChargeResult>;
}

export class AcmePaymentGateway implements PaymentGateway {
  constructor(private readonly sdk: AcmeSdk) {}

  async charge({ amountCents, key }: { amountCents: number; key: string }) {
    const res = await this.sdk.payments.create({ value: amountCents, idempotencyKey: key });
    return res.ok ? { status: 'paid' as const, id: res.id } : { status: 'refused' as const };
  }
}
```

**Máquina de estados como tabela.** O que não está escrito é proibido:

```ts
const transitions: Record<Status, readonly Status[]> = {
  open: ['paid', 'canceled'],
  paid: ['shipped', 'canceled'],
  shipped: [],
  canceled: [],
};
```

## Entre sistemas

| Problema | Pattern |
| --- | --- |
| Gravar e publicar sem perder evento | **Outbox** |
| Receber a mesma mensagem duas vezes | **Consumidor idempotente**, com chave única |
| Operação longa em vários serviços | **Saga**, com ação de compensação |
| Serviço externo fora do ar | **Timeout**, **retry** com espera e **circuit breaker** |
| Um recurso saturado não derrubar o resto | **Bulkhead**: limites separados |
| Substituir sistema antigo aos poucos | **Strangler Fig** |
| Modelo de fora contaminando o seu | **Camada anticorrupção** |

## Evite

- **Singleton** escrito à mão: esconde dependência e atrapalha o teste. Deixe a injeção de dependência controlar o ciclo de vida.
- **Herança para reaproveitar código.** Prefira composição.
- **Serviço que faz tudo.** Divida por caso de uso.
- **Repositório genérico** que expõe todas as operações para todas as entidades.
- **Abstração antecipada** para um segundo caso que não existe.

Decidiu usar um pattern estrutural? Cite o nome no `design.md` e o problema que ele resolve.

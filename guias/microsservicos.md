# Microsserviços e comunicação

Comece com um [monólito modular](arquitetura.md#padrão). Microsserviço resolve problema de **organização e escala isolada**, e cobra em rede, operação e consistência.

## Quando separar

Pelo menos um sinal real e presente:

- uma parte precisa de escala muito diferente do resto;
- equipes distintas se bloqueiam para publicar;
- isolamento exigido por segurança, lei ou falha;
- tecnologia diferente é indispensável, como processamento de vídeo.

E todas as condições: módulo já isolado no monólito, com dados próprios; publicação automatizada; monitoramento entre serviços; alguém para operar.

"Fica mais organizado" não é motivo. Módulo bagunçado vira serviço bagunçado, com rede no meio.

## Como separar

1. Isole o módulo dentro do monólito, com interface própria.
2. Separe os dados dele. Ninguém mais lê essas tabelas.
3. Troque a chamada interna por mensagem ou API, ainda no mesmo deploy, se ajudar.
4. Extraia e desvie o tráfego aos poucos.
5. Remova o código antigo.

Sinais de que deu errado: serviços que precisam ser publicados juntos, banco compartilhado, uma ação da pessoa passando por cinco chamadas em série.

## Comunicação

| | Síncrona (HTTP, gRPC) | Assíncrona (fila, evento) |
| --- | --- | --- |
| Use | a resposta é necessária agora | pode acontecer depois |
| Se o outro cair | você também falha, ou degrada | a mensagem espera |
| Custo | acoplamento no tempo | consistência eventual, rastreio difícil |

Prefira a assíncrona entre serviços. **Comando** pede que algo seja feito e tem um destino. **Evento** conta que algo aconteceu e não sabe quem ouve.

## Formato da mensagem

JSON por padrão: legível e fácil de depurar. Formato binário (Protobuf, Avro) reduz o tamanho e traz esquema obrigatório, e vale em volume alto entre serviços internos. Meça antes: compressão HTTP já diminui bastante a diferença.

Todo evento leva: `id`, `type`, `version`, `occurredAt`, `traceId` e os dados.

## Versões que convivem

- **Quem escreve** só acrescenta campo opcional.
- **Quem lê** ignora campo desconhecido e tolera a falta do opcional.
- Nunca mude o significado de um campo existente. Crie outro.
- Quebra inevitável: publique as duas versões, migre os leitores e só então remova.
- Atualize primeiro quem lê, depois quem escreve.
- A CI verifica a compatibilidade do esquema ou do contrato.

Lembre-se: mensagem antiga pode ficar dias na fila.

## Consistência entre serviços

Não há transação única. Use:

- **outbox** para gravar e publicar;
- **consumidor idempotente** para receber;
- **saga** para processos longos, com a compensação de cada passo escrita e testada. Orquestrada (um coordenador) quando há mais de três passos.

Compensar não é desfazer: e-mail enviado não volta, envia-se outro.

## Verificar

- [ ] Há ADR com o sinal observado
- [ ] Cada serviço publica sozinho
- [ ] Nenhum banco compartilhado
- [ ] `traceId` atravessa todos
- [ ] Contratos testados na CI
- [ ] A queda de cada serviço foi ensaiada

Relacionados: [redes e resiliência](redes-e-resiliencia.md), [concorrência](concorrencia.md), [design patterns](design-patterns.md#entre-sistemas).

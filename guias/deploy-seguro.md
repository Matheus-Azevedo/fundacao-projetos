# Deploy seguro

Mudança é a maior fonte de queda: o livro de SRE do Google fala em cerca de [70% das indisponibilidades](https://sre.google/sre-book/introduction/) ligadas a alterações em sistemas no ar. A resposta é mudar pouco por vez, ver cedo e voltar rápido.

## Quatro proteções

### 1. Ensaio (staging)

Igual à produção no que importa: versões, configuração, banco, proxy, HTTPS. Dados fictícios em volume parecido. A migration é ensaiada aqui e **cronometrada**. Projeto pequeno pode usar o ambiente de prévia do PR.

### 2. Liberação gradual

| Forma | Como | Quando |
| --- | --- | --- |
| **Substituição gradual** | troca instância por instância | padrão com duas ou mais |
| **Canary** | 1% → 10% → 50% → 100%, olhando métricas em cada etapa | muitas pessoas, risco alto |
| **Blue-green** | dois ambientes, troca o tráfego de uma vez | volta imediata é essencial |
| **Chave de funcionalidade** | código no ar, função desligada | separar publicar de liberar |

Projeto pequeno: chave de funcionalidade e volta rápida bastam. Canary com dez pessoas não mede nada.

Chave tem dono e data para sair. A regra de permissão não depende dela.

### 3. Volta (rollback)

- Um comando conhecido, ensaiado, em minutos, para o artefato anterior.
- Critério definido **antes**: "erro acima de 2% por 5 minutos, volta".
- Primeiro voltar, depois investigar.
- O banco não volta junto. Por isso a migration precisa ser compatível.

### 4. Painel

Antes: qual métrica mostra que deu errado? Durante: erros, tempo de resposta e uma métrica do negócio, comparados com a versão anterior. Marque cada publicação no gráfico. Detalhes em [observabilidade](observabilidade.md).

## Banco sem parar

Durante a troca, código velho e novo rodam juntos. Por isso, renomear uma coluna leva várias entregas:

1. **Acrescentar** a coluna nova, opcional.
2. **Gravar nas duas**, lendo da antiga.
3. **Preencher** o passado em lotes.
4. **Ler da nova**, ainda gravando nas duas.
5. **Parar** de usar a antiga.
6. **Remover**, em outra entrega.

O mesmo vale para API e mensagem de fila: quem lê aceita o formato velho e o novo durante a transição.

Mudança destrutiva pede cópia de segurança recente e restauração já testada.

## Falha humana

- Ninguém altera produção na mão. Se for inevitável: script revisado, em transação, com a contagem conferida antes do `COMMIT`, e registro.
- Produção tem aparência diferente no terminal e nos painéis.
- Apagar pede o nome do que será apagado.
- Infraestrutura em código, com o plano revisado.

## Quando publicar

Pequeno e frequente. Com alguém disponível para acompanhar. Evite véspera de folga e horário de pico, salvo correção urgente. A correção urgente passa pela mesma CI, só com prioridade.

## Verificar

- [ ] A versão anterior do código funciona com o banco novo
- [ ] O comando de volta foi testado
- [ ] O critério de volta está escrito
- [ ] A métrica que mostra o problema existe
- [ ] Quem autorizou e quem acompanha estão definidos

O pipeline está em [CI/CD](ci-cd.md).

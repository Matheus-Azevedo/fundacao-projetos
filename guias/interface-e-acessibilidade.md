# Interface e acessibilidade

## Estados

Toda tela que busca ou envia dados trata:

| Estado | O que mostrar |
| --- | --- |
| Carregando | espaço reservado com o tamanho do conteúdo, sem saltos |
| Vazio | por que está vazio e o que fazer |
| Erro | o que houve, em linguagem comum, e como tentar de novo. Manter o que foi digitado |
| Sucesso | confirmação perto da ação |
| Sem permissão | explicação, sem revelar o que existe |

Também: sem conexão, resposta lenta, texto muito longo, um item, mil itens.

## Ações

- Uma ação principal por tela.
- O botão diz o resultado: "Cancelar pedido", não "Confirmar".
- Em progresso, não muda de tamanho nem aceita segundo clique. A proteção real é no [servidor](concorrencia.md).
- Ação que destrói pede confirmação com o nome do que será perdido, ou permite desfazer. Desfazer é melhor.

## Formulários

- Rótulo sempre visível. O texto de exemplo não substitui o rótulo.
- Valide ao sair do campo e ao enviar, não a cada letra.
- O erro fica junto do campo e diz como corrigir. Ao enviar, o foco vai para o primeiro erro.
- Peça só o necessário. Aceite CPF, telefone e data com ou sem pontuação.
- Use o tipo de campo e o preenchimento automático corretos.

## Acessibilidade

Referência: WCAG 2.2, nível AA.

- HTML com significado: `button`, `a`, `nav`, `main`, `label`, títulos em ordem. ARIA só quando o HTML não resolve.
- Tudo funciona por teclado, em ordem lógica, com foco visível. Diálogo prende o foco e o devolve ao fechar.
- Contraste mínimo de 4,5:1 em texto normal e 3:1 em texto grande e controles.
- Cor nunca é o único sinal.
- Imagem com texto alternativo, ou vazio se for decorativa.
- Aumento de 200% e tela de 320 px sem perda.
- Alvo de toque confortável. O mínimo do nível AA é 24 × 24 px, e 44 × 44 px é melhor no celular.
- Respeite a preferência por menos movimento.
- Mudança importante é anunciada ao leitor de tela.

Teste automático encontra só parte dos problemas. Navegue por teclado e com leitor de tela.

## Desempenho

Metas em 75% das visitas: conteúdo principal (LCP) em até 2,5 s, resposta à interação (INP) em até 200 ms, mudança de layout (CLS) até 0,1.

- Imagem no tamanho certo, em formato moderno, com dimensões declaradas.
- Carregue só o código da tela atual.
- Lista longa: paginação ou virtualização.
- Meça em celular comum e rede lenta.

## Consistência

- Cores, espaços e tipografia vêm de variáveis em um só lugar.
- Reaproveite o componente existente antes de criar outro.
- Um sistema de avisos, um de diálogo, um de formulário.
- Datas, números e moeda no formato do Brasil, com o fuso da pessoa.

## Estado da tela

- Dado do servidor fica no cache da biblioteca de busca, sem cópia em estado global.
- Filtro, página, aba e busca ficam na URL.
- O que pode ser calculado não é guardado.

## Verificar

- [ ] Todos os estados foram vistos de verdade no navegador
- [ ] Fluxo principal completo só com teclado
- [ ] Verificador automático de acessibilidade sem erro
- [ ] Testado em 320 px e em tela grande
- [ ] Console sem erros

# Descoberta visual

O projeto deve ter a cara da pessoa, não a do agente. Cor, fonte, forma e movimento são decisões dela. **Nenhuma tela é criada antes desta etapa.**

Faça depois de aprovar visão e requisitos e antes da primeira change com interface.

## Tamanho

| Projeto | Perguntas | Direções |
| --- | --- | --- |
| Ferramenta pessoal, protótipo, tela interna | 1, 4, 5 e 6 | 2 |
| Produto para outras pessoas | todas | 3 |
| Já tem identidade ou design system | 2, 4 e o que faltar nele | 1, seguindo o que existe |

## Como perguntar

- Uma rodada por vez. Use a ferramenta de perguntas, se houver.
- Ofereça de 3 a 4 opções concretas, mais "outro" e "decida por mim".
- Adapte as opções ao projeto. As daqui são exemplos.
- Não sugira a resposta. Só recomende se a pessoa pedir.
- Resposta vaga pede uma pergunta de volta: "Moderno como o quê? Me dê um exemplo."
- Não repita o que a pessoa já disse na ideia.

## Rodada 1 — intenção

**1. O que a pessoa deve sentir ao abrir?** Até duas opções.
Confiança e seriedade · calma e acolhimento · energia e ousadia · sofisticação · diversão

**2. Quem usa, onde e por quanto tempo?**
Celular, em momentos rápidos · computador, o dia todo · os dois · público com pouca familiaridade digital

**3. Que sites, aplicativos ou lugares você admira?** E o que gosta em cada um: cores, organização, letras, clima?
Link, imagem ou descrição. Vale o que não é digital: um livro, uma loja, uma revista.

**4. O que você não quer de jeito nenhum?**
Cara de banco · infantil · escuro · colorido demais · cheio de informação · "cara de feito por IA"

## Rodada 2 — aparência

**5. Já existe logo, cor ou fonte?** Se não: que cores combinam com o projeto e quais evitar?
Peça o arquivo ou o código da cor. Se a pessoa não souber, pergunte por objetos ou lugares, não por nomes de cor.

**6. Tema claro, escuro ou os dois?**
Os dois custam mais trabalho em toda tela.

**7. Que densidade e que forma?**
Espaçoso ou com mais informação na tela · cantos retos, pouco ou muito arredondados · plano ou com profundidade

**8. Que personalidade têm as letras e o movimento?**
Sóbrios e discretos · clássicos, com serifa · marcantes · quase sem animação

## Resumir

Antes de desenhar, devolva em até cinco linhas: o que entendeu, o que evitar e o que ficou por sua conta. Espere a confirmação.

Se as respostas se contradizem ("calmo" e "cheio de energia"), mostre o conflito e pergunte qual pesa mais.

## Mostrar as direções

Uma página HTML por direção em `docs/design/direcoes/`, que abre no navegador sem instalar nada. Todas mostram **a mesma tela real** do projeto, com textos plausíveis do domínio, e mais:

- paleta com o papel de cada cor;
- títulos, texto e legenda;
- botão principal, secundário e destrutivo, com foco e desabilitado;
- campo, campo com erro, cartão, aviso;
- versão de celular.

Regras:

- As direções são **diferentes de verdade**: mudam fonte, cor, forma e organização. Trocar só a cor não conta.
- Cada uma tem um nome e uma frase que a liga às respostas.
- Uma segue as respostas à risca. As outras exploram interpretações, sem ferir a pergunta 4.
- Todas já passam no [contraste mínimo](../guias/interface-e-acessibilidade.md#acessibilidade).
- Veja as páginas no navegador antes de apresentar.

## Escolher

Pergunte: "Qual está mais perto? O que tiraria dela? O que traria das outras?" Ajuste e mostre de novo. Se depois de duas voltas nenhuma agradar, o problema está nas respostas: volte às perguntas 3 e 4.

Só a pessoa aprova. Silêncio ou "pode seguir" sem escolha não vale: pergunte qual.

## Registrar

1. Preencha `docs/design/DIRECAO.md`, pelo [modelo](../modelos/direcao-visual.md).
2. Transforme as escolhas em variáveis, a partir de [tokens.css](../modelos/tokens.css).
3. Apague as direções recusadas. O histórico fica no Git.

Dali em diante, tela nova segue a direção sem perguntar outra vez. Pergunte de novo só quando ela não responder: ilustração, gráfico, página de divulgação, mudança de marca.

## Quando a pessoa decide diferente

O gosto dela vence as recomendações dos guias. O limite é leitura e acesso: se a cor escolhida não tem contraste, mostre o tom mais próximo que funciona, lado a lado, e explique em uma frase.

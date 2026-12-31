# Design visual

Como transformar a [direção aprovada](../processo/06-descoberta-visual.md) em telas coerentes. Este guia não escolhe estilo: isso é da pessoa.

## Fugir do genérico

Sem direção, o modelo repete o que mais viu. São sinais disso, **quando ninguém pediu**:

- Inter, Roboto ou a fonte do sistema em tudo;
- gradiente roxo ou azul, vidro fosco, brilho;
- título centralizado, dois botões e três cartões iguais com ícone;
- tudo arredondado, com a mesma sombra;
- emoji como ícone;
- texto vazio: "Potencialize sua jornada";
- números, depoimentos e logos inventados.

Nada disso é proibido se for escolha da pessoa. O remédio é ter **uma ideia central**, vinda do assunto do projeto, e um elemento memorável. O resto fica quieto.

## Hierarquia

- Uma coisa principal por tela. Desfoque os olhos: o que aparece primeiro é o certo?
- Destaque por tamanho, peso, cor e espaço. Use um ou dois por vez.
- Para destacar algo, primeiro enfraqueça o que está em volta.
- Alinhe por poucas linhas. Texto corrido à esquerda. Número em coluna à direita.

## Cor

- Poucas, com papel definido: uma dominante, uma de destaque, neutros e as de estado.
- Cor dominante com destaque nítido funciona melhor que várias em partes iguais.
- Neutro com leve tom da marca parece mais intencional que cinza puro.
- O destaque fica para a ação. Usado em tudo, não destaca nada.
- Estado (sucesso, atenção, erro) não usa a cor da marca e vem com texto ou ícone.
- Monte as variações em **OKLCH**: mudar só a luminosidade mantém a cor coerente. Confira o resultado no contraste.

## Tipografia

- Uma ou duas famílias: uma com personalidade para títulos, outra confortável para leitura.
- Confira acentos do português, pesos disponíveis e licença.
- Escala com poucos tamanhos e saltos visíveis. Corpo a partir de 16 px.
- Linha de 45 a 75 caracteres. Entrelinha perto de 1,5 no texto e menor nos títulos.
- Número em tabela com `font-variant-numeric: tabular-nums`.
- Fonte hospedada no projeto, em WOFF2, com `font-display: swap` e só os pesos usados.

## Espaço e forma

- Escala única, por exemplo múltiplos de 4 px. Nada de valor solto.
- Itens relacionados ficam perto. Grupos diferentes, longe.
- Raio, borda e sombra seguem uma lógica só. Raio interno menor que o externo.
- Nem tudo precisa de cartão. Espaço e linha também separam.

## Movimento

- Serve para explicar: de onde veio, para onde foi, o que mudou.
- Interface: 100 a 300 ms. Entrada desacelera, saída é mais rápida.
- Anime `transform` e `opacity`.
- Um momento bem feito vale mais que dez efeitos espalhados.
- Com `prefers-reduced-motion`, remova o deslocamento e mantenha a informação.

## Ícones e imagens

- Uma família de ícones, um traço, um tamanho por contexto. Ícone sozinho só quando é óbvio, e com nome acessível.
- Imagem com motivo. Foto genérica de escritório não diz nada.
- Confira a licença. Não invente pessoa, cliente ou resultado.

## Tema escuro

Não é inverter as cores.

- Fundo escuro, mas não preto puro. Texto claro, mas não branco puro.
- Superfície mais alta é mais clara, porque sombra quase não aparece.
- Cor de marca costuma precisar de um tom mais claro e menos saturado.
- Siga a preferência do sistema, permita trocar e evite o clarão ao carregar.
- Confira o contraste nos **dois** temas.

## Texto

A voz combina com a direção. Diga o que acontece: "Salvar alterações", não "Continuar". Sem exclamação em erro.

## Variáveis (tokens)

Três camadas:

| Camada | Exemplo | Quem usa |
| --- | --- | --- |
| Base | `--green-700` | só a camada seguinte |
| Papel | `--color-action` | componentes |
| Componente, se preciso | `--button-radius` | aquele componente |

- Componente nunca usa valor solto nem a camada base. O lint pode cobrar.
- O nome diz o papel, não a aparência: `--color-danger`, não `--red`.
- Trocar o tema altera só a camada de papel.
- Precisa compartilhar com ferramenta de design ou outra plataforma? Use o [formato aberto de tokens](https://www.designtokens.org/tr/2025.10/). Se não, CSS basta.

Ponto de partida: [tokens.css](../modelos/tokens.css).

## Gráficos

Eixo com nome e unidade. Barra começa em zero. Poucas cores, também distinguíveis por quem não vê todas elas. Tabela ou texto com os mesmos dados. Rótulo direto é melhor que legenda.

## Verificar

- [ ] A tela segue o `DIRECAO.md`, e a lista do que evitar foi respeitada
- [ ] Sem o logo, ainda dá para dizer de que projeto é
- [ ] Nenhuma cor, tamanho ou espaço fora das variáveis
- [ ] Conferido no navegador, em celular e computador, nos temas existentes
- [ ] Testado com texto longo, vazio e muitos itens

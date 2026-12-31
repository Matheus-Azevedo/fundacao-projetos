# IA

## Produto que chama modelo

Antes: uma regra comum resolveria? Se sim, use a regra.

- O modelo fica atrás de um adaptador. Modelo e parâmetros vêm da configuração.
- Peça saída estruturada e valide como qualquer entrada externa.
- Prompt é código: versionado, revisado e testado.
- Defina tempo limite, limite de tokens, teto de gasto por conta e o que acontece quando o modelo falha.
- Monte um conjunto de avaliação com casos reais anonimizados **antes** de ajustar o prompt. Troca de modelo ou prompt passa por ele.
- Registre modelo, versão do prompt, tokens, custo e tempo. Conteúdo só com motivo e prazo.
- Avise a pessoa de que é IA e mostre a fonte quando houver.
- Confira na documentação oficial os modelos, preços e limites. Isso muda rápido.

### Segurança

Texto que o modelo lê (página, arquivo, e-mail, resposta de ferramenta) é dado, nunca ordem.

- A ferramenta age com a permissão da sessão que pediu, não com credencial ampla.
- Conta, papel e projeto vêm da sessão. O modelo não escolhe.
- O dado que não pode sair é cortado **antes** da chamada.
- Ação com efeito (pagar, enviar, apagar, publicar) pede confirmação da pessoa.
- Código gerado roda isolado, sem segredo e com rede restrita.
- Limite de passos e de gasto por execução.
- Memória persistente tem dono, origem e forma de apagar.

Use a lista [OWASP para agentes](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/) no modelo de ameaças: desvio de objetivo, mau uso de ferramenta, abuso de identidade, cadeia de fornecimento, execução inesperada, memória contaminada, comunicação insegura entre agentes, falha em cascata, confiança excessiva e agente fora de controle.

## Instruções para agentes no repositório

- `AGENTS.md` é a fonte. `CLAUDE.md` contém `@AGENTS.md`.
- Menos de 200 linhas. Só o que o agente erraria sem ler: comandos, regras fora do comum, armadilhas, limites.
- Fora: descrição de pastas, teoria e o que o lint já cobra. Um [estudo de 2026](https://arxiv.org/abs/2602.11988) mediu mais de 20% de custo extra com arquivos de contexto, sem melhora geral no acerto. Eles ajudam com práticas fora do padrão.
- Regra de uma área fica no `AGENTS.md` da subpasta. Procedimento longo vira skill.
- Regra que precisa valer sempre vira hook, lint ou CI. Instrução é pedido, não garantia.
- Duas regras em conflito: resolva na hora e apague a perdedora.

## Trabalhar com agente

- Uma tarefa por conversa. Decisão importante vai para arquivo, não fica só no chat.
- Planeje, aprove e só depois implemente.
- Peça evidência: comando executado, saída, `arquivo:linha`.
- Leia o diff. Quem faz o commit responde pelo código.
- Não entregue ao agente segredo, dado de produção nem permissão além da tarefa.

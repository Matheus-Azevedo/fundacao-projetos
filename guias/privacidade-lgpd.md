# Privacidade e LGPD

Lei 13.709/2018. Este guia orienta o projeto e não substitui orientação jurídica.

## Antes de coletar

Para cada dado pessoal, responda. Sem resposta, não colete.

| Pergunta | Exemplo |
| --- | --- |
| Qual é a finalidade? | enviar o comprovante |
| Qual é a base legal? | execução de contrato, obrigação legal, consentimento, legítimo interesse… |
| É o mínimo? | só o e-mail, sem telefone |
| Quem acessa? | a própria pessoa e o suporte |
| Vai para terceiros? | provedor de e-mail |
| Por quanto tempo? | 5 anos, e então apagar |

Consentimento não é a resposta para tudo: ele pode ser retirado, e o sistema precisa funcionar depois disso.

## Tipos

- **Pessoal:** identifica alguém, direta ou indiretamente. IP e id de aparelho podem contar.
- **Sensível:** saúde, biometria, genética, religião, opinião política, filiação sindical, raça ou etnia, vida sexual. Exige proteção e base legal próprias.
- **Criança e adolescente:** o melhor interesse vem primeiro.
- **Anonimizado:** não volta à pessoa por meios razoáveis. Trocar o nome por um código é **pseudonimização** e continua sendo dado pessoal.

## No sistema

- A pessoa consegue ver, corrigir, exportar e pedir exclusão. Planeje isso no modelo de dados.
- Exclusão cobre banco, arquivos, busca, cache e terceiros. Defina como ela alcança as cópias de segurança.
- O que a lei manda guardar fica separado, com acesso restrito e prazo.
- Rotina automática apaga o que venceu.
- Acesso a dado sensível fica registrado: quem, quando, qual registro.
- Tela mostra dado mascarado quando o completo não é necessário.
- Dado pessoal não vai para log, URL, nome de arquivo, ferramenta de análise nem prompt de IA sem necessidade e base.
- Teste e demonstração usam dado fictício.
- Rastreamento não essencial só depois da escolha da pessoa.

## Terceiros

Para cada serviço que recebe dado: qual dado, para quê, em que país, com que contrato e como apagar.

## Incidente

Siga o roteiro de [segurança](seguranca.md#incidente). Se houver risco ou dano relevante, a ANPD e as pessoas precisam ser comunicadas: confira o prazo vigente no site da ANPD.

## Verificar

- [ ] A tabela de dados pessoais está em `docs/02-requisitos.md`
- [ ] Exportar e excluir funcionam e têm teste
- [ ] A limpeza por prazo roda e é monitorada
- [ ] Os logs foram lidos à procura de dado pessoal

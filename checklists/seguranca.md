# Segurança

Marque com evidência (`arquivo:linha` ou teste), "não se aplica" ou "não verificado".

## Acesso

- [ ] Toda rota exige autenticação, exceto a lista pública com motivo
- [ ] Permissão conferida no servidor, por ação e por registro
- [ ] Teste prova que a conta A não acessa dado da conta B
- [ ] Papel, dono, preço e situação não são aceitos do cliente
- [ ] Sessão expira e pode ser revogada
- [ ] Login e recuperação têm limite de tentativas e não revelam contas

## Dados

- [ ] Entrada validada na borda, com tamanho máximo
- [ ] Consultas parametrizadas
- [ ] Resposta só com os campos necessários
- [ ] Upload com tipo, tamanho e acesso controlados
- [ ] Dado pessoal com finalidade, prazo e exclusão
- [ ] Log sem segredo nem dado sensível

## Efeitos

- [ ] Operação repetida não duplica efeito
- [ ] Duas requisições ao mesmo tempo foram testadas onde há disputa
- [ ] Webhook com assinatura conferida no corpo bruto
- [ ] Falha na verificação nega o acesso

## Plataforma

- [ ] Nenhum segredo no git, na imagem ou no navegador
- [ ] Dependências de produção sem falha alta conhecida
- [ ] TLS, cookies e cabeçalhos configurados
- [ ] CORS com origens nomeadas
- [ ] Banco e painéis fora da internet pública
- [ ] Cópia de segurança restaurada em teste

## IA, se houver

- [ ] Ferramenta usa a permissão da sessão
- [ ] Conteúdo externo tratado como dado
- [ ] Ação com efeito pede confirmação
- [ ] Limite de passos e de gasto

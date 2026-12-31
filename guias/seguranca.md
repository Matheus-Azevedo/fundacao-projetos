# Segurança da informação

Protege confidencialidade, integridade e disponibilidade. Entra em todas as etapas:

| Etapa | O que fazer |
| --- | --- |
| Ideia | listar dados, quem pode querer abusar e o que não pode acontecer |
| Requisitos | escrever o controle como requisito testável |
| Spec | cenários de acesso negado e abuso |
| Código | regras deste guia |
| Revisão e CI | [checklist](../checklists/seguranca.md), dependências, segredos |
| Operação | alertas, cópia de segurança restaurada, resposta a incidente |

## Nível de exigência

| Projeto | Base |
| --- | --- |
| Todos | este guia, [OWASP Top 10:2025](https://top10.owasp.org/2025) e nível 1 do [ASVS 5.0.0](https://asvs.owasp.org/) |
| Com login e dado pessoal | nível 2 do ASVS e LGPD |
| Saúde, dinheiro ou grande impacto | o anterior, nível 3 no que for crítico e revisão por especialista |

A escolha do nível é desta fundação. Cite requisitos com a versão: `v5.0.0-1.2.5`.

## Pensar nas ameaças

Preencha o [modelo](../modelos/ameacas.md) quando houver login, dado pessoal, dinheiro, upload, integração ou IA. Desenhe por onde o dado passa e, em cada fronteira, aplique o STRIDE: fingir ser outro, adulterar, negar autoria, vazar, derrubar, ganhar privilégio.

## Autenticação

- Prefira um provedor ou biblioteca madura. Não invente protocolo nem criptografia.
- Login de terceiros: OpenID Connect, com Authorization Code e PKCE.
- Senha própria: Argon2id com pelo menos 19 MiB de memória, 2 iterações e paralelismo 1 ([OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)).
- Segundo fator para administradores, sempre.
- Aplicação web: sessão em cookie `HttpOnly`, `Secure` e `SameSite`. Token não fica em `localStorage`.
- Sessão expira, muda de id no login e pode ser revogada. JWT curto, com algoritmo, emissor, público e validade conferidos.
- Login e recuperação respondem igual para conta que existe e que não existe.

## Autorização

- Negar por padrão. A regra fica no servidor, em um lugar só.
- Conferir a ação **e o registro**. Id vindo do cliente é dado, não prova.
- Papel, dono, preço e situação nunca vêm do corpo da requisição.
- Se o cliente acessa o banco direto, a regra por linha é obrigatória e testada.
- Teste sempre: a conta A tenta ler e alterar um registro da conta B.

## Entrada e saída

- Valide tipo, tamanho, formato e faixa por lista do que é permitido.
- Consulta sempre parametrizada. Comando do sistema sem concatenar texto.
- HTML vindo de pessoa passa por sanitização. Mantenha o escape do framework.
- Upload: limite de tamanho, tipo conferido pelo conteúdo, nome gerado pelo sistema, armazenamento fora da pasta pública, acesso por link temporário.
- URL informada por pessoa: lista de destinos permitidos e bloqueio de rede interna, para evitar SSRF.
- Cookie de sessão exige proteção contra CSRF.
- Responda só os campos que aquele papel precisa.
- Cabeçalhos: HSTS, Content Security Policy, `X-Content-Type-Options`. Script de terceiros com versão fixa e integridade.

## Segredos

- Ficam no cofre do provedor ou em variável de ambiente. Nunca no git, em imagem, no navegador ou em pasta sincronizada.
- Variável com prefixo público (`VITE_`, `NEXT_PUBLIC_`) é pública.
- Um segredo por ambiente, com o menor privilégio e troca possível sem parar o sistema.
- **Vazou? Troque primeiro.** Apagar do histórico não basta.

## Criptografia

TLS em todo tráfego. Criptografia em repouso para dado sensível e cópias. Use bibliotecas consagradas e gerador aleatório criptográfico. Hash não é criptografia, e Base64 não protege nada.

## Dependências

- Lockfile no git e instalação limpa na CI.
- Scripts de instalação bloqueados por padrão e liberados um a um.
- Versão recém-publicada espera alguns dias, exceto correção de segurança verificada.
- Antes de adicionar: é necessária? É mantida? Quantas outras traz? A licença serve?
- Vulnerabilidade alta em produção bloqueia a entrega.

## Dado pessoal

Colete o mínimo, com finalidade, prazo e exclusão. Produção não vai para teste. Regras em [privacidade e LGPD](privacidade-lgpd.md).

## Registro e alerta

Registre login, falha de login, mudança de permissão, acesso negado, exportação e ação administrativa: quem, o quê, quando, resultado. Nunca registre senha, token, documento completo ou dado de saúde. Alerte para o que exige ação.

## Falhas

Erro nega o acesso. Exceção em uma verificação de permissão não pode deixar passar. Proteção que depende de um serviço auxiliar tem comportamento definido para quando ele cair.

## Cópia de segurança

Automática, criptografada e em local separado. Só conta depois de restaurada com sucesso. Defina quanto dado pode ser perdido e em quanto tempo o sistema volta.

## Incidente

1. Conter: revogar acesso, isolar, preservar registros.
2. Avaliar: o que, quem, desde quando.
3. Corrigir a causa e trocar credenciais.
4. Comunicar quem precisa saber. Com dado pessoal, veja [LGPD](privacidade-lgpd.md#incidente).
5. Registrar a lição, sem procurar culpado.

## IA

Produto que chama modelo segue também [IA](ia.md).

## Limite

Testes de invasão só em sistema próprio ou com autorização escrita.

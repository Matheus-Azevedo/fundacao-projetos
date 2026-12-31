# CI/CD

## Pipeline

Em todo PR e na `main`, do mais rápido ao mais lento, em paralelo quando possível:

1. instalação limpa pelo lockfile;
2. formatação, lint e tipos;
3. testes unitários;
4. testes de integração, com banco real;
5. build;
6. segurança: dependências, segredos, imagem;
7. contrato da API e specs;
8. ponta a ponta dos fluxos críticos.

Modelo: [ci-github.yml](../modelos/ci-github.yml).

- A `main` só recebe com tudo verde. Verificação que ninguém respeita deve ser corrigida ou removida.
- A CI roda os mesmos comandos do README.
- Permissão mínima no token: `contents: read` por padrão.
- Actions de terceiros fixadas pelo hash do commit.
- Verificação obrigatória não pode ter filtro de caminho no gatilho: o PR fica travado esperando. Filtre nos passos.
- Dado do PR (título, nome da branch) entra por variável de ambiente, nunca direto no script.

## Hooks locais

`pre-commit`: formatador e lint só nos arquivos alterados. `commit-msg`: commitlint. Rápidos. A CI repete tudo, porque hook pode ser pulado.

## Entrega

- Um artefato só, construído uma vez e promovido entre ambientes. A configuração muda, o artefato não.
- Deploy em produção com aprovação da pessoa, até haver confiança para automatizar.
- Credencial de nuvem por OIDC, sem chave fixa na CI.
- Ensaio, liberação gradual, volta e migrations sem parada: [deploy seguro](deploy-seguro.md).

## Contêiner

Imagem oficial pequena, com versão fixa. Build em etapas. Usuário sem privilégio. `.dockerignore` com `.env`, `.git` e dependências locais. Encerramento correto ao receber `SIGTERM`.

## Dependências

Atualização de segurança: automática em PR. Versão menor: em lote, com frequência definida. Versão maior: uma por vez, lendo as mudanças. Auditoria semanal agendada, além da feita nos PRs.

## Hospedagem

Escolha a opção mais simples que atende aos atributos: site estático → plataforma gerenciada → contêiner gerenciado → Kubernetes. Kubernetes só com equipe para operar. Antes de decidir, estime o custo com o uso atual e com dez vezes mais.

# Java

- Versão LTS, igual no build, no contêiner e na CI. Spring Boot em linha com suporte.
- Maven ou Gradle com wrapper no repositório.
- Pacotes por funcionalidade. Dentro de cada uma: `domain`, `application`, `adapters`.
- O domínio não importa Spring, JPA nem HTTP. ArchUnit verifica.
- Injeção por construtor, com campos `final`.
- `record` para dados e tipos selados para alternativas fechadas.
- `@Transactional` no caso de uso, não no controller nem no repositório.
- `open-in-view` desligado. Carregamento explícito, para evitar consultas em laço.
- Entidade JPA não sai na API.
- Configuração tipada com `@ConfigurationProperties` e validação.
- Erros com `ProblemDetail` em um `@RestControllerAdvice`.
- Spring Security fechado por padrão.
- Migrations com Flyway ou Liquibase. `ddl-auto` em `validate`.
- Formatador automático no build. Análise estática quando o projeto crescer.

## Testes

JUnit e AssertJ no domínio, sem Spring. Testcontainers na integração, com o banco de produção. Contexto inteiro do Spring só quando necessário, porque é lento.

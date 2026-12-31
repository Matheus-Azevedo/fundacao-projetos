# Python

- Versão com suporte ativo, fixada no projeto. Ambiente virtual sempre.
- `pyproject.toml` com layout `src/`. Dependências travadas em lockfile.
- Tipos em todo código público, verificados na CI. Ruff para lint e formatação.
- `dataclass` ou `Protocol` no domínio. Pydantic na borda.
- `pathlib` para caminhos e `logging` no lugar de `print`.
- Datas sempre com fuso.
- Gravação de arquivo importante é atômica: arquivo temporário na mesma pasta e troca.
- `subprocess` com lista de argumentos e tempo limite. Sem `shell=True` com texto externo.
- Nunca `pickle` ou `eval` em dado externo.

## API

FastAPI, com o OpenAPI gerado e conferido. Função assíncrona não faz chamada bloqueante.

## Testes

pytest, com fixtures pequenas. Serviço externo substituído por um falso atrás de `Protocol`. Banco real na integração. `tmp_path` para arquivos.

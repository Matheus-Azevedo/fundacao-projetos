# Modelo de ameaças

**Data:** AAAA-MM-DD
**Escopo:** <sistema ou change>

## O que proteger

| Dado ou recurso | Se vazar | Se for alterado | Se ficar indisponível |
| --- | --- | --- | --- |
| | | | |

## Caminho do dado

```mermaid
flowchart LR
  navegador[Navegador] -->|fronteira: internet| api[API]
  api --> banco[(Banco)]
  api -->|fronteira: terceiro| externo[Serviço externo]
```

## Ameaças

STRIDE: **S** fingir ser outro, **T** adulterar, **R** negar autoria, **I** vazar, **D** derrubar, **E** ganhar privilégio.

| ID | Tipo | Situação | Chance | Impacto | Controle | Teste |
| --- | --- | --- | --- | --- | --- | --- |
| A-01 | I | conta A pede registro da conta B | alta | alto | permissão por registro | `<teste>` |

## Riscos aceitos

| Risco | Motivo | Quem aceitou | Rever em |
| --- | --- | --- | --- |
| | | | |

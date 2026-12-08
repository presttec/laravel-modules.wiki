# GET /api/make

Retorna o catálogo de comandos de geração registrados.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.api.index` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Resposta de sucesso | HTTP `200` com `success: true` e o catálogo em `data` |

## Catálogo

A requisição exige acesso administrativo. O catálogo inclui os comandos
`make:*` e `module-make:*` suportados pela biblioteca; comandos terminados em
`-table` não são expostos pelo catálogo nem pelas rotas da biblioteca. O índice
[[Rota-Make-API-Comandos]] lista as 62 rotas permitidas com URLs concretas.

Cada entrada em `data` contém `command` (comando Artisan), `slug` (identificador
usado nas rotas de despacho) e `arguments` (lista de argumentos com os campos
`name` e `required`). As opções Artisan não são retornadas pelo catálogo nem
aceitas pelos endpoints HTTP; cada página de rota lista as opções CLI para
referência e documenta os argumentos aceitos pela API.

## Navegação

Voltar para [[Home]].

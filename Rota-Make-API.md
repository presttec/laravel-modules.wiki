# GET /api/make

Retorna o catálogo de comandos de geração registrados.

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.api.index` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Resposta de sucesso | HTTP `200` com `success: true` e o catálogo em `data` |

A requisição exige acesso administrativo. O catálogo inclui os comandos
`make:*` e `module-make:*`; os endpoints para enfileirar sua execução estão em
[[Rota-Make-API-Comandos]], que lista uma página com a URL concreta de cada
comando permitido.

Cada entrada em `data` contém `command` (comando Artisan), `slug` (identificador
usado nas rotas de despacho) e `arguments` (lista de argumentos com os campos
`name` e `required`).

Voltar para [[Home]].

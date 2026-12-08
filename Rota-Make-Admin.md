# GET /admin/make

Exibe o painel administrativo com os geradores `make:*` e `module-make:*`
disponíveis. Cada formulário de comando usa o endpoint administrativo de
despacho descrito em [[Rota-Make-Admin-Comandos]].

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.admin.index` |
| Middleware | `web`, `auth`, `admin` |
| View | `module-make::admin.make.index` |
| Layout exigido pela aplicação | `layouts.admin` |

## Requisitos da aplicação

A aplicação deve fornecer o layout `layouts.admin` e o middleware `admin`.

## Navegação

Voltar para [[Home]].

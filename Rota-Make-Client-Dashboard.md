# GET /client/make/dashboard

Exibe a área do gerador de código para clientes autenticados.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.client.dashboard.index` |
| Middleware | `web`, `auth` |
| View | `module-make::client.make.index` |
| Layout exigido pela aplicação | `layouts.client` |

## Requisitos da aplicação

O controller também fornece as rotas da barra lateral do cliente. A aplicação
deve disponibilizar o layout `layouts.client`.

## Navegação

Voltar para [[Home]].

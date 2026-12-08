# GET /admin/make/settings

Exibe as configurações atuais do módulo `ModuleMake`. A página contém o
formulário que envia as alterações para
[[Rota-Make-Admin-Settings-Update]].

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.admin.settings.index` |
| Middleware | `web`, `auth`, `admin` |
| View | `module-make::admin.settings.index` |
| Layout exigido pela aplicação | `layouts.admin` |

## Requisitos da aplicação

A aplicação deve fornecer o layout `layouts.admin` e o middleware `admin`.

## Navegação

Voltar para [[Home]].

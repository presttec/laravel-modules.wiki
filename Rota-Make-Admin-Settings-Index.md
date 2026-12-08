# GET /admin/make/settings

Exibe as configurações atuais do módulo `ModuleMake`. A página contém o
formulário que envia as alterações para
[[Rota-Make-Admin-Settings-Update]].

| Propriedade | Valor |
| --- | --- |
| Rota | `modules.make.admin.settings.index` |
| Middleware | `web`, `auth`, `admin` |
| View | `module-make::admin.settings.index` |
| Layout exigido pela aplicação | `layouts.admin` |

A aplicação deve fornecer o layout `layouts.admin` e o middleware `admin`.

Voltar para [[Home]].

# Laravel Modules

Pacote PrestTEC para organizar módulos em aplicações Laravel. Cada módulo é
mantido em seu próprio diretório e descrito por um manifesto `module.json`.

## Recursos

- Criar, listar, consultar, atualizar, habilitar, desabilitar e excluir módulos
  com comandos Artisan `module:*`.
- Gerar classes Laravel dentro de um módulo com os 31 comandos `module-make:*`;
  consulte a referência em [[Comandos-Artisan]].
- Habilitar ou desabilitar o carregamento de um módulo pelo campo `enabled` do
  manifesto.

## Views e rotas incluídas

O provider do módulo `ModuleMake` é registrado pela própria biblioteca. Suas
rotas e views são carregadas automaticamente; não é necessário adicioná-lo a
`bootstrap/providers.php`.

As views usam o namespace `module-make::`. Por exemplo, uma rota da aplicação
pode renderizar a página web incluída:

```php
use Illuminate\Support\Facades\Route;

Route::view('/make-guide', 'module-make::web.make.index');
```

As views de layout do pacote usam `layouts.web`, `layouts.client` e
`layouts.admin`; a aplicação deve fornecer os layouts correspondentes.

| Método | URL | Nome da rota | View/retorno |
| --- | --- | --- | --- |
| `GET` | `/make` | `modules.make.web.index` | [[Rota-Make-Web]] |
| `GET` | `/client/make/dashboard` | `modules.make.client.dashboard.index` | [[Rota-Make-Client-Dashboard]] |
| `GET` | `/admin/make` | `modules.make.admin.index` | [[Rota-Make-Admin]] |
| `GET` | `/admin/make/dashboard` | `modules.make.admin.dashboard.index` | [[Rota-Make-Admin-Dashboard]] (retorna 501) |
| `GET` | `/admin/make/settings` | `modules.make.admin.settings.index` | [[Rota-Make-Admin-Settings-Index]] |
| `PUT` | `/admin/make/settings` | `modules.make.admin.settings.update` | [[Rota-Make-Admin-Settings-Update]] |
| `GET` | `/api/make` | `modules.make.api.index` | [[Rota-Make-API]] |

As rotas administrativas exigem autenticação e middleware `admin`; a rota de
dashboard do cliente exige autenticação. Os endpoints de execução de comandos
ficam sob `/admin/make/commands/*` e `/api/make/commands/*`; cada padrão tem
uma página própria:

- `POST /admin/make/commands/{slug}`: [[Rota-Make-Admin-Comandos]]
- `POST /api/make/commands/{slug}`: [[Rota-Make-API-Comandos]]

## Comece por aqui

- [[Instalacao]]
- [[Configuracao]]
- [[Comandos-Artisan]]

## Compatibilidade

> Este pacote declara conflito Composer com `nwidart/laravel-modules`; os dois
> não podem ser instalados juntos no mesmo projeto.

Consulte também o [README do pacote](https://github.com/presttec/laravel-modules)
e a página do pacote no [Packagist](https://packagist.org/packages/presttec/laravel-modules).

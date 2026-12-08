# Configuracao

Publique a configuracao do pacote:

```bash
php artisan vendor:publish --tag=laravel-modules-config
```

Isso cria `config/modules.php` no aplicativo. Os valores padrao sao:

| Chave | Padrao | Descricao |
| --- | --- | --- |
| `path` | `base_path('modules')` | Diretorio onde os modulos ficam. |
| `namespace` | `Modules` | Namespace base dos modulos. |
| `manifest` | `module.json` | Nome do arquivo de manifesto de cada modulo. |
| `enabled_only` | `true` | Carrega somente modulos habilitados. |

Estrutura inicial:

```text
modules/
  Blog/
    Providers/
      ServiceProvider.php
    module.json
```

Exemplo de `module.json`:

```json
{
    "name": "Blog",
    "enabled": true
}
```

Os comandos para criar, inspecionar e gerenciar modulos estao em
[[Comandos-Artisan]].

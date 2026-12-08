# Configuração

Publique o arquivo de configuração do pacote:

```bash
php artisan vendor:publish --tag=laravel-modules-config
```

Isso cria `config/modules.php` na aplicação. O arquivo publicado contém estes
valores:

| Chave | Valor inicial |
| --- | --- |
| `path` | `base_path('modules')` |
| `namespace` | `Modules` |
| `manifest` | `module.json` |
| `enabled_only` | `true` |

> **Limitação atual:** os comandos `module:*` e o carregamento dos módulos usam
> `base_path('modules')`, o namespace `Modules` e o arquivo `module.json`
> diretamente. Alterar `path`, `namespace`, `manifest` ou `enabled_only` não
> muda esse comportamento. O campo `enabled` do manifesto controla a ativação
> do módulo.

## Estrutura e manifesto

O diretório padrão é `modules/`. Um módulo criado pelo comando
`module:create` inclui o provider e os arquivos iniciais de rotas e estrutura.

```text
modules/
  Blog/
    Providers/
      ServiceProvider.php
    routes/
    module.json
```

O manifesto precisa conter `name` e `version`. `enabled` é opcional e assume
`true` quando omitido:

```json
{
    "name": "Blog",
    "version": "1.0.0",
    "description": "Funcionalidades do blog",
    "enabled": true
}
```

## Próximos passos

Os comandos para criar, inspecionar e gerenciar módulos estão em
[[Comandos-Artisan]].

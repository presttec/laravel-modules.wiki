# `module-make:resource`

Cria um API resource em `core/Http/Resources/`.

## Sintaxe

```bash
php artisan module-make:resource <modulo> <nome> [--collection] [--force]
```

`--collection` seleciona o stub de resource collection. `--force` permite
substituir um arquivo existente.

Exemplos:

```bash
php artisan module-make:resource Blog PostResource
php artisan module-make:resource Blog PostCollection --collection
```

Voltar para [[Comandos-Artisan]].

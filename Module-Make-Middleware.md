# `module-make:middleware`

Cria middleware HTTP em `core/Http/Middleware/`.

## Sintaxe

```bash
php artisan module-make:middleware <modulo> <nome> [--force]
```

`--force` permite substituir um arquivo existente.

Exemplo:

```bash
php artisan module-make:middleware Admin EnsureUserIsAdmin
```

Voltar para [[Comandos-Artisan]].

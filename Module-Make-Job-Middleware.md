# `module-make:job-middleware`

Cria middleware de job em `core/Jobs/Middleware/`.

## Sintaxe

```bash
php artisan module-make:job-middleware <modulo> <nome> [--force]
```

`--force` permite substituir um arquivo existente.

Exemplo:

```bash
php artisan module-make:job-middleware Orders RateLimitMiddleware
```

Voltar para [[Comandos-Artisan]].

# `module-make:job-middleware`

Cria middleware de job em `core/Jobs/Middleware/`.

## Sintaxe

```bash
php artisan module-make:job-middleware <modulo> <nome> [--force]
```

## Opções e comportamento

`--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:job-middleware Orders RateLimitMiddleware
```

## Navegação

Voltar para [[Comandos-Artisan]].

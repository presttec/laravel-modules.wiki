# `module-make:middleware`

Cria middleware HTTP em `core/Http/Middleware/`.

## Sintaxe

```bash
php artisan module-make:middleware <modulo> <nome> [--force]
```

## Opções e comportamento

`--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:middleware Admin EnsureUserIsAdmin
```

## Navegação

Voltar para [[Comandos-Artisan]].

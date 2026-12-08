# `module-make:job`

Cria um job em `core/Jobs/`.

## Sintaxe

```bash
php artisan module-make:job <modulo> <nome> [--queued] [--force]
```

## Opções e comportamento

`--queued` seleciona o stub de job preparado para fila. `--force` permite
substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:job Orders ProcessPayment --queued
```

## Navegação

Voltar para [[Comandos-Artisan]].

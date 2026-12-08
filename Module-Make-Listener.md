# `module-make:listener`

Cria um listener em `core/Listeners/`.

## Sintaxe

```bash
php artisan module-make:listener <modulo> <nome> [--queued] [--force]
```

## Opções e comportamento

`--queued` seleciona o stub de listener preparado para fila. `--force` permite
substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:listener Orders SendOrderConfirmation --queued
```

## Navegação

Voltar para [[Comandos-Artisan]].

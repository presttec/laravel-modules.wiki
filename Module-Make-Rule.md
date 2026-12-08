# `module-make:rule`

Cria uma regra de validação em `core/Rules/`.

## Sintaxe

```bash
php artisan module-make:rule <modulo> <nome> [--implicit] [--force]
```

## Opções e comportamento

`--implicit` seleciona o stub de regra implícita. `--force` permite substituir
um arquivo existente.

## Exemplo

```bash
php artisan module-make:rule Blog ValidPostTitle --implicit
```

## Navegação

Voltar para [[Comandos-Artisan]].

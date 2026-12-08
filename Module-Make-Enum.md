# `module-make:enum`

Cria um enum PHP em `core/Enums/`.

## Sintaxe

```bash
php artisan module-make:enum <modulo> <nome> [--backed=int|string] [--force]
```

## Opções e comportamento

Use `--backed=int` ou `--backed=string` para criar um backed enum. Sem essa
opção, o comando usa o stub de enum padrão.

## Exemplo

```bash
php artisan module-make:enum Orders OrderStatus --backed=string
```

## Navegação

Voltar para [[Comandos-Artisan]].

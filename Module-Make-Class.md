# `module-make:class`

Cria uma classe PHP genérica diretamente em `core/` do módulo. Use-a para uma
classe que não tenha um gerador especializado.

## Sintaxe

```bash
php artisan module-make:class <modulo> <nome> [--force]
```

## Opções e comportamento

O nome pode incluir subdiretórios/namespace, por exemplo `Billing/Calculator`.
`--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:class Billing Billing/Calculator
```

## Navegação

Voltar para [[Comandos-Artisan]].

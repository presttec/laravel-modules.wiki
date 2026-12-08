# `module-make:factory`

Cria uma factory Eloquent em `core/Database/Factories/`.

## Sintaxe

```bash
php artisan module-make:factory <modulo> <nome> [--model=<nome>] [--force]
```

## Opções e comportamento

O comando acrescenta o sufixo `Factory` ao nome quando necessário. `--model`
define o model associado; por padrão, o nome da factory determina o model.
`--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:factory Blog Post --model=Post
```

## Navegação

Voltar para [[Comandos-Artisan]].

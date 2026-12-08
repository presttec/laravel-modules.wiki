# `module-make:policy`

Cria uma policy em `core/Policies/`.

## Sintaxe

```bash
php artisan module-make:policy <modulo> <nome> [--model=<nome>] [--force]
```

## Opções e comportamento

`--model=<nome>` associa a policy ao model e seleciona o stub correspondente.
`--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:policy Blog PostPolicy --model=Post
```

## Navegação

Voltar para [[Comandos-Artisan]].

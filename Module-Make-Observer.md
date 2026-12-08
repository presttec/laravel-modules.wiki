# `module-make:observer`

Cria um observer em `core/Observers/`.

## Sintaxe

```bash
php artisan module-make:observer <modulo> <nome> [--model=<nome>] [--force]
```

## Opções e comportamento

`--model=<nome>` associa o observer ao model e seleciona o stub correspondente.
Quando há um provider em `Providers/`, o gerador também tenta registrar nele a
associação. `--force` permite substituir o arquivo do observer.

## Exemplo

```bash
php artisan module-make:observer Blog PostObserver --model=Post
```

## Navegação

Voltar para [[Comandos-Artisan]].

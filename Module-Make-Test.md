# `module-make:test`

Cria um teste em `core/Tests/`.

## Sintaxe

```bash
php artisan module-make:test <modulo> <nome> [--unit] [--force]
```

## Opções e comportamento

`--unit` seleciona o stub de teste unitário. Sem essa opção, usa o stub de teste
padrão. `--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:test Blog PostsTest --unit
```

## Navegação

Voltar para [[Comandos-Artisan]].

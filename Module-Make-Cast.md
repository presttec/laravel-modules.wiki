# `module-make:cast`

Cria uma classe de cast Eloquent em `core/Casts/`.

## Sintaxe

```bash
php artisan module-make:cast <modulo> <nome> [--inbound] [--force]
```

## Opções e comportamento

`--inbound` seleciona o stub de cast de entrada. Sem essa opção, é usado o stub
de cast padrão. `--force` permite substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:cast Blog Money --inbound
```

## Navegação

Voltar para [[Comandos-Artisan]].

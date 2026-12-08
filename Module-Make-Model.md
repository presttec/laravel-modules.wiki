# `module-make:model`

Cria um model Eloquent em `core/Models/`.

## Sintaxe

```bash
php artisan module-make:model <modulo> <nome> [--factory] [--pivot] [--table=<tabela>] [--force]
```

## Opções e comportamento

- `--factory`: gera também uma factory em `core/Database/Factories/` e conecta-a
  ao model.
- `--pivot`: seleciona o stub de model pivot.
- `--table=<tabela>`: define o nome da tabela no model.
- `--force`: permite substituir os arquivos gerados.

## Exemplos

```bash
php artisan module-make:model Blog Post --factory
php artisan module-make:model Blog Post --table=blog_posts
```

## Navegação

Voltar para [[Comandos-Artisan]].

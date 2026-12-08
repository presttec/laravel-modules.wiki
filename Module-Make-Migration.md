# `module-make:migration`

Cria uma migration nomeada em `database/migrations/` do módulo.

## Sintaxe

```bash
php artisan module-make:migration <modulo> <nome> [--create=<tabela>] [--table=<tabela>] [--force]
```

## Opções e comportamento

O nome é obrigatório. Use `--create` para uma tabela nova ou `--table` para
alterar uma tabela existente. Sem essas opções, o comando tenta inferir a tabela
a partir de nomes como `create_posts_table` ou `add_status_to_posts_table`.
`--force` permite substituir o arquivo se o timestamp e o nome coincidirem.

## Exemplos

```bash
php artisan module-make:migration Blog create_posts_table --create=posts
php artisan module-make:migration Blog add_status_to_posts_table --table=posts
```

## Navegação

Voltar para [[Comandos-Artisan]].

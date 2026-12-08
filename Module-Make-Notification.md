# `module-make:notification`

Cria uma notification em `core/Notifications/`.

## Sintaxe

```bash
php artisan module-make:notification <modulo> <nome> [--markdown] [--force]
```

`--markdown` seleciona o stub de notification Markdown e gera também uma view
complementar em `resources/views/mail/`. `--force` permite substituir os
arquivos gerados.

Exemplo:

```bash
php artisan module-make:notification Orders OrderShipped --markdown
```

Voltar para [[Comandos-Artisan]].

# `module:delete`

Exclui permanentemente o diretorio de um modulo e todos os arquivos dentro dele.

## Sintaxe

```bash
php artisan module:delete <name> [--force]
```

Sem `--force`, o comando pede confirmacao antes de excluir. Se a confirmacao for
recusada, informa que a operacao foi cancelada e nao altera os arquivos.

```bash
php artisan module:delete SalesAdmin
```

Use `--force` para ignorar a confirmacao:

```bash
php artisan module:delete SalesAdmin --force
```

Essa exclusao e permanente e o comando nao oferece restauracao. Se o modulo nao
existir ou nao puder ser removido, e exibido um erro.

Voltar para [[Comandos-Artisan]].

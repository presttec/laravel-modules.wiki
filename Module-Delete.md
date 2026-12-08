# `module:delete`

Exclui permanentemente o diretório de um módulo e todos os arquivos dentro dele.

> **Atenção:** a exclusão é irreversível. Faça backup dos arquivos que precisar
> preservar antes de executar o comando.

## Sintaxe

```bash
php artisan module:delete <name> [--force]
```

Sem `--force`, o comando pede confirmação antes de excluir. Se a confirmação
for recusada, informa que a operação foi cancelada e não altera os arquivos.

```bash
php artisan module:delete SalesAdmin
```

Use `--force` para ignorar a confirmacao:

```bash
php artisan module:delete SalesAdmin --force
```

Essa exclusão é permanente e o comando não oferece restauração. Se o módulo não
existir ou não puder ser removido, é exibido um erro.

## Navegação

Voltar para [[Comandos-Artisan]].

# `module:update`

Altera a descricao, renomeia um modulo ou faz as duas alteracoes.

## Sintaxe

```bash
php artisan module:update <name> [--new-name=<novo-nome>] [--description="..."]
```

Informe pelo menos uma das opcoes:

- `--new-name`: normaliza o novo nome e renomeia o diretorio do modulo. O destino
  nao pode existir. Se houver um arquivo de classe do modulo na raiz, o comando
  atualiza o nome da classe e seu namespace.
- `--description`: atualiza a descricao, limitada a 2000 caracteres. Para limpar
  a descricao, passe um valor vazio com `--description=""`.

Toda alteracao grava um novo `updated_at` no manifesto.

## Exemplos

```bash
php artisan module:update SalesAdmin --description="Sales tools"
php artisan module:update SalesAdmin --new-name=Sales
php artisan module:update SalesAdmin --new-name=Sales --description="Sales tools"
```

Sem nenhuma opcao, para um modulo inexistente ou quando o novo nome ja esta em
uso, o comando exibe um erro.

Voltar para [[Comandos-Artisan]].

# `module:update`

Altera a descrição, renomeia um módulo ou faz as duas alterações.

## Sintaxe

```bash
php artisan module:update <name> [--new-name=<novo-nome>] [--description="..."]
```

Informe pelo menos uma das opções:

- `--new-name`: normaliza o novo nome e renomeia o diretório do módulo. O destino
  não pode existir. Se houver um arquivo de classe do módulo na raiz, o comando
  atualiza o nome da classe e seu namespace.
- `--description`: atualiza a descrição, limitada a 2000 caracteres. Para limpar
  a descrição, passe um valor vazio com `--description=""`.

Toda alteração grava um novo `updated_at` no manifesto. O comando não atualiza
referências ao nome antigo em outros arquivos; revise imports e integrações após
renomear o módulo.

## Exemplos

```bash
php artisan module:update SalesAdmin --description="Sales tools"
php artisan module:update SalesAdmin --new-name=Sales
php artisan module:update SalesAdmin --new-name=Sales --description="Sales tools"
```

Sem nenhuma opção, para um módulo inexistente ou quando o novo nome já está em
uso, o comando exibe um erro.

## Navegação

Voltar para [[Comandos-Artisan]].

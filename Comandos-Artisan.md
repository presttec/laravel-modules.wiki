# Comandos Artisan

Os comandos abaixo sao registrados pelo `Modules\ModulesServiceProvider` e usam
o diretorio definido em `config/modules.php` (padrao: `modules/`).

## Regras gerais

- O nome deve comecar com uma letra e ter no maximo 80 caracteres, usando letras,
  numeros, hifens ou underscores.
- Hifens e underscores sao convertidos para o nome do diretorio em PascalCase.
  Por exemplo, `sales-admin` e `sales_admin` viram `SalesAdmin`.
- Descricoes podem ter ate 2000 caracteres.
- Os comandos de consulta leem o `module.json` de cada modulo. O manifesto deve
  ser JSON valido e conter `name` e `version`.

## `module:create`

```text
php artisan module:create <name> [--description="..."]
```

Cria um modulo novo. Se o diretorio configurado nao existir, ele e criado. O
comando nao sobrescreve um modulo existente.

O scaffold inclui o manifesto `module.json`, um provider, controllers e rotas
para os tipos Web, Client, Admin, Webhook e Api, estrutura de configuracao,
database, idiomas, testes e os arquivos iniciais de configuracao do modulo.
Quando usa o caminho padrao `modules/`, o pacote tambem prepara o registro do
provider e limpa o cache de rotas.

O manifesto inicial usa a versao `1.0.0`, habilita o modulo e as opcoes de
visibilidade padrao, e inclui datas de criacao e atualizacao.

```bash
php artisan module:create sales-admin --description="Sales administration"
```

O nome criado sera `SalesAdmin`. Um nome invalido, ou um modulo com esse nome
ja existente, resulta em erro.

## `module:list`

```text
php artisan module:list
```

Procura manifestos nas pastas de primeiro nivel do diretorio de modulos e lista
os resultados em ordem alfabetica, sem diferenciar maiusculas de minusculas. A
tabela mostra `Name`, `Version`, `Status` e `Description`; modulos desabilitados
tambem aparecem com status `Disabled`.

Se nenhum manifesto for encontrado, o comando informa `No modules found.`. Um
manifesto invalido interrompe a leitura e deve ser corrigido.

## `module:show`

```text
php artisan module:show <name>
```

Le o manifesto do modulo e mostra seus campos em uma tabela `Field` / `Value`.
Valores escalares sao exibidos como texto; valores nao escalares aparecem em
branco.

```bash
php artisan module:show SalesAdmin
```

Se o modulo nao existir, o comando informa o erro e termina com codigo diferente
de zero.

## `module:update`

```text
php artisan module:update <name> [--new-name=<novo-nome>] [--description="..."]
```

Atualiza a descricao, renomeia o modulo ou faz as duas alteracoes. E obrigatorio
informar `--new-name` ou `--description`.

- `--new-name`: normaliza o novo nome e renomeia o diretorio. O destino nao pode
  existir. Se houver um arquivo de classe do modulo na raiz, seu nome de classe
  e namespace tambem sao atualizados.
- `--description`: grava uma descricao de ate 2000 caracteres. Para limpar a
  descricao, passe um valor vazio, por exemplo `--description=""`.
- Toda atualizacao grava um novo `updated_at` no manifesto.

```bash
php artisan module:update SalesAdmin --description="Sales tools"
php artisan module:update SalesAdmin --new-name=Sales
```

Se o modulo nao for encontrado, ou se o novo nome ja estiver em uso, o comando
informa um erro.

## `module:enable`

```text
php artisan module:enable <name>
```

Define `enabled` como `true` no `module.json` e atualiza `updated_at`. Se o estado
mudar, o comando limpa o cache de rotas do Laravel. Os arquivos do modulo nao
sao recriados nem alterados.

```bash
php artisan module:enable SalesAdmin
```

## `module:disable`

```text
php artisan module:disable <name>
```

Define `enabled` como `false` no `module.json` e atualiza `updated_at`. Se o
estado mudar, o comando limpa o cache de rotas. O diretorio e os arquivos do
modulo permanecem no disco.

```bash
php artisan module:disable SalesAdmin
```

## `module:delete`

```text
php artisan module:delete <name> [--force]
```

Exclui permanentemente o diretorio do modulo e todo o seu conteudo. Sem
`--force`, solicita confirmacao interativa. Se a confirmacao for recusada, a
exclusao e cancelada sem alterar os arquivos.

```bash
php artisan module:delete SalesAdmin
php artisan module:delete SalesAdmin --force
```

Use `--force` somente quando tiver certeza: ele ignora a confirmacao e nao ha
opcao de restauracao oferecida pelo comando. Um nome inexistente resulta em
erro.

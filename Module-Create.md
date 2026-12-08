# `module:create`

Cria a estrutura inicial de um modulo no diretorio configurado em
`config/modules.php` (por padrao, `modules/`).

## Sintaxe

```bash
php artisan module:create <name> [--description="..."]
```

- `name` e obrigatorio.
- `--description` e opcional e aceita ate 2000 caracteres.
- O nome deve comecar com uma letra e ter no maximo 80 caracteres. Letras,
  numeros, hifens e underscores sao aceitos.
- Hifens e underscores sao convertidos para PascalCase. Por exemplo,
  `sales-admin` cria o modulo `SalesAdmin`.

## O que e criado

O comando cria o diretorio do modulo, o manifesto `module.json`, um provider,
controllers e rotas para Web, Client, Admin, Webhook e Api, alem das estruturas
iniciais de configuracao, database, idiomas, testes e configuracao do modulo.

O manifesto inicial inclui:

- `name` normalizado e `description`;
- `version` igual a `1.0.0`;
- `enabled` igual a `true`;
- opcoes de visibilidade habilitadas e icone padrao;
- `created_at` e `updated_at`.

Quando o diretorio configurado e o `modules/` padrao do aplicativo, o comando
registra o provider gerado e limpa o cache de rotas.

## Exemplos

```bash
php artisan module:create Blog
php artisan module:create sales-admin --description="Sales administration"
```

Um nome invalido ou um modulo ja existente gera erro; o comando nao sobrescreve
o diretorio existente.

Voltar para [[Comandos-Artisan]].

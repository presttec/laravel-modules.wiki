# `module:create`

Cria a estrutura inicial de um módulo em `base_path('modules')`.

## Sintaxe

```bash
php artisan module:create <name> [--description="..."]
```

- `name` é obrigatório.
- `--description` é opcional e aceita até 2000 caracteres.
- O nome deve começar com uma letra e ter no máximo 80 caracteres. Letras,
  números, hífens e underscores são aceitos.
- Hífens e underscores são convertidos para PascalCase. Por exemplo,
  `sales-admin` cria o módulo `SalesAdmin`.

## O que é criado

O comando cria o diretório do módulo, o manifesto `module.json`, um provider,
controllers, arquivos de rotas e estruturas iniciais de configuração, database,
idiomas e testes.

O manifesto inicial inclui:

- `name` normalizado e `description`;
- `version` igual a `1.0.0`;
- `enabled` igual a `true`;
- opções de visibilidade habilitadas e ícone padrão;
- `created_at` e `updated_at`.

Ao criar o módulo no diretório padrão da aplicação, o comando registra o
provider gerado e limpa o cache de rotas.

## Exemplos

```bash
php artisan module:create Blog
php artisan module:create sales-admin --description="Sales administration"
```

Um nome inválido ou um módulo já existente gera erro; o comando não sobrescreve
o diretório existente.

## Navegação

Voltar para [[Comandos-Artisan]].

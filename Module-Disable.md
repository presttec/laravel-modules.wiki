# `module:disable`

Desabilita um módulo sem apagar seu diretório ou arquivos.

## Sintaxe

```bash
php artisan module:disable <name>
```

O comando grava `enabled: false` em `module.json` e atualiza `updated_at`. Se o
estado mudar, limpa o cache de rotas do Laravel para que o próximo carregamento
considere a desativação.

```bash
php artisan module:disable SalesAdmin
```

Se o módulo não existir, o comando informa o erro e retorna um código diferente
de zero.

## Navegação

Voltar para [[Comandos-Artisan]].

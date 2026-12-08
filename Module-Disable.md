# `module:disable`

Desabilita um modulo sem apagar seu diretorio ou arquivos.

## Sintaxe

```bash
php artisan module:disable <name>
```

O comando grava `enabled: false` em `module.json` e atualiza `updated_at`. Se o
estado mudar, limpa o cache de rotas do Laravel.

```bash
php artisan module:disable SalesAdmin
```

Se o modulo nao existir, o comando informa o erro e retorna um codigo diferente
de zero.

Voltar para [[Comandos-Artisan]].

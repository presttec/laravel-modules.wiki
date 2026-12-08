# `module:enable`

Habilita um modulo sem recriar ou remover seus arquivos.

## Sintaxe

```bash
php artisan module:enable <name>
```

O comando grava `enabled: true` em `module.json` e atualiza `updated_at`. Se o
estado mudar, limpa o cache de rotas do Laravel.

```bash
php artisan module:enable SalesAdmin
```

Se o modulo nao existir, o comando informa o erro e retorna um codigo diferente
de zero.

Voltar para [[Comandos-Artisan]].

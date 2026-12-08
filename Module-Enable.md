# `module:enable`

Habilita um módulo sem recriar ou remover seus arquivos.

## Sintaxe

```bash
php artisan module:enable <name>
```

O comando grava `enabled: true` em `module.json` e atualiza `updated_at`. Se o
estado mudar, limpa o cache de rotas do Laravel para que o próximo carregamento
considere a ativação.

```bash
php artisan module:enable SalesAdmin
```

Se o módulo não existir, o comando informa o erro e retorna um código diferente
de zero.

## Navegação

Voltar para [[Comandos-Artisan]].

# `module:show`

Exibe os dados do manifesto de um modulo.

## Sintaxe

```bash
php artisan module:show <name>
```

O nome e obrigatorio. A saida e uma tabela `Field` / `Value` com os campos do
`module.json`. Valores escalares sao convertidos para texto; valores nao
escalares aparecem em branco.

```bash
php artisan module:show SalesAdmin
```

Se o modulo nao existir, o comando exibe uma mensagem de erro e retorna um
codigo diferente de zero. Um manifesto invalido tambem impede a consulta.

Voltar para [[Comandos-Artisan]].

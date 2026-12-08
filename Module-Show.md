# `module:show`

Exibe os dados do manifesto de um módulo.

## Sintaxe

```bash
php artisan module:show <name>
```

O nome é obrigatório. A saída é uma tabela `Field` / `Value` com os campos do
`module.json`. Valores escalares são convertidos para texto; valores não
escalares aparecem em branco.

```bash
php artisan module:show SalesAdmin
```

Se o módulo não existir, o comando exibe uma mensagem de erro e retorna um
código diferente de zero. Um manifesto inválido também impede a consulta.

## Navegação

Voltar para [[Comandos-Artisan]].

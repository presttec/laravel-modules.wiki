# `module-make:mail`

Cria uma classe Mailable em `core/Mail/` e sua view complementar em
`resources/views/emails/`.

## Sintaxe

```bash
php artisan module-make:mail <modulo> <nome> [--markdown] [--force]
```

## Opções e comportamento

`--markdown` seleciona o stub de Mailable Markdown. `--force` permite
substituir a classe e a view geradas.

## Exemplo

```bash
php artisan module-make:mail Orders OrderReceipt --markdown
```

## Navegação

Voltar para [[Comandos-Artisan]].

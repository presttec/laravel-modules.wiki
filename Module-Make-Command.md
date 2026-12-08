# `module-make:command`

Cria um comando Artisan em `core/Console/Commands/`.

## Sintaxe

```bash
php artisan module-make:command <modulo> <nome> [--force]
```

O nome do comando gerado segue o formato
`modules:<modulo-em-kebab-case>:<nome-em-kebab-case>`. `--force` permite
substituir um arquivo existente.

Exemplo:

```bash
php artisan module-make:command Blog SendDigest
```

Voltar para [[Comandos-Artisan]].

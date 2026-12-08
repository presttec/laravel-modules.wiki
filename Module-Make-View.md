# `module-make:view`

Cria um arquivo de view em `resources/views/` dentro do módulo.

## Sintaxe

```bash
php artisan module-make:view <modulo> <nome> [--extension=<extensao>] [--force]
```

## Opções e comportamento

Por padrão, a extensão é `blade.php`. O nome aceita diretórios separados por
ponto ou `/`; a extensão informada é acrescentada ao nome do arquivo. `--force`
permite substituir uma view existente.

## Exemplos

```bash
php artisan module-make:view Blog posts.index
php artisan module-make:view Blog reports.summary --extension=php
```

## Navegação

Voltar para [[Comandos-Artisan]].

# `module-make:provider`

Cria um service provider em `Providers/` na raiz do módulo.

## Sintaxe

```bash
php artisan module-make:provider <modulo> <nome> [--force]
```

## Opções e comportamento

Além do arquivo, o comando registra a classe gerada em
`bootstrap/providers.php` (mecanismo de registro do Laravel 11+). Em versões
anteriores, confira e registre o provider manualmente. `--force` permite
substituir um arquivo existente.

## Exemplo

```bash
php artisan module-make:provider Blog SearchServiceProvider
```

## Navegação

Voltar para [[Comandos-Artisan]].

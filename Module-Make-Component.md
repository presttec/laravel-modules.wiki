# `module-make:component`

Cria uma classe de componente Blade em `core/View/Components/` e sua view
complementar em `resources/views/components/`.

## Sintaxe

```bash
php artisan module-make:component <modulo> <nome> [--force]
```

## Opções e comportamento

O componente aponta para a view namespaced do módulo. `--force` permite
substituir os arquivos gerados.

## Exemplo

```bash
php artisan module-make:component Blog Alert
```

## Navegação

Voltar para [[Comandos-Artisan]].

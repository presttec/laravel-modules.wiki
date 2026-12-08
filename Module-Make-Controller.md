# `module-make:controller`

Cria um controller em `core/Http/Controllers/`.

## Sintaxe

```bash
php artisan module-make:controller <modulo> <nome> [opções]
```

## Opções e comportamento

### Opções

- `--api`: usa o stub de controller para API.
- `--invokable`: usa o stub de ação única.
- `--model=<nome>`: associa o controller a um model; também gera requests
  `Store<Model>Request` e `Update<Model>Request`.
- `--resource`: seleciona o stub resource quando não há uma variante mais
  específica selecionada.
- `--singleton`: usa o stub de controller singleton.
- `--force`: permite substituir os arquivos gerados.

## Exemplos

```bash
php artisan module-make:controller Blog Admin/PostsController --api --model=Post
php artisan module-make:controller Blog HealthController --invokable
```

## Navegação

Voltar para [[Comandos-Artisan]].

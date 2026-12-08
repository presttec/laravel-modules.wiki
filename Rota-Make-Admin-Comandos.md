# POST /admin/make/commands/{slug}

Enfileira a execução de um comando permitido e redireciona ao painel
administrativo. O `{slug}` é o slug do comando: por exemplo,
`make-class` corresponde a `make:class` e `module-make-model` corresponde a
`module-make:model`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| Nome da rota | `modules.make.admin.commands.{slug}` |
| Middleware | `web`, `auth`, `admin`, `throttle:10,1` |
| Método do formulário | `POST` com token CSRF |
| Sucesso | Redireciona para `/admin/make` e mostra o ID do job enfileirado |

## Envio de argumentos

Envie os argumentos do Artisan dentro de `arguments`, usando seus nomes como
chaves:

```text
arguments[name]=ExampleClass
```

Os argumentos variam conforme o comando e podem ser conferidos no painel
administrativo ou em `php artisan help <comando>`. Para comandos
`module-make:*`, informe o módulo e o nome exigidos pelo gerador. Os comandos
são validados contra a lista permitida antes de serem enfileirados.

## Navegação

Voltar para [[Home]].

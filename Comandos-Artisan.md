# Comandos Artisan

O provider do pacote registra estes comandos:

| Comando | Descricao |
| --- | --- |
| `php artisan module:list` | Lista nome, versao, status e descricao dos modulos. |
| `php artisan module:show {name}` | Exibe os dados do manifesto do modulo. |
| `php artisan module:create {name} {--description=}` | Cria a estrutura inicial e os arquivos de rotas do modulo. |
| `php artisan module:update {name} {--new-name=} {--description=}` | Atualiza a descricao e/ou renomeia o modulo. Informe pelo menos uma opcao. |
| `php artisan module:enable {name}` | Habilita o modulo. |
| `php artisan module:disable {name}` | Desabilita o modulo. |
| `php artisan module:delete {name} {--force}` | Exclui permanentemente o modulo e seus arquivos. Sem `--force`, pede confirmacao. |

## Exemplos

```bash
php artisan module:create Blog --description="Blog management"
php artisan module:update Blog --description="Content publishing"
php artisan module:enable Blog
php artisan module:show Blog
php artisan module:list
```

`module:delete` remove permanentemente todos os arquivos do modulo. Use
`--force` somente quando quiser ignorar a confirmacao interativa.

# Comandos Artisan

Os comandos são registrados por `Modules\ModulesServiceProvider`. Os comandos
de gerenciamento usam `base_path('modules')` e procuram `module.json` em cada
diretório de módulo.

## Regras gerais

- O nome começa com uma letra, aceita letras, números, hífens e underscores e
  tem no máximo 80 caracteres.
- Hífens e underscores são convertidos para PascalCase. Por exemplo,
  `sales-admin` vira `SalesAdmin`.
- A descrição pode ter até 2000 caracteres.
- Os manifestos precisam ser JSON válido e conter `name` e `version`.

## Gerenciamento de módulos

| Comando | Documentação |
| --- | --- |
| `module:create` | [Criar um módulo](Module-Create) |
| `module:list` | [Listar módulos](Module-List) |
| `module:show` | [Exibir detalhes](Module-Show) |
| `module:update` | [Atualizar ou renomear](Module-Update) |
| `module:enable` | [Habilitar](Module-Enable) |
| `module:disable` | [Desabilitar](Module-Disable) |
| `module:delete` | [Excluir](Module-Delete) |

## Geradores `module-make:*`

Os 31 geradores criam arquivos dentro de um módulo existente em
`base_path('modules/<Modulo>')`. A forma geral é:

```bash
php artisan module-make:<tipo> <modulo> [nome] [opções]
```

O módulo deve ter um `module.json` válido, com `name` correspondente ao nome do
módulo. Embora o argumento `name` apareça como opcional na assinatura Artisan,
ele é obrigatório para todos os geradores.

Todos aceitam `--force` para substituir arquivos gerados existentes. Nomes de
classes aceitam segmentos de namespace separados por `/` ou `\`. Para conferir
as opções do Artisan:

```bash
php artisan help module-make:model
```

### Referência por comando

| Comando | Documentação |
| --- | --- |
| `module-make:cast` | [Cast](Module-Make-Cast) |
| `module-make:channel` | [Channel](Module-Make-Channel) |
| `module-make:class` | [Classe](Module-Make-Class) |
| `module-make:command` | [Command](Module-Make-Command) |
| `module-make:component` | [Componente Blade](Module-Make-Component) |
| `module-make:controller` | [Controller](Module-Make-Controller) |
| `module-make:enum` | [Enum](Module-Make-Enum) |
| `module-make:event` | [Event](Module-Make-Event) |
| `module-make:exception` | [Exception](Module-Make-Exception) |
| `module-make:factory` | [Factory](Module-Make-Factory) |
| `module-make:interface` | [Interface](Module-Make-Interface) |
| `module-make:job` | [Job](Module-Make-Job) |
| `module-make:job-middleware` | [Middleware de job](Module-Make-Job-Middleware) |
| `module-make:listener` | [Listener](Module-Make-Listener) |
| `module-make:mail` | [Mail](Module-Make-Mail) |
| `module-make:middleware` | [Middleware HTTP](Module-Make-Middleware) |
| `module-make:migration` | [Migration nomeada](Module-Make-Migration) |
| `module-make:model` | [Model](Module-Make-Model) |
| `module-make:notification` | [Notification](Module-Make-Notification) |
| `module-make:observer` | [Observer](Module-Make-Observer) |
| `module-make:policy` | [Policy](Module-Make-Policy) |
| `module-make:provider` | [Service provider](Module-Make-Provider) |
| `module-make:request` | [Form request](Module-Make-Request) |
| `module-make:resource` | [API resource](Module-Make-Resource) |
| `module-make:rule` | [Validation rule](Module-Make-Rule) |
| `module-make:scope` | [Eloquent scope](Module-Make-Scope) |
| `module-make:seeder` | [Seeder](Module-Make-Seeder) |
| `module-make:service` | [Service](Module-Make-Service) |
| `module-make:test` | [Test](Module-Make-Test) |
| `module-make:trait` | [Trait](Module-Make-Trait) |
| `module-make:view` | [View Blade](Module-Make-View) |

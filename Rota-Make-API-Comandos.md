# Rotas POST de comandos da API

O catálogo expõe 62 rotas: 31 comandos `make:*` e 31 `module-make:*`.
Comandos terminados em `-table` não são expostos por estas rotas.

Cada página lista os argumentos e as opções CLI do comando. As opções variam
conforme a versão do Laravel; confirme-as com `php artisan help <comando>`.
Elas são documentadas para referência no terminal, mas não são aceitas nos
pedidos HTTP: a API recebe somente `arguments`.

## Comandos `make:*`
- `make:cast` — `POST /api/make/commands/make-cast` — [Documentação](Rota-Make-API-Make-Cast)
- `make:channel` — `POST /api/make/commands/make-channel` — [Documentação](Rota-Make-API-Make-Channel)
- `make:class` — `POST /api/make/commands/make-class` — [Documentação](Rota-Make-API-Make-Class)
- `make:command` — `POST /api/make/commands/make-command` — [Documentação](Rota-Make-API-Make-Command)
- `make:component` — `POST /api/make/commands/make-component` — [Documentação](Rota-Make-API-Make-Component)
- `make:controller` — `POST /api/make/commands/make-controller` — [Documentação](Rota-Make-API-Make-Controller)
- `make:enum` — `POST /api/make/commands/make-enum` — [Documentação](Rota-Make-API-Make-Enum)
- `make:event` — `POST /api/make/commands/make-event` — [Documentação](Rota-Make-API-Make-Event)
- `make:exception` — `POST /api/make/commands/make-exception` — [Documentação](Rota-Make-API-Make-Exception)
- `make:factory` — `POST /api/make/commands/make-factory` — [Documentação](Rota-Make-API-Make-Factory)
- `make:interface` — `POST /api/make/commands/make-interface` — [Documentação](Rota-Make-API-Make-Interface)
- `make:job` — `POST /api/make/commands/make-job` — [Documentação](Rota-Make-API-Make-Job)
- `make:job-middleware` — `POST /api/make/commands/make-job-middleware` — [Documentação](Rota-Make-API-Make-Job-Middleware)
- `make:listener` — `POST /api/make/commands/make-listener` — [Documentação](Rota-Make-API-Make-Listener)
- `make:mail` — `POST /api/make/commands/make-mail` — [Documentação](Rota-Make-API-Make-Mail)
- `make:middleware` — `POST /api/make/commands/make-middleware` — [Documentação](Rota-Make-API-Make-Middleware)
- `make:migration` — `POST /api/make/commands/make-migration` — [Documentação](Rota-Make-API-Make-Migration)
- `make:model` — `POST /api/make/commands/make-model` — [Documentação](Rota-Make-API-Make-Model)
- `make:notification` — `POST /api/make/commands/make-notification` — [Documentação](Rota-Make-API-Make-Notification)
- `make:observer` — `POST /api/make/commands/make-observer` — [Documentação](Rota-Make-API-Make-Observer)
- `make:policy` — `POST /api/make/commands/make-policy` — [Documentação](Rota-Make-API-Make-Policy)
- `make:provider` — `POST /api/make/commands/make-provider` — [Documentação](Rota-Make-API-Make-Provider)
- `make:request` — `POST /api/make/commands/make-request` — [Documentação](Rota-Make-API-Make-Request)
- `make:resource` — `POST /api/make/commands/make-resource` — [Documentação](Rota-Make-API-Make-Resource)
- `make:rule` — `POST /api/make/commands/make-rule` — [Documentação](Rota-Make-API-Make-Rule)
- `make:scope` — `POST /api/make/commands/make-scope` — [Documentação](Rota-Make-API-Make-Scope)
- `make:seeder` — `POST /api/make/commands/make-seeder` — [Documentação](Rota-Make-API-Make-Seeder)
- `make:service` — `POST /api/make/commands/make-service` — [Documentação](Rota-Make-API-Make-Service)
- `make:test` — `POST /api/make/commands/make-test` — [Documentação](Rota-Make-API-Make-Test)
- `make:trait` — `POST /api/make/commands/make-trait` — [Documentação](Rota-Make-API-Make-Trait)
- `make:view` — `POST /api/make/commands/make-view` — [Documentação](Rota-Make-API-Make-View)

## Comandos `module-make:*`
- `module-make:cast` — `POST /api/make/commands/module-make-cast` — [Documentação](Rota-Make-API-Module-Make-Cast)
- `module-make:channel` — `POST /api/make/commands/module-make-channel` — [Documentação](Rota-Make-API-Module-Make-Channel)
- `module-make:class` — `POST /api/make/commands/module-make-class` — [Documentação](Rota-Make-API-Module-Make-Class)
- `module-make:command` — `POST /api/make/commands/module-make-command` — [Documentação](Rota-Make-API-Module-Make-Command)
- `module-make:component` — `POST /api/make/commands/module-make-component` — [Documentação](Rota-Make-API-Module-Make-Component)
- `module-make:controller` — `POST /api/make/commands/module-make-controller` — [Documentação](Rota-Make-API-Module-Make-Controller)
- `module-make:enum` — `POST /api/make/commands/module-make-enum` — [Documentação](Rota-Make-API-Module-Make-Enum)
- `module-make:event` — `POST /api/make/commands/module-make-event` — [Documentação](Rota-Make-API-Module-Make-Event)
- `module-make:exception` — `POST /api/make/commands/module-make-exception` — [Documentação](Rota-Make-API-Module-Make-Exception)
- `module-make:factory` — `POST /api/make/commands/module-make-factory` — [Documentação](Rota-Make-API-Module-Make-Factory)
- `module-make:interface` — `POST /api/make/commands/module-make-interface` — [Documentação](Rota-Make-API-Module-Make-Interface)
- `module-make:job` — `POST /api/make/commands/module-make-job` — [Documentação](Rota-Make-API-Module-Make-Job)
- `module-make:job-middleware` — `POST /api/make/commands/module-make-job-middleware` — [Documentação](Rota-Make-API-Module-Make-Job-Middleware)
- `module-make:listener` — `POST /api/make/commands/module-make-listener` — [Documentação](Rota-Make-API-Module-Make-Listener)
- `module-make:mail` — `POST /api/make/commands/module-make-mail` — [Documentação](Rota-Make-API-Module-Make-Mail)
- `module-make:middleware` — `POST /api/make/commands/module-make-middleware` — [Documentação](Rota-Make-API-Module-Make-Middleware)
- `module-make:migration` — `POST /api/make/commands/module-make-migration` — [Documentação](Rota-Make-API-Module-Make-Migration)
- `module-make:model` — `POST /api/make/commands/module-make-model` — [Documentação](Rota-Make-API-Module-Make-Model)
- `module-make:notification` — `POST /api/make/commands/module-make-notification` — [Documentação](Rota-Make-API-Module-Make-Notification)
- `module-make:observer` — `POST /api/make/commands/module-make-observer` — [Documentação](Rota-Make-API-Module-Make-Observer)
- `module-make:policy` — `POST /api/make/commands/module-make-policy` — [Documentação](Rota-Make-API-Module-Make-Policy)
- `module-make:provider` — `POST /api/make/commands/module-make-provider` — [Documentação](Rota-Make-API-Module-Make-Provider)
- `module-make:request` — `POST /api/make/commands/module-make-request` — [Documentação](Rota-Make-API-Module-Make-Request)
- `module-make:resource` — `POST /api/make/commands/module-make-resource` — [Documentação](Rota-Make-API-Module-Make-Resource)
- `module-make:rule` — `POST /api/make/commands/module-make-rule` — [Documentação](Rota-Make-API-Module-Make-Rule)
- `module-make:scope` — `POST /api/make/commands/module-make-scope` — [Documentação](Rota-Make-API-Module-Make-Scope)
- `module-make:seeder` — `POST /api/make/commands/module-make-seeder` — [Documentação](Rota-Make-API-Module-Make-Seeder)
- `module-make:service` — `POST /api/make/commands/module-make-service` — [Documentação](Rota-Make-API-Module-Make-Service)
- `module-make:test` — `POST /api/make/commands/module-make-test` — [Documentação](Rota-Make-API-Module-Make-Test)
- `module-make:trait` — `POST /api/make/commands/module-make-trait` — [Documentação](Rota-Make-API-Module-Make-Trait)
- `module-make:view` — `POST /api/make/commands/module-make-view` — [Documentação](Rota-Make-API-Module-Make-View)

## Navegação

- [[Rota-Make-API]]
- [[Home]]

# POST /api/make/commands/make-model

Enfileira a execução do comando Artisan `make:model`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-model` |
| Nome da rota | `modules.make.api.commands.make-model` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Requisição

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the model |

## Resposta

A execução é enfileirada e a resposta é HTTP `202 Accepted` com `success: true`,
`message: Command queued.` e o identificador `data.job_id`. A API exige
acesso administrativo e limita este endpoint a 10 requisições por minuto.

## Opções do comando Artisan (CLI; não aceitas pela API)

A rota não aceita um campo `options`. As opções abaixo pertencem ao comando
Artisan, mas não podem ser enviadas nesta requisição; campos superiores a
`arguments` são rejeitados.

| Opção | Atalho | Padrão | Descrição |
| --- | --- | --- | --- |
| `--all` | -a | false | Generate a migration, seeder, factory, policy, resource controller, and form request classes for the model |
| `--controller` | -c | false | Create a new controller for the model |
| `--factory` | -f | false | Create a new factory for the model |
| `--force` | — | false | Create the class even if the model already exists |
| `--migration` | -m | false | Create a new migration file for the model |
| `--morph-pivot` | — | false | Indicates if the generated model should be a custom polymorphic intermediate table model |
| `--policy` | — | false | Create a new policy for the model |
| `--seed` | -s | false | Create a new seeder for the model |
| `--pivot` | -p | false | Indicates if the generated model should be a custom intermediate table model |
| `--resource` | -r | false | Indicates if the generated controller should be a resource controller |
| `--api` | — | false | Indicates if the generated controller should be an API resource controller |
| `--requests` | -R | false | Create new form request classes and use them in the resource controller |
| `--test` | — | false | Generate an accompanying Test test for the Model |
| `--pest` | — | false | Generate an accompanying Pest test for the Model |
| `--phpunit` | — | false | Generate an accompanying PHPUnit test for the Model |

## Navegação

Voltar para [[Rota-Make-API-Comandos]].

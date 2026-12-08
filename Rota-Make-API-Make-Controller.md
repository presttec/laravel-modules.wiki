# POST /api/make/commands/make-controller

Enfileira a execução do comando Artisan `make:controller`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-controller` |
| Nome da rota | `modules.make.api.commands.make-controller` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Requisição

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the controller |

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
| `--api` | — | false | Exclude the create and edit methods from the controller |
| `--type=<valor>` | — | — | Manually specify the controller stub file to use |
| `--force` | — | false | Create the class even if the controller already exists |
| `--invokable` | -i | false | Generate a single method, invokable controller class |
| `--model[=<valor>]` | -m | — | Generate a resource controller for the given model |
| `--parent[=<valor>]` | -p | — | Generate a nested resource controller class |
| `--resource` | -r | false | Generate a resource controller class |
| `--requests` | -R | false | Generate FormRequest classes for store and update |
| `--singleton` | -s | false | Generate a singleton resource controller class |
| `--creatable` | — | false | Indicate that a singleton resource should be creatable |
| `--test` | — | false | Generate an accompanying Test test for the Controller |
| `--pest` | — | false | Generate an accompanying Pest test for the Controller |
| `--phpunit` | — | false | Generate an accompanying PHPUnit test for the Controller |

## Navegação

Voltar para [[Rota-Make-API-Comandos]].

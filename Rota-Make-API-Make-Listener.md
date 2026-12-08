# POST /api/make/commands/make-listener

Enfileira a execução do comando Artisan `make:listener`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-listener` |
| Nome da rota | `modules.make.api.commands.make-listener` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Requisição

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the listener |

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
| `--event[=<valor>]` | -e | — | The event class being listened for |
| `--force` | -f | false | Create the class even if the listener already exists |
| `--queued` | — | false | Indicates the event listener should be queued |
| `--test` | — | false | Generate an accompanying Test test for the Listener |
| `--pest` | — | false | Generate an accompanying Pest test for the Listener |
| `--phpunit` | — | false | Generate an accompanying PHPUnit test for the Listener |

## Navegação

Voltar para [[Rota-Make-API-Comandos]].

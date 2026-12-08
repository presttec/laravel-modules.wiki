# POST /api/make/commands/make-mail

Enfileira a execução do comando Artisan `make:mail`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-mail` |
| Nome da rota | `modules.make.api.commands.make-mail` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Requisição

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the mailable |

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
| `--force` | -f | false | Create the class even if the mailable already exists |
| `--markdown[=<valor>]` | -m | false | Create a new Markdown template for the mailable |
| `--view[=<valor>]` | — | false | Create a new Blade template for the mailable |
| `--test` | — | false | Generate an accompanying Test test for the Mailable |
| `--pest` | — | false | Generate an accompanying Pest test for the Mailable |
| `--phpunit` | — | false | Generate an accompanying PHPUnit test for the Mailable |

## Navegação

Voltar para [[Rota-Make-API-Comandos]].

# POST /api/make/commands/make-component

Enfileira a execução do comando Artisan `make:component`.

## Dados da rota

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-component` |
| Nome da rota | `modules.make.api.commands.make-component` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Requisição

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the component |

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
| `--inline` | — | false | Create a component that renders an inline view |
| `--view` | — | false | Create an anonymous component with only a view |
| `--path=<valor>` | — | — | The location where the component view should be created |
| `--force` | -f | false | Create the class even if the component already exists |
| `--test` | — | false | Generate an accompanying Test test for the Component |
| `--pest` | — | false | Generate an accompanying Pest test for the Component |
| `--phpunit` | — | false | Generate an accompanying PHPUnit test for the Component |

## Navegação

Voltar para [[Rota-Make-API-Comandos]].

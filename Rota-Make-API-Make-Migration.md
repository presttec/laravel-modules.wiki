# POST /api/make/commands/make-migration

Enfileira a execução do comando Artisan `make:migration`.

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/make-migration` |
| Nome da rota | `modules.make.api.commands.make-migration` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

## Campos e argumentos aceitos pela API

O corpo aceita somente o objeto `arguments`. Ele pode ser omitido quando o
comando não exigir argumentos; cada valor enviado deve ser uma string não vazia
de até 128 caracteres, com no máximo 10 argumentos.

| Campo | Obrigatório | Padrão | Descrição |
| --- | --- | --- | --- |
| `name` | Sim | — | The name of the migration |

## Opções Artisan disponíveis no CLI (não aceitas por esta API)

A rota não aceita um campo `options`. As opções abaixo pertencem ao comando
Artisan, mas não podem ser enviadas nesta requisição; campos superiores a
`arguments` são rejeitados.

| Opção | Atalho | Padrão | Descrição |
| --- | --- | --- | --- |
| `--create[=<valor>]` | — | — | The table to be created |
| `--table[=<valor>]` | — | — | The table to migrate |
| `--path[=<valor>]` | — | — | The location where the migration file should be created |
| `--realpath` | — | false | Indicate any provided migration file paths are pre-resolved absolute paths |
| `--fullpath` | — | false | Output the full path of the migration (Deprecated) |

A execução é enfileirada e a resposta é HTTP `202 Accepted` com `success: true`,
`message: Command queued.` e o identificador `data.job_id`. A API exige
acesso administrativo e limita este endpoint a 10 requisições por minuto.

Voltar para [[Rota-Make-API-Comandos]].
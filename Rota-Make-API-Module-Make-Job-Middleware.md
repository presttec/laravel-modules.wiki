# POST /api/make/commands/module-make-job-middleware

Enfileira a execução do comando Artisan `module-make:job-middleware`.

| Propriedade | Valor |
| --- | --- |
| URL | `/api/make/commands/module-make-job-middleware` |
| Nome da rota | `modules.make.api.commands.module-make-job-middleware` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Método e formato | `POST` com JSON |
| Sucesso | HTTP `202 Accepted` |

Envie os argumentos do comando no objeto JSON `arguments`. Consulte
[`GET /api/make`](Rota-Make-API) para ver os nomes e os requisitos dos
argumentos deste comando.

Cada valor deve ser uma string não vazia de até 128 caracteres; o objeto pode
conter até 10 argumentos. Para este comando `module-make:*`, informe `module` (um módulo existente) e `name` (nome do artefato).

A resposta inclui `success: true`, a mensagem `Command queued.` e o identificador
`data.job_id` do job enfileirado. O comando é executado em segundo plano.

A API exige acesso administrativo e limita este endpoint a 10 requisições por
minuto.

Voltar para [[Rota-Make-API-Comandos]].
# POST /api/make/commands/{slug}

Enfileira a execução de um comando permitido e retorna o identificador do job.
O `{slug}` é o slug do comando; por exemplo, `module-make-model` representa
`module-make:model`.

| Propriedade | Valor |
| --- | --- |
| Nome da rota | `modules.make.api.commands.{slug}` |
| Middleware | `api`, `admin`, `throttle:10,1` |
| Formato | JSON |
| Sucesso | HTTP `202 Accepted` |

Envie um objeto JSON com os argumentos do Artisan:

```json
{
  "arguments": {
    "module": "Blog",
    "name": "Post"
  }
}
```

`arguments` é opcional, mas deve ser um objeto com no máximo 10 argumentos.
Cada valor deve ser uma string não vazia de até 128 caracteres; os argumentos
obrigatórios dependem do comando. Para `module-make:*`, o módulo precisa
existir e o nome do artefato é obrigatório.

Resposta aceita:

```json
{
  "success": true,
  "message": "Command queued.",
  "data": {
    "job_id": "uuid"
  }
}
```

Este endpoint exige acesso administrativo e aplica limite de 10 requisições
por minuto.

Voltar para [[Home]].

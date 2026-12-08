# `module:list`

Lista os módulos encontrados em `base_path('modules')`.

## Sintaxe

```bash
php artisan module:list
```

O catálogo procura `module.json` nas pastas de primeiro nível do diretório de
módulos. Os resultados são ordenados pelo nome, sem diferenciar maiúsculas de
minúsculas. Módulos habilitados e desabilitados aparecem na listagem.

A tabela exibe:

| Coluna | Origem |
| --- | --- |
| `Name` | Nome no manifesto |
| `Version` | Versão no manifesto |
| `Status` | `Enabled` ou `Disabled` |
| `Description` | Descrição, quando definida |

Se nenhum manifesto for encontrado, o comando informa `No modules found.`.
Manifestos com JSON inválido ou sem os campos obrigatórios `name` e `version`
impedem a leitura e precisam ser corrigidos.

## Navegação

Voltar para [[Comandos-Artisan]].

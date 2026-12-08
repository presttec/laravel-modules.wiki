# `module:list`

Lista os modulos encontrados no diretorio configurado em `config/modules.php`.

## Sintaxe

```bash
php artisan module:list
```

O catalogo procura `module.json` nas pastas de primeiro nivel do diretorio de
modulos. Os resultados sao ordenados pelo nome, sem diferenciar maiusculas de
minusculas. Modulos habilitados e desabilitados aparecem na listagem.

A tabela exibe:

| Coluna | Origem |
| --- | --- |
| `Name` | Nome no manifesto |
| `Version` | Versao no manifesto |
| `Status` | `Enabled` ou `Disabled` |
| `Description` | Descricao, quando definida |

Se nenhum manifesto for encontrado, o comando informa `No modules found.`.
Manifestos com JSON invalido ou sem os campos obrigatorios `name` e `version`
impedem a leitura e precisam ser corrigidos.

Voltar para [[Comandos-Artisan]].

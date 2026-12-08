# Comandos Artisan

Os comandos sao registrados por `Modules\ModulesServiceProvider` e usam o
diretorio configurado em `config/modules.php` (padrao: `modules/`).

## Regras gerais

- O nome comeca com uma letra, aceita letras, numeros, hifens e underscores e
  tem no maximo 80 caracteres.
- Hifens e underscores sao convertidos para PascalCase. Por exemplo,
  `sales-admin` vira `SalesAdmin`.
- A descricao pode ter ate 2000 caracteres.
- Os manifestos precisam ser JSON valido e conter `name` e `version`.

## Referencia

| Comando | Documentacao |
| --- | --- |
| `module:create` | [Criar um modulo](Module-Create) |
| `module:list` | [Listar modulos](Module-List) |
| `module:show` | [Exibir detalhes](Module-Show) |
| `module:update` | [Atualizar ou renomear](Module-Update) |
| `module:enable` | [Habilitar](Module-Enable) |
| `module:disable` | [Desabilitar](Module-Disable) |
| `module:delete` | [Excluir](Module-Delete) |

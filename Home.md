# Laravel Modules

Pacote PrestTEC para organizar módulos em aplicações Laravel. Cada módulo é
mantido em seu próprio diretório e descrito por um manifesto `module.json`.

## Recursos

- Criar, listar, consultar, atualizar, habilitar, desabilitar e excluir módulos
  com comandos Artisan `module:*`.
- Gerar classes Laravel dentro de um módulo com os 37 comandos `module-make:*`;
  consulte a referência em [[Comandos-Artisan]].
- Habilitar ou desabilitar o carregamento de um módulo pelo campo `enabled` do
  manifesto.

## Comece por aqui

- [[Instalacao]]
- [[Configuracao]]
- [[Comandos-Artisan]]

## Compatibilidade

> Este pacote declara conflito Composer com `nwidart/laravel-modules`; os dois
> não podem ser instalados juntos no mesmo projeto.

Consulte também o [README do pacote](https://github.com/presttec/laravel-modules)
e a página do pacote no [Packagist](https://packagist.org/packages/presttec/laravel-modules).

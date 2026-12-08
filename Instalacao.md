# Instalação

## Requisitos

- PHP 5.6 a 8.5, conforme as restrições Composer publicadas.
- Laravel 5.2 a 13.x, fornecido pela aplicação hospedeira.

Confirme as restrições da versão desejada no
[Packagist](https://packagist.org/packages/presttec/laravel-modules).

## Instalar

```bash
composer require presttec/laravel-modules
```

No Laravel 5.5 ou superior, o provider `Modules\ModulesServiceProvider` pode
ser registrado automaticamente pelo package discovery.

Se o package discovery estiver desativado, registre o provider manualmente. No
Laravel 5.2 a 10, adicione-o a `config/app.php`:

```php
'providers' => [
    Modules\ModulesServiceProvider::class,
],
```

No Laravel 11 ou superior, o registro manual fica em `bootstrap/providers.php`.

Depois da instalação:

```bash
php artisan module:create Blog
php artisan module:list
```

> `presttec/laravel-modules` declara conflito com `nwidart/laravel-modules`;
> instale apenas uma das implementações no projeto.

## Próximos passos

- [[Configuracao]]
- [[Comandos-Artisan]]

# Instalacao

## Requisitos

- PHP 5.6 a 8.5
- Laravel 5.2 a 13.x, instalado pelo aplicativo hospedeiro

## Composer

```bash
composer require presttec/laravel-modules
```

Laravel 5.5 ou superior pode descobrir automaticamente
`Modules\ModulesServiceProvider`.

No Laravel 5.2 a 5.4, registre o provider em `config/app.php`:

```php
'providers' => [
    Modules\ModulesServiceProvider::class,
],
```

Em projetos Laravel 11 ou superior que usam registro manual, adicione o provider
a `bootstrap/providers.php`.

Proximos passos: [[Configuracao]] e [[Comandos-Artisan]].

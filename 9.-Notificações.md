# Notificações
```sh
# Instalação
php artisan filament:install --notifications
php artisan make:queue-batches-table # ignorem a mensagem: Migration already exists.
php artisan vendor:publish --tag=filament-actions-migrations
php artisan make:notifications-table # cra a tabela
php artisan migrate:refresh --seeder
# cria UserObserver
php artisan make:observer UserObserver --model=User
# registrar UserObserver em AppServiceProvider deixando a função: public function boot() assim:
{
    User::observe(UserObserver::class);
    # outros aqui ... 
}
# editar UserObserver
```
- [UserObserver](https://github.com/mazera3/Laravel-React-Filament/blob/main//app/Observers/UserObserver.php)
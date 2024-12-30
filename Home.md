# Projeto Laravel-React-Filament
## Requisitos

* PHP 8.2 ou superior;
* MySQL 8 ou superior;
* Composer;
* Node.js 20 ou superior;
* filamente 3.2 ou superior
* git
* laravel-pt-BR-localization

## Instalação do laravel com Breeze
```sh
laravel new Laravel-React-Filament # instalação do laravel
composer require laravel/breeze --dev # instalação do breeze
php artisan breeze:install # Na tela inicial escolha: React with Inertia; Dark mode; PHPUnit

# editar arquivo .env com as credencias do banco de dados
cp .env.example .env # altera as variáveis
DB_CONNECTION=mysql
DB_DATABASE=laravel_react_filament
DB_USERNAME=root #  "seu usuario root do mysql (no xamps é root)"
DB_PASSWORD=  #"sua senha para acessar (no xamps é em branco)"

APP_TIMEZONE='America/Sao_Paulo' # UTC
APP_URL=http://localhost:8000 # porta 8000
APP_LOCALE=pt_BR # en
QUEUE_CONNECTION=sync # database

php artisan migrate # executar a migração

php artisan serve # executar a aplicação
```
# Criar resource User
```sh
# Automatically generating forms and tables
# cria app/Filament/Resources/UserResource.php
php artisan make:filament-resource User --generate

```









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
# Exporta CSV e XLSX e Importar CSV
```sh
# Criar as tabelas, se não existirem e migração
php artisan make:queue-batches-table
php artisan make:notifications-table
php artisan vendor:publish --tag=filament-actions-migrations
php artisan migrate:refresh --seeder

# Criar uma classe de exportador para a model User
php artisan make:filament-exporter User --generate
php artisan make:filament-importer User --generate
# editar UserResource na propriedade: headerActions e bulkActions
->headerActions([
    ExportAction::make()
        ->exporter(UserExporter::class)
    ImportAction::make()
        ->importer(UserImporter::class)
                ])
->bulkActions([
    DeleteBulkAction::make(),
    ExportBulkAction::make()
        ->exporter(UserExporter::class)
        ])
```

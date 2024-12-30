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
# Tradução para Português Brasil
## laravel-pt-BR-localization
```sh
# Instalação: https://github.com/lucascudo/laravel-pt-BR-localization
# Instale o pacote
php artisan lang:publish
composer require lucascudo/laravel-pt-br-localization --dev
php artisan vendor:publish --tag=laravel-pt-br-localization # Publique as traduções
# arquivo .env:  APP_LOCALE=pt_BR
```
# Criar resource User
```sh
# Automatically generating forms and tables
# cria app/Filament/Resources/UserResource.php
php artisan make:filament-resource User --generate

```
# Permissões
## instalar Larevel Permission
- [Laravel-permission](https://spatie.be/docs/laravel-permission/v6/introduction)
- [GitHub](https://github.com/spatie/laravel-permission)
- [Spatie Roles Permissions](https://filamentphp.com/plugins/tharinda-rodrigo-spatie-roles-permissions)
- [GitHub](https://github.com/althinect/filament-spatie-roles-permissions)
- [PlayList](https://www.youtube.com/watch?v=WoHPF2BDcMc&list=PL6tf8fRbavl2oguMj5NSrQXhsd6ztc8_O&index=1)
```sh
composer require spatie/laravel-permission # instalar
php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider" # publicar
php artisan optimize:clear # ou php artisan config:clear
# cria a tabela permission, roles e relacionamentos
php artisan migrate # atualizar a base de dados
```
## Criar Sedeer Permission
```sh
php artisan make:seeder PermissionSeeder # criar seed PermissionSeeder
php artisan migrate:refresh --seed
# editar PermissionSeeder
```
- [PermissionSeeder](https://github.com/mazera3/Laravel-React-Filament/blob/main/database/seeders/PermissionSeeder.php)
```sh
# PermissionSeeder criará roles, permissions e 4 usuários: admin, gerente, usuario e convidado
# UserSeeder criará 100 usuários fictícios
php artisan db:seed
```
## Criar resourse Permission
```sh


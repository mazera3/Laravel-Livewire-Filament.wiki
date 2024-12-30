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
``
# editar PermissionSeeder
```
- [PermissionSeeder](https://github.com/mazera3/Laravel-React-Filament/blob/main/database/seeders/PermissionSeeder.php)
```sh
# PermissionSeeder criará roles, permissions e 4 usuários: admin, gerente, usuario e convidado
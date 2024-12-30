# Gerando Factors e Seeders de User
## Criar classe Factors de User
```sh
# cria usuários ficticios com datas de cadastros aleatórios
php artisan make:factory UserFactory # criar ou editar UserFactory
# UserFactory: public function definition() deve esta assim:
       $mes = rand(1,12); $dia = rand(1,30);
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('123456'),
            'remember_token' => Str::random(10),
            'created_at' => "2024-" . $mes ."-" . $dia ." 19:00:00"
        ];
```
## Criar classe Seeders de User
```sh
php artisan make:seeder UserSeeder # criar ou editar UserSeeder
# criará 100 usuários ficticios para popular a bases de dados
# atribuirá a role Gest para cada usuario. 
# UserSeeder: public function run() deve estar assim:
User::factory()->count(100)->create()->each(function ($usr) {$usr->assignRole('Gest');});
# UserSeeder criará 100 usuários fictícios
```
## Editar classe DatabaseSeeder
```sh
# DatabaseSeeder: public function run() deve esta assim:
$this->call([ PermissionSeeder::class, UserSeeder::class, ]);
```
## Executar seed
```sh
php artisan db:seed # executar seeder
```
# Resourse Permissions e Roles
```sh
# criar app/Filament/Resources/PermissionResource.php
php artisan make:filament-resource Permission --generate
# Editer PermissionResource
```
- [PermissionResource](https://github.com/mazera3/Laravel-React-Filament/blob/main/app/Filament/Resources/PermissionResource.php)
```sh
# criar resourse Role: app/Filament/Resources/RolesResource.php
ph artisan make:filament-resource Role
# Editer RoleResource
```
- [RoleResource](https://github.com/mazera3/Laravel-React-Filament/blob/main/app/Filament/Resources/RoleResource.php)
# Gerando Policies
- Cria políticas para User, Role e Permission
```sh

# cria app/Policies/UserPolicy.php
php artisan make:policy UserPolicy --model=User

# cria app/Policies/RolePolicy.php
php artisan make:policy RolePolicy --model=Role

# cria app/Policies/PermissionPolicy.php
php artisan make:policy PermissionPolicy --model=Permission
```
# Configurando Acesso ao Panel
- [Authorizing access to the panel](https://filamentphp.com/docs/3.x/panels/users#authorizing-access-to-the-panel)
```sh
# Models User
# implementar de FilamentUser
class User extends Authenticatable implements FilamentUser
# usar HasRoles na classe.
use HasRoles
# acrescentar a função com a permissão de Access Panel
public function canAccessPanel(Panel $panel): bool
    {return $this->hasPermissionTo('Access Panel');}
# em AppServiceProvider acrescentar a linha de código:
public function boot(): void
    {
       # acrescentar
        Gate::before(function ($user, $ability) {
            return $user->hasRole('Admin') ? true : null;
        });
    }

# editar políticas
```
- [UserPolicy](https://github.com/mazera3/Laravel-React-Filament/blob/main/app//Policies/UserPolicy.php)
- [RolePolicy](https://github.com/mazera3/Laravel-React-Filament/blob/main/app//Policies/RolePolicy.php)
- [PermissionPolicy](https://github.com/mazera3/Laravel-React-Filament/blob/main/app//Policies/PermissionPolicy.php)

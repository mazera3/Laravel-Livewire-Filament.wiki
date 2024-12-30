# Implementando Widgets
- [Filament Widgets](https://filamentphp.com/docs/3.x/widgets/installation)
- [Vídeo: How to Create a Dashboard Using Stats, Widgets & Tables in FilamentPHP - FilamentPHP for Beginners](https://youtu.be/lBOQnPUWyZ0?si=BpJy9DNLwnxTnYul)
```sh
# instalar widgets
composer require filament/widgets:"^3.2" -W
php artisan filament:install --widgets
npm install tailwindcss @tailwindcss/forms @tailwindcss/typography postcss postcss-nesting autoprefixer --save-dev
# instalar laravel-trend
composer require flowframe/laravel-trend
npm run dev
php artisan vendor:publish --tag=filament-config
composer update
php artisan filament:upgrade
```
# Criar Widgets
```sh
# criar widgets StatsOverview e UserChart no panel
php artisan make:filament-widget StatsOverview --stats-overview
# editar e deixar assim: User::count() para a model User
protected function getStats(): array
    {
        return [
            Stat::make('Usuários', User::count())
                ->description('Users Registred')
                ->descriptionIcon('heroicon-m-user-group', IconPosition::Before)
                ->color('success'), # success, gray, danger, info, primary, warning
            # outros Stats
        ];
    }

php artisan make:filament-widget UserChart --chart

#  para a model User
# editar e deixar assim a função: protected function getData()
$data = Trend::model(User::class)->between( start: now()->startOfYear(), end: now()->endOfYear(), )->perMonth()->count();
return ['datasets' => [['label' => 'Usuários',
            'data' => $data->map(fn(TrendValue $value) => $value->aggregate),
            'backgroundColor' => '#ADFF2F',
            'borderColor' => '#0000CD', ],
], 'labels' => $data->map(fn(TrendValue $value) => $value->date),];
# a função: protected function getType():
    {return 'bar'; }
# a função public function getDescription():
    { return 'O número de usuários registrados por mês!'; }
```
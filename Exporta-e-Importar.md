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
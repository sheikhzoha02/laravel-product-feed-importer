# Setup and run

## Requirements

- PHP 8.2 or later
- Composer
- PostgreSQL, MySQL, or SQLite
- Laravel 12

The project currently uses Laravel 12 and Vite 6. It was originally run with PHP 8.3, Laravel 11.11, and PostgreSQL 16.

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Set database values in `.env`:

```text
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=
```

Then create tables:

```bash
php artisan migrate
```

## Import a feed

```bash
php artisan add:products data_files/feed.xml
php artisan add:products data_files/feed.csv
php artisan add:products data_files/feed.json
php artisan add:products data_files/feed.docx
```

Use another database by passing the second argument:

```bash
php artisan add:products data_files/feed.xml sqlite
php artisan add:products data_files/feed.xml mysql
```

## Tests

```bash
php artisan test --filter=AddProductsCommandTest
```

## Logs

Errors are written to `storage/logs/laravel.log`, including unsupported formats, parse failures, empty names, and duplicate SKUs.

## Adding a format

1. Create a parser that implements `ProductFileParserInterface`
2. Return `[$columns, $data]`
3. Add the extension to `ProductFileParserFactory`

The command can stay unchanged if the parser returns the same structure.

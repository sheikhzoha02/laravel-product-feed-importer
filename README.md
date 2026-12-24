# Laravel Product Feed Importer

A Laravel command-line importer that reads product feeds and loads them into a database.

Supported file formats:

- XML
- CSV
- JSON
- DOCX

Supported databases:

- PostgreSQL (default)
- MySQL
- SQLite

The importer can load part of a catalog from one format and the rest from another format. Duplicate SKUs are rejected, invalid rows are skipped, and errors are written to the Laravel log.

## Notes

| Note | Topic |
|---|---|
| [`notes/01-overview.md`](notes/01-overview.md) | What the importer does and how the pieces fit |
| [`notes/02-parsers-and-import-flow.md`](notes/02-parsers-and-import-flow.md) | File parsers, validation, and insert rules |
| [`notes/03-setup-and-run.md`](notes/03-setup-and-run.md) | Local setup, commands, and tests |

## Quick start

```bash
cp .env.example .env
php artisan key:generate
composer install
php artisan migrate
php artisan add:products data_files/feed.xml
```

Default database is PostgreSQL. To use SQLite:

```bash
php artisan add:products data_files/feed.xml sqlite
```

## Main files

| Path | Role |
|---|---|
| `app/Console/Commands/AddProductsCommand.php` | CLI command `add:products` |
| `app/Parsers/` | Format-specific parsers and factory |
| `database/migrations/2024_06_22_011258_create_products_table.php` | Products table |
| `data_files/` | Sample feeds |
| `tests/Feature/AddProductsCommandTest.php` | Command tests |
| `tests/files/` | Test feeds |

## Product rules

- `entity_id` is the primary key
- `sku` is unique
- `name` is required
- `created_at` and `updated_at` are stored on insert

## Screenshots

Products loaded into PostgreSQL:

![Database](images/database.png)

Successful command output:

![Successful entries](images/succesful_entries.png)

Duplicate SKU error:

![Duplicate entry](images/duplicate_entry.png)

Test run:

![Test cases](images/testcases.png)

Log file:

![Logs](images/logs.png)

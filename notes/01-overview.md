# Overview

This project is a Laravel Artisan importer for product catalog feeds.

A user runs:

```bash
php artisan add:products {file} {dbType=pgsql}
```

The command:

1. selects the database connection
2. chooses a parser from the file extension
3. parses products into rows
4. creates the `products` table if needed
5. inserts valid rows
6. logs errors

## Why parsers are separate

Each format has a different structure:

- CSV has a header row
- XML has repeating `item` nodes
- JSON has a `products` array
- DOCX stores the catalog in a table

`ProductFileParserFactory` picks the parser. Every parser returns the same shape: column names plus row data. The command does not need to know how the file was stored.

## Database flexibility

The second argument chooses the connection:

- `pgsql`
- `mysql`
- `sqlite`

The command updates Laravel’s database config at runtime, then writes to `products`.

## Data rules

- empty product names are rejected
- duplicate SKUs are rejected
- successful inserts are committed together
- if nothing is inserted, the transaction is rolled back

This keeps a mixed-format load safe: a CSV batch and an XML batch can be imported separately without creating duplicate SKUs.

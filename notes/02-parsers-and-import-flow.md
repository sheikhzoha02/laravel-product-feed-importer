# Parsers and import flow

## Factory

`ProductFileParserFactory::fetchParser($filePath)` reads the file extension and returns:

| Extension | Parser |
|---|---|
| `xml` | `XMLParser` |
| `csv` | `CSVParser` |
| `json` | `JSONParser` |
| `docx` | `DOCXParser` |

Any other extension raises an unsupported-file error.

## Parser contract

Every parser implements `ProductFileParserInterface`:

```php
public function parseData($filePath);
```

The return value is `[$columns, $data]`.

## Format handling

**CSV**  
Reads the header, then each row. Rows whose column count does not match the header are logged and skipped.

**XML**  
Loads the file with SimpleXML and reads each `item` child into a row.

**JSON**  
Decodes the file and reads the `products` array.

**DOCX**  
Uses PHPWord, finds the first table, treats the first row as headers, and reads the remaining rows.

## Command flow

`AddProductsCommand` then:

1. Configures `pgsql`, `mysql`, or `sqlite`
2. Parses the file
3. Creates `products` if the table does not exist
4. Inserts each row inside a transaction

Insert checks:

- skip a row if `name` is empty
- catch unique-constraint errors for duplicate SKUs
- commit if at least one row was inserted
- roll back if no row was inserted

## Tests

`tests/Feature/AddProductsCommandTest.php` covers:

- XML import
- CSV import
- JSON import
- DOCX import
- unsupported file type
- unsupported database type

The success tests assert that a known product from the sample feed exists in `products`.

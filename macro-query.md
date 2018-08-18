# Macro Query Builder

This macro class extends the `Illuminate\Database\Query\Builder` class and the methods can be used also in Models.

- [Macro Query Builder](#macro-query-builder)
- [Adding the macro](#adding-the-macro)
- [Available methods](#available-methods)
    - [Next id](#next-id)
        - [Example](#example)


# Adding the macro
By default, the Query builder macro is enabled once you installed the package successfully.

To enable/disable it go to `app/organizer.php` and add or remove the query macro in the `macros` section.

```php

    'macros' => [
        Illuminate\Database\Query\Builder::class => HZ\Laravel\Organizer\App\Macros\Database\Query\Builder::class,
    ],
```

# Available methods
- [Next id](#next-id)

## Next id
Sometimes you want to get the last id of the table before inserting new record to the table.

So in a simple way, you can do it using the query builder.

### Example

```php

$nextId = DB::table('users')->nextId();

```

Or using `Model` to get the next id of it.

```php
$nextId = User::nextId();
```
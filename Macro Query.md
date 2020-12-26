# Macro Query Builder

This macro class extends the `Illuminate\Database\Query\Builder` class and the methods can be used also in Models.

# Available methods
- [whereLike()](#whereLike)
- [getNextId()](#getNextId)
- MongoDB
  - [whereLocationNear()](#whereLocationNear)
  - [orWhereLocationNear()][#orWhereLocationNear]

## whereLike 
This method is used to filter records using the `WHERE LIKE` clause.

### Method Syntax
`whereLike(string $column, $value): this`

### Example

```php
$users = DB::table('users')->whereLike('email', $request->email)->get();
```

Also this could be used in models.

```php
$users = User::whereLike('email', $request->email)->get();
```

## getNextId
Sometimes you want to get the new id of the table before inserting new record to the table.

So in a simple way, you can do it using the query builder.

### Method Syntax
`getNextId(): int`

### Example

```php
$nextId = DB::table('users')->getNextId();
```

Or using `Model` to get the next id of it.

```php
$nextId = User::getNextId();
```

# MongoDB
The following methods works only with MongoDB Driver.

## whereLocationNear
`whereLocationNear(string $column, array $coordinates, float $distance, string $distanceType = 'km'): $this`

This method is useful to find nearby locations to the given location.

For example, getting all stores near by the given location in 20 miles around. 

### Example

```php
$this->whereLocationNear('location', [20,59221, 4], 20); // search in location column for the given [lat, lng] coordinates in 20 km radius
$this->whereLocationNear('location', [20,59221, 4], 20, 'km'); // search in location column for the given [lat, lng] coordinates in 20 km radius
$this->whereLocationNear('location', [20,59221, 4], 40, 'miles'); // search in location column for the given [lat, lng] coordinates in 40 miles radius
```

## orWhereLocationNear
`orWhereLocationNear(string $column, array $coordinates, float $distance, string $distanceType = 'km'): $this`

Same as `whereLocationNear` but using `orWhere`.
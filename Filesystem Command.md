# Filesystem Command

This macro class extends the `Illuminate\Filesystem\Filesystem` class.

# Available methods
- [getJson](#getJson)
- [putJson](#putJson)
  
## getJson
Get the content of the given path file and json decode it.

### Method Syntax
`getJson(string $path, bool $assoc): array|stdClass`

### Example

```php
use Illuminate\Support\Facades\File;

$data = File::getJson('path-to-json-file.json'); // returns array
$data = File::getJson('path-to-json-file.json', false); // returns stdClass
```

## putJson
Put the given content into a json file.

### Method Syntax
`putJson(string $path, array|object $content, int $flags = JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)): bool`

> This method put the json content formatted with the consideration for utf8 content.

### Example

```php
use Illuminate\Support\Facades\File;

$data = [
    'name' => 'Hasan',
    'email' => 'hassanzohdy@gmail.com'
];

File::putJson('path-to-json-file.json', $data);

```

# Macro Command

This macro class extends the `Illuminate\Console\Command` class.

# Available methods
- [argumentHasValue](#argumentHasValue)
- [optionHasValue](#optionHasValue)
  
## argumentHasValue
Check if the given argument has a value.

### Method Syntax
`argumentHasValue(string $argument): bool`

### Example

```php

// some console command file

if ($this->argumentHasValue('name')) {
  // do something
}
```

## optionHasValue
Check if the given option has a value.

### Method Syntax
`optionHasValue(string $option): bool`

### Example

```php

// some console command file

if ($this->optionHasValue('name')) {
  // do something
}
```

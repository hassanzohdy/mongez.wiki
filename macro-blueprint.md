# Blueprint Str

This macro is used on migrations and creating schema tables in general.

This macro class extends the `Illuminate\Database\Schema\Blueprint` class.

- [Blueprint Str](#blueprint-str)
- [Adding the macro](#adding-the-macro)
- [Available methods](#available-methods)
    - [Loggers](#loggers)
        - [Method Syntax](#method-syntax)
        - [Example](#example)


# Adding the macro
By default, the Query builder macro is enabled once you installed the package successfully.

To enable/disable it go to `app/organizer.php` and add or remove the query macro in the `macros` section.

```php

    'macros' => [
        Illuminate\Database\Schema\Blueprint::class => HZ\Laravel\Organizer\App\Macros\Illuminate\Database\Schema\Blueprint::class,
    ],
```

# Available methods
- [loggers](#loggers)
  
## Loggers
Well, this is a good method to call if you want to trace every action happens in the table by the user as it adds the following columns:


```
created_at timestamp
created_by int INDEX
updated_at timestamp
updated_by int INDEX
deleted_at timestamp nullable INDEX
deleted_by int INDEX
```

### Method Syntax
`$table->loggers(): void`

### Example

database/migrations/create-user.php
```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Migrations\Migration;

class CreateUsersTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('first_name');
            $table->string('last_name');
            $table->string('email')->unique();
            $table->string('password');

            // the loggers() method will add the following:
            // created_at timestamp
            // created_by int
            // updated_at timestamp
            // updated_by int
            // deleted_at timestamp
            // deleted_by int
            // and index for *_by and deleted_at
            $table->loggers();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('users');
    }
}

```
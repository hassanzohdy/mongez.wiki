# ModelTrait
This trait provides many utilities for being used in any model such as adding the `loggers`.

> Please note that all models here use `softDeletes` for deleting records as loggers work only with `softDeletes`.

# Example
In your `Model.php`, include the trait in the beginning of it.

`User.php`

```php
<?php

namespace App\Modules\Users\Models;

use Illuminate\Auth\MustVerifyEmail;
use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Contracts\Auth\MustVerifyEmail as MustVerifyEmailContract;
use HZ\Illuminate\Mongez\Traits\ModelTrait;

class User extends Authenticatable
{
    use Notifiable, ModelTrait;
}
```

Now any time a user is created|updated|deleted the value of the `created_by|updated_by|deleted_by` will automatically filled with the current user id using the [user()](./Helper-Functions#user) function.

# Example

Now let's call it from some controller.

MyController.php

```php
/**
 * {@inheritDoc}
 */ 
public function store(Request $request) 
{
    $myModel = new MyModel;

    $myModel->name = 'Hasan';
    $myModel->email = 'hassanzohdy@gmail.com';

    $myModel->save();
}
```
# Customizing the *_by fields names

If you're using a different name for any of the *_by family, feel free to modify it based on your needs.

```php
<?php

namespace App;

use Illuminate\Auth\MustVerifyEmail;
use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Contracts\Auth\MustVerifyEmail as MustVerifyEmailContract;
use HZ\Illuminate\Mongez\Traits\ModelTrait;

class User extends Authenticatable
{
    use Notifiable, ModelTrait;

    /**
     * Created By column
     * Set it to false if this column doesn't exist in the table
     *
     * @const string|bool
     */
    const CREATED_BY = 'created_by';

    /**
     * Updated By column
     * Set it to false if this column doesn't exist in the table
     *
     * @const string|bool
     */
    const UPDATED_BY = 'updated_by';

    /**
     * Deleted By column
     * Set it to false if this column doesn't exist in the table
     *
     * @const string|bool
     */
    const DELETED_BY = 'deleted_by';
}
```

# Disable Update Time

In some situations, you may need to disable updating the model updated_at column.

This can be done by setting the static property `disableUpdateTime` to be true.

> defaults to false.

`Model.php`
```php
    /**
     * If set to true, it will disable updated by during timeline
     *
     * @var boolean
     */
    public static $disableUpdateTime = false;
```

# Available Methods
- [pluck](#pluck)
- [except](#except)
- [getTableName](#Model table name)
- [info](#info)
- [uses](#uses)
- [getId](#getId)

# pluck

`pluck(...array $columns): array`

Get only the given column names values from the model.

```php
$user = User::find(1);

$basicUser = $user->pluck(['id', 'name', 'email']); // ['id' => 1, 'name' => 'Hasan', 'email' => 'hassanzohdy@gmail.com']

// can be also passed as arguments instead of array elements
$basicUser = $user->pluck('id', 'name', 'email'); // ['id' => 1, 'name' => 'Hasan', 'email' => 'hassanzohdy@gmail.com']

```

# except

`except(...array $columns): array`

Get all model attributes except the given column names.

```php
// model columns: `id` | `name` | `email` | `created_at` | `updated_at`
$user = User::find(1);

$basicUser = $user->except(['id', 'created_at', 'updated_at']); // ['name' => 'Hasan', 'email' => 'hassanzohdy@gmail.com']

// can be also passed as arguments instead of array elements
$basicUser = $user->except('id', 'created_at', 'updated_at'); // ['name' => 'Hasan', 'email' => 'hassanzohdy@gmail.com']

```

# Model table name

Sometimes you want to get the **Model** table name.

Now you can achieve this by calling the static method `getTableName` directly from the model

```php
echo User::getTableName(); // users
```


# info
`info(): array`

This method returns current model attributes.

> This method is just an alias to `getAttributes` method, but the latter one is too long xD. 

```php

$post = Post::find(1); 

dd($post->info()); // same return as $post->getAttributes()
```

# uses
Check if current model using the given trait 
`uses(string $traitClass): bool`

```php

$user = User::find(1);

echo $user->uses(SoftDeletes::class); // true|false
```

# getId
Get the id of the model, if the model is being created then it will return the next id.
`getId(): int`

```php
$user = User::find(1);

echo $user->getId(); // 1

$newUser = new User;

echo $newUser->getId(); // 2

```
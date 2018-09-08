# ModelTrait
This trait is mainly used to add the `loggers` based on current writing operation.

# Usage
Just add this trait to any model you want to have the `*_by` loggers automatically handled. 

# Model Manager
This trait is used in the [Model Manager](./Model-Manager.md) so you can easily extend the manager instead of the base `Eloquent` model. 

# Example
In your `app/User.php`, include the trait in the beginning of it.

`appUser.php`

```php
<?php

namespace App;

use Illuminate\Auth\MustVerifyEmail;
use Illuminate\Notifications\Notifiable;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Contracts\Auth\MustVerifyEmail as MustVerifyEmailContract;
use HZ\Laravel\Organizer\App\Traits\ModelTrait;

class User extends Authenticatable
{
    use Notifiable, ModelTrait;

    /**
     * The attributes that are mass assignable.
     *
     * @var array
     */
    protected $fillable = [
        'name', 'email', 'password',
    ];

    /**
     * The attributes that should be hidden for arrays.
     *
     * @var array
     */
    protected $hidden = [
        'password', 'remember_token',
    ];
}
```

Now any time a user is created|updated|deleted the value of the `created_by|updated_by|deleted_by` will automatically filled with the current user id using the [user()](./Helper-Functions.md#user) function.
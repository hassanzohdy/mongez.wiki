# ModelManager

The `ModelManager` basically extends the `Eloquent` model which makes won't make any conflict with your current code.

# Fillable fields

As [Repositories] in this package is responsible for handling insertions and updates, this `Model` class will disable the `filled` attributes automatically so you won't need to set your `$filled` attributes. However, you can override this behavior by setting the value of `protected $guarded` in your model to whatever values you want.

What actually happens here is the `$guarded` property is set to be empty so there are no guarded fields.

> You must be aware when creating or updating your models and DO NOT forget to validate any data in your controller.

# Model Trait

The [ModelTrait](./model-trait) is injected here so any model that extends this model will automatically have the advantage of filling the `*_by` loggers automatically.


Now you can extend the model manager to do the loggers thing for you.

`User.php`
```php
<?php

namespace App;

use HZ\Laravel\Organizer\App\Managers\Model;

class User extends Model
{
}
```

# Model Aliasing
If yuo're going to use this model many times, i recommend you to set an alias for it in `config/app.php` in the aliases section for ease of use and future debugging purposes.

`config/app.php`

```php
    'aliases' => [
        'Model' => HZ\Laravel\Organizer\App\Managers\Model::class,
    ],
```

`User.php`
```php
<?php

namespace App;

use Model;

class User extends Model
{
}
```
# Database

There are some few features is added in this package to be build a better application.

- [Database](#database)
- [Query builder](#query-builder)
- [Migrations](#migrations)
- [Models](#models)
- [Example](#example)
- [Customizing the *_by fields names](#customizing-the-_by-fields-names)

# Query builder

As the database query builder being `macroable`, we've add some useful macros in the [Macro Query Builder](./macro-query).

# Migrations
Migrations is a powerful tool that enables you manipulate database schema without the need of using some GUI 3d parties applications like `phpMyAdmin`.

In this package, we added a little helper in the [Database table builder](#macro-blueprint) the `loggers` section which will create some database fields for the table to be used for tracking actions for this table like who update/created/deleted the record.

# Models

Once you've created the table based on the [Blueprint loggers structure](#macro-blueprint), you can now `extend` the provided model in this package to automatically log any action for every record. 

All you've to do is just to extend `HZ\Laravel\Organizer\App\Managers\Model` class instead of `Illuminate\Database\Eloquent\Model` as the model will automatically extend the base model.

> Please note that all models here use softDeletes for deleting records.

So now any model will extend our model it will automatically add the id of the user who created/updated/deleted it and the time of the action.


# Example


`MyModel.php`

```php

namespace App\Models;

use HZ\Laravel\Organizer\App\Managers\Model;

class MyModel extends Model
{
    //
}
```

Now let's call it from some controller.

`MyController.php`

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

Once you called the `save` method, the created_at/by and updated_at/by will automatically be filled by the current user id using the [user()](./helpers#user) to get the current user id and for the timestamp it will be the default behavior of the laravel model.  

# Customizing the *_by fields names

If you're using a different name for any of the *_by family, feel free to modify it based on your needs.



`MyModel.php`

```php

namespace App\Models;

use HZ\Laravel\Organizer\App\Managers\Model;

class MyModel extends Model
{
    //
    /**
     * Created By column
     * Set it to false if this column doesn't exist in the table
     *
     * @var string|bool
     */
    const CREATED_BY = 'created_by';

    /**
     * Updated By column
     * Set it to false if this column doesn't exist in the table
     *
     * @var string|bool
     */
    const UPDATED_BY = 'updated_by';

    /**
     * Deleted By column
     * Set it to false if this column doesn't exist in the table
     *
     * @var string|bool
     */
    const DELETED_BY = 'deleted_by';
}
```
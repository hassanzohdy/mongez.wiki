# Database

There are some few features is added in this package to be build a better application.

- [Database](#database)
- [Query builder](#query-builder)
- [Migrations](#migrations)
- [Models](#models)

# Query builder

As the database query builder being `macroable`, we've add some useful macros in the [Macro Query Builder](./macro-query).

# Migrations
Migrations is a powerful tool that enables you manipulate database schema without the need of using some GUI 3d parties applications like `phpMyAdmin`.

In this package, we added a little helper in the [Database table builder](#macro-blueprint) the `loggers` section which will create some database fields for the table to be used for tracking actions for this table like who update/created/deleted the record.

# Models

Once you've created the table based on the [Blueprint loggers structure](#macro-blueprint), you can now `extend` the provided model in this package to automatically log any action for every record. 

All you've to do is just to extend `HZ\Laravel\Organizer\App\Managers\Model` class instead of `Illuminate\Database\Eloquent\Model` as the model will automatically extend the base model.

> Please note that all models here use softDeletes for deleting records.
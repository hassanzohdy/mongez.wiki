# Laravel Organizer Documentation

- [Laravel Organizer Documentation](#laravel-organizer-documentation)
- [Requirements](#requirements)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Contracts](#contracts)
- [Macros](#macros)
- [Managers](#managers)
- [Traits](#traits)
- [Items](#items)
- [Repositories](#repositories)
- [Database](#database)
- [Helpers](#helpers)
- [Classes Aliasing](#classes-aliasing)

# Requirements
- Laravel `>=5.6` 

# Installation

Run the following Command in your cli.

`composer require hassanzohdy/laravel-organizer`

Once its done run the following command

`php vendor/hassanzohdy/laravel-organizer/organize`

# Getting started
Once the package is fully installed successfully, you will find the following files/directories in your application.

```
Laravel Project
└─── app
│   └─── Contracts
│       └─── --- Interfaces here ---
│   └─── Exceptions
│       └─── --- exceptions here ---
│   └─── Helpers
│   |   └─── --- Helpers Classes And functions  ---
│   └─── Items
│       └─── --- items ---  
│   └─── Macros
│       └─── --- macros here ---
│   └─── Managers
│       └─── --- Abstract classes here ---
│   └─── Models
│       └─── --- Models list here ---
│   └─── Repositories
│       └─── --- Repositories here ---
│   └─── Traits
│       └─── --- Traits here ---
└─── config
|   └─── organizer.php 
```

# Contracts

Contracts are list of `interfaces` that will be used to store all of your interfaces in that directory so you can easily access all interfaces from one directory. 

See full documentation about contracts [here](./contracts).   

# Macros

Macros are used to extend `append` methods to existing classes on the runtime without modifying the original class.

All macros should be placed in `app/Macros` directory.

See full documentation about macros [here](./macros).

# Managers

Managers are `abstract classes` that will be used for `inheritance` only.

See full documentation about mangers [here](./managers).

# Traits

Traits are massively good for using set of methods in many classes to fullfil the drop of the php single class inheritance.

See full documentation about mangers [here](./traits).

# Items
Every item is just a `Fluent` class that is used to dynamically set/get data in the class.

The main purpose for items here is to manage what type of data that you want to send in `json` responses as you may not want to send all fetch columns from the table or even modify some values.

See full documentation about items [here](./items).

# Repositories

The repository design pattern is a powerful strategy to map your data models and make it easier. 

Repositories are your database handler for each `module` | `section` of your application.

See full documentation about repositories [here](./repositories).

# Database

We're not doing much about database but some helpers will be good enough for other sections.

See full documentation about database [here](./database).

# Helpers

Helpers are groups of `classes` and helper `functions`.

Mainly, helpers are used to do some functions for other classes.
    
See full documentation about helpers [here](./helpers).


# Classes Aliasing

So many of the used classes could be aliased for easy writing and modification.

So for example, If you're going to use the **Item** class many times, add it in the aliases list in `config/app.php` file under the `aliases` section. 

```php

'aliases' => [
    'Item' => HZ\Laravel\Organizer\App\Managers\Item::class,
],
```

Then change the use `HZ\Laravel\Organizer\App\Managers\Item` to `Item` directly.

Here is a full list of my preferred aliases list.

`config/app.php`
```php
    'aliases' => [
        'Arr' => Illuminate\Support\Arr::class,
        'Str' => Illuminate\Support\Str::class,
        'Request' => Illuminate\Http\Request::class,
        'Collection' => Illuminate\Support\Collection::class,
        'Item' => HZ\Laravel\Organizer\App\Managers\Item::class,
        'Model' => HZ\Laravel\Organizer\App\Helpers\Database\Eloquent\Model::class,
        'RepositoryManager' => HZ\Laravel\Organizer\App\Managers\RepositoryManager::class,
        'RepositoryTrait' => HZ\Laravel\Organizer\App\Traits\RepositoryTrait::class,
    ],
```

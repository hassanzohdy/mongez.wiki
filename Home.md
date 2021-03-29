# Mongez Documentation

- [Mongez Documentation](#mongez-documentation)
- [Requirements](#requirements)
- [Installation](#installation)
- [Why Mongez](#why-mongez)
- [Configurations](#configurations)
- [Packages to install with](#packages-to-install-with)
- [Modules](#modules)
- [Repositories](#repositories)
- [Database](#database)
- [Macros](#macros)
- [Managers](#managers)
- [Traits](#traits)
- [Helpers](#helpers)
- [Events](#events)
- [Creating New Projects](#creating-new-projects)
- [Todo](#todo)

# Requirements
- Laravel `>=5.6` 

# Installation

Run the following Command in your cli.

`composer require hassanzohdy/mongez`

# What Is Mongez

Mongez is a `Module Based` builder that creates an encapsulated module that makes coding easier and more organized.

This package massively relies on only APIs backend only.

> A UI Support will be included soon.

The package provides the following features to your project:

- Everything is modulus, we encapsulate every module together.
- This will increase up the productivity of your development.
- It supports `MYSQL` and `MongoDB` databases.
- You don't care much about creating the `CRUD` system, we do this for you.
- `Repositories`, `Contracts` **Interfaces**, `Exceptions`, `Models` and `Resources` are there for each module to be used!
- [Macros](./macros) are now very easy to be created.     
- Powerful CLI Commands, such as creating entire module with one simple command.
- Many many helper functions and classes to inherit from are there.
- Less code are here, you'll probably treat the application as a configuration more than a code.

# Configurations

Once its done run the following command to create the `config/mongez.php` file.

`php artisan vendor:publish --provider="HZ\Illuminate\Mongez\Providers\MongezServiceProvider"`

> Each part of the package has its own configurations, so you'll find the corresponding documentation based on its location of the wiki pages.

See [Rest of configurations](./configurations) for more details.

# Packages to install with
As mentioned earlier, this package mostly for APIs backends, so you would need to take care of `cors`, luckily [there is a laravel package for this matter](https://github.com/barryvdh/laravel-cors).

If you're going to use mongodb then don't forget to install the [`Laravel mongodb driver handler`](https://github.com/jenssegers/laravel-mongodb).
 
# Modules

The package is a [`module`](./modules) based thus each module should be separated entirely in its own directory.

# Repositories

The repository design pattern is a powerful strategy to map your data models and make it easier. 

Repositories are your database handler for each `module` | `section` of your application.

See full documentation about repositories [here](./repositories).

# Database

We're not doing much about database but some helpers will be good enough for other sections.

See full documentation about database [here](./database).

# Macros

Macros are used to extend `append` methods to existing classes on the runtime without modifying the original class.

See full documentation about macros [here](./macros).

# Managers

Managers are mostly `abstract classes` that will be used for `inheritance`.

See full documentation about managers [here](./managers).

# Traits

Traits are massively good for using set of methods in many classes to fullfil the drop of the php single class inheritance.

See full documentation about traits [here](./traits).

# Helpers

Helpers are groups of `classes` and helper `functions`.

Mainly, helpers are used to do some functions for other classes.
    
See full documentation about helpers [here](./helpers).

# Events

Laravel provides a great [Event system](https://laravel.com/docs/master/events) but [Mongez events](./events) provides a `simpler one`.

# Creating New Projects
We're providing a quick start projects for both MongoDB and MYSQL Projects.

See full documentation about new projects [here](./quick-start-projects).

# Todo

-  [ ] Fix Uploading Single/Multi Images
-  [ ] Unit Testing
    -  [x] Create Request
    -  [x] Delete Request
    -  [ ] Update Request
    -  [ ] Get Single Record Request
    -  [ ] Get list of records Request
    -  [ ] Custom Request
    - [ ] MongoDB
        - [ ] Update Other Models when Model is updated.
-  [ ] Enhance Generating Files
-  [ ] Enhance Generating Routes
-  [ ] Enhance Generating MongoDB Model
    -  [ ] Add Shared Info Constant
-  [ ] Separating Database Managers into standalone ones.
    -  [ ] Repository Manager
    -  [ ] Filter Manager
-  [ ] UI
    -  [ ] Full UI Management.
-  [ ] Module Builder Wizard
-  [ ] Cloneable Modules
-  [ ] Access Token
    -  [ ] Using Standard JWT
-  [ ] Create An Extendable User Repository, ie Customer Repository
    -  [ ] For Login|Forget Password|Reset Password...etc
- [ ] MYSQL
    - [ ] `whereLocationNear` method
-  [ ] Adding Docker
-  [ ] Adding Circle/Trivas CI
- [ ] GraphQL 
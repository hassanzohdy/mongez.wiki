# RepositoryManager

The `RepositoryManager` will make your repositories much easier to control and manage as it will do for you the hard work and leave only simple structure to follow/implement.

Don't forget to read the [Repositories](./repositories) tutorial before continue.

as every repository should `implement` the [RepositoryInterface](./repository-contact), our manager will do most of required methods for you and leave only one method [RepositoryInterface::get()](./repository-contact#get) for you to handle it by yourself.

Now let's get started to see some real code in action.

- [RepositoryManager](#repositorymanager)
- [RepositoryTrait](#repositorytrait)
- [Usage](#usage)
- [Creating users repository](#creating-users-repository)
- [Managing the Create/Update methods](#managing-the-createupdate-methods)
- [Available Constants](#available-constants)


# RepositoryTrait

By default the [RepositoryTrait](./repository-trait) is injected in the repository manager, so you can easily access any other repository by calling it's alias name directly.

For example:

```php

$usersRepository = $this->users;
$postsRepository = $this->posts;
```

# Usage

So let's take the same example in our [Repository tutorial](./repositories#creating-new-repository) and see how to implement it with the repository manager.


# Creating users repository

First create new file in `app/Repositories/Users/UsersRepository.php`.

```php
<?php 
namespace App\Repositories\Users;

use HZ\Laravel\Organizer\App\Managers\RepositoryManager;
use HZ\Laravel\Organizer\App\Contracts\RepositoryInterface;

class UsersRepository extends RepositoryManager implements RepositoryInterface
{
}
```

> For lazy people like me xD, you can use the repository manager class alias `RepositoryManager` directly by adding it to the aliases list.

> Check my preferred aliases list [here](./home#classes-aliasing).

# Managing the Create/Update methods

The manager will implement both methods `create` and `update` but in a neat way.

So the flow of both methods works like this:

- Gets the object model (creating new one in create) and (using the `find` method on update).
- Calls the [setData()](#setdata) method to set common data between both methods.
- Saves the model using the `save()` method.
- Triggers the [onCreate()](/#onCreate) | [onUpdate()][#onUpdate] method to do any post actions after the successful transaction.
- Returns the model object.

# Available Constants

| Const       | Required | Description                                                                                                                                         |
| ----------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| TABLE       | Yes      | Set the main table name                                                                                                                             |
| TABLE_ALIAS | No       | Set the table alias name to use it in the entire query instead of the table name, this is useful if you're going to join many tables in your query. |


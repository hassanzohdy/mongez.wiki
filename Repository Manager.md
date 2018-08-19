# RepositoryManager

The `RepositoryManager` will make your repositories much easier to control and manage as it will do for you the hard work and leave only simple structure to follow/implement.

Don't forget to read the [Repositories](./repositories) tutorial before continue.

as every repository should `implement` the [RepositoryInterface](./repository-contact), our manager will do most of required methods for you and leave only one method [RepositoryInterface::get()](./repository-contact#get) for you to handle it by yourself.

Now let's get started to see some real code in action.

- [RepositoryManager](#repositorymanager)
- [Usage](#usage)
- [Creating users repository](#creating-users-repository)

****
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

> For lazy people like me, you can use the repository manager class alias `RepositoryManager` directly 

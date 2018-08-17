# Repositories

The repository design pattern is a powerful strategy to map your data models and make it easier.

Repositories are your database handler for each `module` | `section` of your application.

For example, the `UsersRepository` is responsible for handling everything related to the user regarding the **CRUD** operations.

Every repository **MUST** implement the [Repository Interface](./contracts/repositories) to make your code more generic and has its own standards.

Based on the [Repository Interface](./contracts/repositories) we've the following methods that should be implemented in every repository:

A quick example for repository usage is something like this

```php

$usersRepository = repo('users');

$users = $usersRepository->list([
    'select' => ['id', 'name', 'email', 'group'],
]);

```

There is no `name` in the users table but it's `first_name` and `last_name` but in the repository [select](./repositories#select) method we will handle this internally as we will replace that `name` select with concatenating the `first_name` and `last_name`.

Also the `group` is supposed to return the user group like **Super administrator** for example, but the `users` table has `user_group_id` not the user group name so we'll handle this in the repository as well.

For more details please check the [Repositories](./repositories) documentation.

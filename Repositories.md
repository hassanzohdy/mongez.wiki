# Repositories

The repository design pattern is a powerful strategy to map your data models and communicate with database through it.

Repositories are your database handler for each `module` | `section` of your application.

# Table Of Contents
- [Configurations](#repositories-configurations)
- [Repository Managers](#repositories-managers)
    - [MYSQL Repository Manager](./mysql-repository-manager)
    - [MongoDB Repository Manager](./mongodb-repository-manager)
- [Repository Structure](#repository-structure)
- Contracts
    - [Repository Interface](./repository-contract)
- [Repository Events](#repository-events)
- Helpers
    - [repo()](./helper-functions#repo)
    - [Filters](./repository-filters)
- [Repository Trait](#repository-trait)

# Repositories Configurations

In `config/mongez.php` there `repositories` section, you'll find all created repositories in the project.

`config/mongez.php`
```php
    'repositories' => [
         'users' => App\Repositories\Users\UsersRepository::class,
    ],
```

> Don't forget to not remove this line `// Auto generated repositories here: DO NOT remove this line.` as the auto update won't work without it.

# Repositories In Mongez

Every repository **MUST** implement the [Repository Interface](./repository-contract) to make your code more generic and has its own standards.

A repository is created when creating any module automatically.

Every repository has a `name` that is being used to identify itself and we'll talk about why it's important later.

# Repository Managers
There are two repository managers in Mongez, one for `MYSQL` and one for `MongoDB` databases.

Each one will make working with data very much smoothy.

# Repository Main Responsibilities
As listed in [Repository Interface](./repository-contract), each repository contains 6 main methods that are responsible for `CRUD` operations, mainly the repository managers will mostly manage these methods for you.   

# Repository Structure

A typical Repository contains the following in either database engines:

```php
class UsersRepository extends RepositoryManager implements RepositoryInterface 
{
    /**
     * Repository Name
     *
     * @const string
     */
    const NAME = 'repo-name';
    
    /**
     * Model class name
     *
     * @const string
     */
    const MODEL = Model::class;

    /**
     * Resource class name
     *
     * @const string
     */
    const RESOURCE = Resource::class;

    /**
     * Set the columns of the data that will be auto filled in the model
     * 
     * @const array
     */
    const DATA = [];       
    
    /**
     * Auto save uploads in this list
     * If it's an indexed array, in that case the request key will be as database column name
     * If it's associated array, the key will be request key and the value will be the database column name 
     * 
     * @const array
     */
    const UPLOADS = [];       
    
    /**
     * Auto fill the following columns as arrays directly from the request
     * It will encoded and stored as `JSON` format, 
     * it will be also auto decoded on any database retrieval either from `list` or `get` methods
     * 
     * @const array
     */
    const ARRAYBLE_DATA = [];

    /**
     * Set columns list of integers values.
     * 
     * @cont array  
     */
    const INTEGER_DATA = [];

    /**
     * Set columns list of float values.
     * 
     * @cont array  
     */
    const FLOAT_DATA = [];

    /**
     * Set columns of booleans data type.
     * 
     * @cont array  
     */
    const BOOLEAN_DATA = [];
    
    /**
     * Set columns list of date values.
     * 
     * @cont array  
     */
    const DATE_DATA = [];
    
    /**
     * Add the column if and only if the value is passed in the request.
     * 
     * @cont array  
     */
    const WHEN_AVAILABLE_DATA = [];

    /**
     * Filter by columns used with `list` method only
     * 
     * @const array
     */
    const FILTER_BY = [];

    /**
     * Set all filter class you will use in this module
     * 
     * @const array 
     */
    const FILTERS = [
        Filter::class
    ];
    
    /**
     * Determine wether to use pagination in the `list` method
     * if set null, it will depend on pagination configurations
     * 
     * @const bool
     */
    const PAGINATE = null;

    /**
     * Number of items per page in pagination
     * If set to null, then it will taken from pagination configurations
     * 
     * @const int|null
     */
    const ITEMS_PER_PAGE = null;

    /**
     * Set any extra data or columns that need more customizations
     * Please note this method is triggered on create or update call
     * 
     * @param   mixed $model
     * @param   \Illuminate\Http\Request $request
     * @return  void
     */
    protected function setData($model, $request) 
    {
        // 
    }
    
    /**
     * Do any extra filtration here
     * 
     * @return  void
     */
    protected function filter() 
    {
        // 
    }
}
```

Now let's take it slowly.

We can split the previous example into 3 sections:
- Repository Main Configurations.
- Creating|Updating Constants|Methods
- Listing Constants|Methods


### Repository Main Configurations
These configurations rely on 3 main constants:

- `NAME`: Sets the repository name that will be used as an alias to the repository class.
- `MODEL`: Sets the main model class.
- `RESOURCE`: Sets the main resource class.

The `NAME` constant is defining the alias name for the repository.

The next constant is `MODEL` this is the primary model class name which will be used for all queries in the repository.

The last one is `RESOURCE`, it is used with the `list` and `get` methods to map the `MODEL` data into an `array` resource.  

# Getting an instance for a repository 

Every repository is by default a `Singleton`, and there a many ways to get the repository instance.

> No matter how many times you call the repository by any of the below methods, it will return the same object every time. 

### Using App::make method

The first one is by using the `App::make()` method to get our repository instance.

`PostsController.php`

```php
$postsRepository = App::make(PostsRepository::class);
```

### Using Repository Trait

Any [ApiController](./api-controller) OR [AminApiController](./admin-api-controller) OR Any Repository Class that extends A [Repository Manager](#repository-managers) can call any repository directly by it name.

All of the above classes inject [Repository Trait](./repository-trait) inside it. 

> To use the repository trait outside these classes, checkout the [Repository Trait](./repository-trait). 

`PostsRepository.php`
```php
protected function setData($model, $request)
{
    $user = $this->usersRepository->getModel(1);
}
```

To call any repository, call a dynamic property name followed by `Repository` keyword to dynamically get the object of the corresponding repository.

For example if we've a repository with `NAME` >> `bigMac`, to call it we do as follows:

```php
$bigMacRepository = $this->bigMacRepository;
```

### Using repo function

Another easy way is to use [repo()](./helper-functions#repo) function and pass to it an argument of the repository name.

`SomeClass.php`;
```php
$usersRepository = repo('users');
```

### Creating And Updating Data By Repository Managers

As a repository extends any repository manager, these managers provide a nicer and easier way to map|insert your data smoothly.

> Please note that all of the coming CONSTANTS|methods will be called in `create` and `update` methods.

We can split it into two ways:
- Simple direct data.
- More complicated data.

#### Simple Data

This is where the insert|update `CONSTANTS` come into play, these constants map your data in the model.

The following constants are responsible for mapping data.

#### The DATA CONSTANT

This constant is responsible for storing data directly into the model without any customization|mutation.

 For example:

 ```php
/**
 * Set the columns of the data that will be auto filled in the model
 * 
 * @const array
 */
const DATA = ['name', 'email', 'password'];           
 ```

This will automatically store the data like this:

```php
$user = new User; // this step is done at the beginning.

$user->name = $request->name;
$user->email = $request->email;
```

An exception for the `password` column, if a `password` is provided in the `DATA` constant, it will be checked first if there is a value for it, if so then this column is filled with an encrypted|hashed value for password as follows:

```php
if ($request->password) {
    $user->password = bcrypt($request->password);
}
```

> If the value of is not coming from the request, it will be stored as NULL, so be careful when creating your columns in the database with the `nullable` options.

The previous statement means that if for example the `name` is not provided in the request, it will be set to the model with null:

```php
$model->name = $request->name ?? null;
```

#### The UPLOADS CONSTANT

This constant is responsible for any uploading files, this is useful for uploads.

##### How it works

The request is being checked if there is an uploaded file with the name in the `UPLOADS` array, if the file is provided and is valid it will be uploaded, otherwise it will be skipped.

```php
    /**
     * Auto save uploads in this list
     * If it's an indexed array, in that case the request key will be as database column name
     * If it's associated array, the key will be request key and the value will be the database column name 
     * 
     * @const array
     */
    const UPLOADS = ['image'];
```

In the above example, we added `image` column in our `UPLOADED` array, if that key is presented in our request, then the `image` file will be uploaded.

##### Uploads directory and name

By default, all uploads are stored in `data` directory, you can change the default uploads directory in `config/mongez.php` file in `repository` >> `uploadsDirectory` key.

```php
    'repository' => [
        'uploadsDirectory' => 'data',
    ],
```

> If sets to null, then it won't be used

This uploads directory will be the parent directory for all uploads, now for each repository there will be a standard pattern for storing files which is:

> repository-name/id/file-name.extension

So the full path wil lbe stored in database will look like:
> uploadsDirectory/repository-name/id/file-name.extension

For example:

```
data/users/123/my-picture.jpg
```

##### Keeping file names

By default all uploaded file names are kept as uploaded, you can control this behavior by adding `UPLOADS_KEEP_FILE_NAME` constant in your repository and set it to false.

```php
/**
 * If set to true, then the file will be stored as its uploaded name
 *
 * @const bool|null
 */
const UPLOADS_KEEP_FILE_NAME = false;
```

Or you can set it to all repositories in `config/mongez.php` in the `repository` options and set `keepUploadsName` to `false`|`true` 

```php
    'repository' => [
        'uploadsDirectory' => 'data',
        'keepUploadsName' => true,
    ],
```

##### Setting Uploads Directory

As mentioned earlier, the default directory for the repository is the repository name, but this can be changed by adding `UPLOADS_DIRECTORY` constant in the repository itself.

```php
/**
 * Uploads directory name
 *
 * @const string
 */
const UPLOADS_DIRECTORY = 'new-users';
```

In that case all uploads in this repository will be located as:

```
data/new-users/{id}/file-name.extension
```

#### The ARRAYBLE_DATA CONSTANT

This constant is responsible for storing arrays|object into database.

> If the column value is not presented in the request it will be stored as `[]`.

In MYSQL, the data in any column in that constant is json encoded and decoded on retrieval.

In MongoDB, it's stored as arrays|objects as MongoDB accepts arrays and objects.

```php
/**
 * Auto fill the following columns as arrays directly from the request
 * It will encoded and stored as `JSON` format, 
 * it will be also auto decoded on any database retrieval either from `list` or `get` methods
 * 
 * @const array
 */
const ARRAYBLE_DATA = ['permissions'];
```

#### The INTEGER_DATA CONSTANT

This constant is responsible for casting any column into an `integer`.

> If the column value is not presented in the request it will be stored as `0`.

```php

/**
 * Set columns list of integers values.
 * 
 * @cont array  
 */
const INTEGER_DATA = ['age', 'salary'];
```

#### The FLOAT_DATA CONSTANT

This constant is responsible for casting any column into an `float`.

> If the column value is not presented in the request it will be stored as `0`.

```php
/**
 * Set columns list of integers values.
 * 
 * @cont array  
 */
const FLOAT_DATA = ['tax', 'netSalary'];
```
#### The BOOLEAN_DATA CONSTANT

This constant is responsible for casting any column into an `boolean` value.

> If the column value is not presented in the request it will be stored as `false`.

```php
/**
 * Set columns list of integers values.
 * 
 * @cont array  
 */
const BOOLEAN_DATA = ['isActive', 'isPremiumAccount'];
```
#### The DATE_DATA CONSTANT

This constant is responsible for casting any column into an `dateTimestamp` value.

> If the column value is not presented in the request it will be skipped.

> All dates are parsed using Carbon Instance using the `Carbo::parse` method. 

```php
/**
 * Set columns list of integers values.
 * 
 * @cont array  
 */
const DATE_DATA = ['startsAt', 'endsAt'];
```

#### The WHEN_AVAILABLE_DATA CONSTANT

Sometimes some columns are not always updated, for example when user updating his profile, the `isApprovedByAdmin` column will not be sent to the request, but when the admin controls the user profile update, the `isApprovedByAdmin` column will be updated.

In this case to prevent any wrong updates for the column, adding the column to `WHEN_AVAILABLE_DATA` constant will make the repository manager to check first if the request has an incoming value for that column, if no value available in the request, the column updated will be ignored.

```php
/**
 * Add the column if and only if the value is passed in the request.
 * 
 * @cont array|true  
 */
const WHEN_AVAILABLE_DATA = ['isApprovedByAdmin'];
```

To make all columns optional, you can set the value of `WHEN_AVAILABLE_DATA` constant to be `true`, in this case all columns of the repository will be optional.

```php
/**
 * In this case all columns will be checked for its value in the request first.
 * 
 * @cont true  
 */
const WHEN_AVAILABLE_DATA = true;
```

### More Complicated Data

As the previous constants provide a nice and simple way to update data in the model, that is not always the case for all kind of data.

In this case, the `setData` method will help us to add additional data to our model.

```php
/**
 * Set any extra data or columns that need more customizations
 * Please note this method is triggered on create or update method
 * 
 * @param   Model $model
 * @param   \Illuminate\Http\Request $request
 * @return  void
 */
protected function setData($model, $request) 
{
    // do whatever you want here with the model
}
```

> Please note that this is an abstract method in all repository managers and `MUST` be implemented. 

> This method is called after managing all of the previous constants.

To check if this operation is an update or a create operation, check the model id.

```php
/**
 * Set any extra data or columns that need more customizations
 * Please note this method is triggered on create or update method
 * 
 * @param   Model $model
 * @param   \Illuminate\Http\Request $request
 * @return  void
 */
protected function setData($model, $request) 
{
    if ($model->id) {
        // now we're calling the `setData` method from the `update` method
    } else {
        $model->isApprovedByAdmin = false; // when creating only
    }
}
```

> There are more constants in the [MongoDB Manager](./mongodb-repository-manager) That works only with it. 

## List Constants And Methods

The previous constants and methods work only with `create` and `update` as a replacement for your own implementation. 

The same applies to the `list(array $options)` method, here are the available constants and methods.

```php
/**
 * Filter by columns used with `list` method only
 * 
 * @const array
 */
const FILTER_BY = [];

/**
 * Set all filter class you will use in this module
 * 
 * @const array 
 */
const FILTERS = [
    Filter::class
];

/**
 * Determine wether to use pagination in the `list` method
 * if set null, it will depend on pagination configurations
 * 
 * @const bool
 */
const PAGINATE = null;

/**
 * Number of items per page in pagination
 * If set to null, then it will taken from pagination configurations
 * 
 * @const int|null
 */
const ITEMS_PER_PAGE = null;

/**
 * Do any extra filtration here
 * 
 * @return  void
 */
protected function filter() 
{
    // 
}
```

Let's take it step by step.

## The Model Query property
When calling the `list` method, a new query is initialized from the repository model and set to `$this->query` property to be used later in the `select` and `filter` methods.


### The Filter method

This method is called once you call the `list` method, as this will help you filtering your query with various options.

Let's take an example to illustrate it in more depth:

`PostsController.php`
```php
$posts = $this->postsRepository->list([
    'status' => 'active'
]);
```

In the previous example we need to get only all active posts from our `PostsRepository` Class.

Now let's do our filter in the `filter` method:

`PostsRepository.php`

```php
/**
 * Do any extra filtration here
 * 
 * @return  void
 */
protected function filter() 
{
    // 
    $status = $this->option('status');

    if ($status) {
        $this->query->where('status', $status);
    }
}
```

Let's analyze our previous example.

First off, we've a `option` method that can bring us any value from the passed array to the `list` method.

So now we'll check if the `status` option is passed, if so we'll call the `query` property to do our filter.

> The `query` property is an instance of the provided model.

The option Method:
`option(string $key, mixed $defaultValue): mixed`

# A Very Important Concept about naming options

As the `list` method takes list of options, it's so important to pass to it a meaningful names that are not related to database columns.

For example, if we need to list all posts that belong to certain category, it should look like:

`PostsController.php`

```php

$posts = $this->postsRepository->list([
    'category' => 92,
]);
```

And in our repository:

`PostsRepository.php`

```php
/**
 * Do any extra filtration here
 * 
 * @return  void
 */
protected function filter() 
{
    // 
    $categoryId = $this->option('category');

    if ($category) {
        $this->query->where('category_id', $categoryId);
    }
}
```

DO NOT do as follows:

`PostsController.php`

```php
$posts = $this->postsRepository->list([
    'category_id' => 92,
]);
```

`PostsRepository.php`

```php
/**
 * Do any extra filtration here
 * 
 * @return  void
 */
protected function filter() 
{
    // 
    $categoryId = $this->option('category_id');

    if ($category) {
        $this->query->where('category_id', $categoryId);
    }
}
```

By using the first method it will ensure that we won't have to change every call we did to our posts repository if there are any changes occurred later. 

### The Filter By constant

Our Joker here is the `FILTER_BY` constant, as it will handle most of our query filters.

This filter contains list of options to be used in the `list()` method query.

It works by setting list of `FILTERS` in the `FILTERS` constants.

ِCheck how to set custom [filters in depth](./repository-filters). 

So now let's see how does it work in action.

`UsersRepository.php`

```php
/**
 * Filter by columns used with `list` method only
 * 
 * @const array
 */
const FILTER_BY = [
    '=' => [
        'status',
    ],
    'int' => [
        'category' => 'category_id',
    ],
    'in' => [
        'tags'
    ],
    'like' => [
        'title' => ['post_title', 'post_description'],
    ]
];

/**
 * Set all filter class you will use in this module
 * 
 * @const array 
 */
const FILTERS = [
    Filter::class
];
```

And here is our list method call:

`SomeController.php`
```php
$posts = $this->postsRepository->list([
    'status' => 'active',
    'category' => 123,
    'title' => 'The Big Title',
    'tags' => ['Tag 1', 'Tag 2'],
]);
```

Now let's examine each option one by one.

The `=` operator here we need to match the exact value, so our query will look like:

```php
$this->query->where('status', 'active');
```

The next operator is `int`, this works exactly like the `=` operator except it casts the value into integer one.

```php
$this->query->where('category_id', (int) $category);
```

Here is a full list of available default options:

```
'=' => 'Check if column is equal to the given value',
'>' => 'Check if column is greater than the passed value',
'<' => 'Check if column is les than the passed value',
'>=' => 'Check if column is greater than or equal the passed value',
'<=' => 'Check if column is less than or equal the passed value',
'like' => 'Check if column value is like passed value',
'in'   => 'Check if column is has any of the given array values',        
'notIn' => 'Check if column is has none of the given array values',
'inInt' => 'Check if column is has any of the given array of integer values',
'notInInt' => 'Check if column is has none of the given array integer values',
'null' => 'Check if column is null',
'notNull' => 'Check if column is not null',
'inBool' => 'Check if column value is matching one of the given boolean value',
'inBoolean' => 'Check if column value is matching one of the given boolean values',
'notInBool' => 'Check if column value is not matching any of given boolean values',
'inFloat' => 'Check if column value is matching any of the given float values',
'notInFloat' => 'Check if column value is not matching any of the given float values',
'int' => 'Check if column value is matching the given integer value',
'float' => 'Check if column value is matching the given float value',
'bool' => 'Check if column value is matching the given boolean value',
'boolean' => 'Check if column value is matching the given boolean value',
```

# Repository Events

Every repository triggers some events during its operations either before or after operation.

> Events here are using [Mongez Events System](./events).

There is an `EVENTS_LIST` constant that list all events that work with basic operations.

```php
/**
 * Event name to be triggered
 * If empty, the repository name will be used instead
 *
 * @const string
 */
const EVENT = '';

/**
 * List of events 
 *
 * @const array
 */
const EVENTS_LIST = [
    'listing' => 'onListing',
    'list' => 'onList',
    'creating' => 'onCreating',
    'create' => 'onCreate',
    'updating' => 'onUpdating',
    'update' => 'onUpdate',
    'saving' => 'onSaving',
    'save' => 'onSave',
    'deleting' => 'onDeleting',
    'delete' => 'onDelete',
];
```

Let's take an example to see how this work.

Assuming we're deleting a user, so we'll call the `delete` method, but we may need to do some actions before deleting the user like removing its profile image for instance.

A `users.deleting` event will be triggered, that can be listened to in the `mongez.php` config file in the `events` list.

> Again, if the `EVENT` constant is empty or not defined, the `NAME` constant value will be used as event namespace.

Every triggered event in the repository is namespaced with the event/repository name.

For example the `creating` event is triggered as `event|repositoryName.event` for example, `users.creating`.

Also, If `onDeleting` method is defined in the repository it will be called.

`UsersRepository.php`
```php
/**
 * {@inheritDoc}
 */
public function onDeleting($userModel, $userId)
{
    // do something 
}
```

In this case before the user model delete method is called, the `onDeleting` method will be called.

## Repository Events List

Here are the list of events with passed arguments.

| Event Name | Description | Repository Method Signature |
| -------- | -------- | -------- |
| `listing`     | Triggered Before executing list query.     |  `onListing($modelQuery): void`    |
| `list`     | Triggered After query method is executed, the collection list is sent and it must return collection as well.     |  `onList(Collection $collection): Collection`    |
| `creating`     | Triggered Before creating new record.     |  `onCreating($model, Request $request): void`    |
| `create`     | Triggered When the record is created.     |  `onCreate($model, Request $request): void`    |
| `updating`     | Triggered Before updating the record, the model with new data is sent in the first argument and the model with the old data sent in the third argument.     |  `onUpdating($model, Request $request, $oldModel): void`    |
| `update`     | Triggered after the record is updated, the model with new data is sent in the first argument and the model with the old data sent in the third argument.     |  `onUpdate($model, Request $request, $oldModel): void`    |
| `saving`     | Triggered Before creating or updating the record, the model with new data is sent in the first argument and the model with the old data sent in the third argument if the operation is update.     |  `onSaving($model, Request $request, $oldModel = null): void`    |
| `save`     | Triggered after the record is created updated, the model with new data is sent in the first argument and the model with the old data sent in the third argument if the operation is update.     |  `onSave($model, Request $request, $oldModel = null): void`    |
| `deleting`     | Triggered Before deleting the record.     |  `onDeleting($modelQuery, $recordId): void`    |
| `delete`     | Triggered after deleting the record.     |  `onDelete($modelQuery, $recordId): void`    |

> Please note that all event methods defined in the repository `MUST BE` defined as public.

# Repository Traits

All repositories use the [Repository Trait](./repository-trait), so you can access any repository from all repositories.

For Example:

`PostsRepository.php`
```php
/**
 * {@inheritDoc}
 */
public function setData($model, Request $request)
{
    $user = $this->usersRepository->getModel($request->user_id);
} 
```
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
- Traits
    - [Repository Trait](./repository-trait)
- Helpers
    - [repo()](./helper-functions#repo)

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
There are two repository managers in Mongez, one for MYSQL and one for MongoDB databases.

Each one will make working with data in models very much easier.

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

The same applies to the `list(array $options)` method.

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
 * Manage Selected Columns
 *
 * @return void
 */
protected function select()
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

/**
 * Get a specific record with full details
 * 
 * @param  int id
 * @return mixed
 */
public function get(int $id) 
{
    //
}
```
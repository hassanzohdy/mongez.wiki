# Api Controller

This Api Controller class is an abstract manager `class` that will manage all api responses.

# Class Namespace

`HZ\Illuminate\Mongez\Managers\ApiController`

> This class extends `Illuminate\Routing\Controller`.

# Base Controller

Every Generated Api Controller from the `engez:module` contains the responsible repository that will manage most of the database requests.

`PostsController`

```php
use HZ\Illuminate\Mongez\Managers\ApiController;

class PostController extends ApiController
{
    /**
     * Repository name
     * If provided, then the repository property will be the object of the repository
     * 
     * @const string
     */
    protected const REPOSITORY_NAME = 'posts';
}
```

Here in `PostsController` class, the `posts` repository will be the main repository.

To access the repository from any method in the class, use the `$this->repository` method.

For example:


`PostsController`

```php

use HZ\Illuminate\Mongez\Managers\ApiController;

class PostController extends ApiController
{    
    /**
     * Repository name
     * If provided, then the repository property will be the object of the repository
     * 
     * @const string
     */
    protected const REPOSITORY_NAME = 'posts';

    /**
     * {@inheritDoc}
     */
    public function index()
    {
        return $this->success([
            'posts' => $this->repository->list([
                'published' => true,
            ]),
        ]);
    }
}
```

Here we defined the main usable repository as `posts` in the `REPOSITORY_NAME` constant, then we used the `PostsRepository` object using the `$this->repository` property.


# Methods List

The Api Controller provides list of helpful methods that will make it easier to return proper response based on the request type.

- [success](#success)
- [badRequest](#badRequest)
- [notFound](#notFound)
- [send](#send)

# success
Method signature:
`protected success(array $data = []): Response`

This method returns data with success response with status response code `200`.

This will be mainly the main method to be used to return normal responses. 

> If the method didn't receive any arguments, `['success' => true]` will be returned. 

### Triggered Event
This method triggers `response.success` event with the following event callback signature:

```
callback(array $data)
```

# notFound

Method signature:
`protected notFound(array $data = []): Response`

Use this method when the document is not found.

This will return a `404` response code.

### Triggered Event
This method triggers `response.notFound` event with the following event callback signature:

```
callback(array $data)
```

# badRequest

Method signature:
`protected badRequest(array|MessageBag|string $data): Response`

Use this method with validation errors.

This will return a `400` response code.

This method accepts array of errors, string, or validation errors.

### Triggered Event
This method triggers `response.badRequest` event with the following event callback signature:

```
callback(array $data)
```

# send

Method signature:
`protected send(array $data, int $statusCode): Response`

This method sends the response with the given status code.

> All previous methods return this method internally.

### Triggered Event
This method triggers `response.send` event with the following event callback signature:

```
callback(array $data, int $statusCode)
```

# Repositable

This class uses [RepositoryTrait](./repository-trait).
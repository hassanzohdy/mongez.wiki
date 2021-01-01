# Events

Mongez Provides a nice and simple Event System that will make working with events easier.

# Calling The Event class

You can inject the event class in any controller, and the event object is already injected in any [Repository](./repositories).

`HomeController.php`

```php
<?php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use HZ\Illuminate\Mongez\Events\Events;

class HomeController extends Controller
{
    /**
     * {@inheritDoc}
     */
    public function index(Request $request, Events $events) 
    {
        // do something with events
    }
}
```

# Events Listeners

You can listen/subscribe to any event from the `mongez.php` config file in the `events` list.

`config/mongez.php`

```php
...
`events` => [
    'users.update' => [
        [App\Modules\Posts\Events\UpdateUser::class, 'updateAuthors'],
    ]
]
```

Every event listener is an array, each element in the array is another array, the first value is the subscribing event class and the second value is the method that will be called.

So our event name is `users.update` and the event subscriber class is `App\Modules\Posts\Events\UpdateUser::class` and the called method will be `updateAuthors`.

> You can subscribe as much as you want for every event.

This will be quite helpful if you're using MongoDB for database, if you want to the post author when the author updates his/her information.

# Triggering Methods

You can trigger any event from anywhere in the application using the `trigger` method.

`HomeController.php`

```php
<?php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use HZ\Illuminate\Mongez\Events\Events;

class HomeController extends Controller
{
    /**
     * {@inheritDoc}
     */
    public function index(Request $request, Events $events) 
    {
        if ($request->updateUser) {
            $userModel = repo('users')->getModel($request->user);
            $events->trigger('users.update', $uerModel);
        }
    }
}
```

# Where Listeners Should Be Located

As Mongez creates modules, an `Events` directory should be created inside the module directory and all subscribers should be located in that directory. 

For example if the `Posts` module will listen to `Users` module, then `Posts` module should have `Events` directory and `UsersListenersEvent` for example should be created inside it.


# Passed Data

When the event is triggered, it can send any number of arguments to all listeners.

For example, if we've the following events list:

`config/mongez.php`

```php
'event' => [
    'myEvent' => [
        [ClassA::class, 'handle'],
    ]
]
```

`SomeClass.php`

```php
$events->trigger('myEvent', 'welcome', 200, false);
```

Now we can receive these values in the handle method:

`ClassA.php`

```php
<?php

class ClassA
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        echo $message; // welcome
    } 
}
```

So whatever you pass as arguments in the `trigger` method will be sent to the subscribing method.

# Returning Value

As the event can have many listeners, if any listener returned `false`, the event will be stopped at that event.

For example if we've the following event structure:

`config/mongez.php`

```php
'events' => [
    'myEvent' => [
        [ClassA::class, 'handleA'],
        [ClassB::class, 'handleB'],
        [ClassC::class, 'handleC'],
    ]
]
```

`SomeClass.php`
```php
$events->trigger('myEvent');
```

What will happen here is the Events Handler will call the `ClassA::handleA` method first, if the method didn't return `false` then it will call `ClassB::handleB` and so on.

So if the `ClassB::methodB` returned `false`, the `ClassC::handleC` method will not be called and the event dispatcher will stop at `ClassB::handleB`.

## Changing First Passed Value

If any subscribing method to the event is returning a value rather than `false`, it will change the first passed value to the next event subscribers.

For example if we've the following example:


`config/mongez.php`

```php
'event' => [
    'myEvent' => [
        [ClassA::class, 'handle'],
        [ClassB::class, 'handle'],
        [ClassC::class, 'handle'],
    ]
]
```

`ClassA.php`

```php
<?php

class ClassA
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        return 'Thanks';
    }
}
```

`ClassB.php`

```php
<?php

class ClassB
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        echo $message; // Thanks
    }
}
```



`ClassC.php`

```php
<?php

class ClassC
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        echo $message; // Thanks
    }
}
```

`SomeClass.php`
```php
$events->trigger('myEvent', 'welcome', 200, false);
```

As the first event subscriber `ClassA::handle` method returned a value, then the first passed argument to the next events will be changed to that value.

# Capturing the last returned value

If the event trigger is waiting for a value to be returned from any event listener, then it will be the last returning value from the event listeners.

For Example:


`config/mongez.php`

```php
'event' => [
    'myEvent' => [
        [ClassA::class, 'handle'],
        [ClassB::class, 'handle'],
        [ClassC::class, 'handle'],
    ]
]
```

`ClassA.php`

```php
<?php

class ClassA
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        return 'Thanks';
    }
}
```

`ClassB.php`

```php
<?php

class ClassB
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        return 'Yay!';
    }
}
```

`ClassC.php`

```php
<?php

class ClassC
{
    /**
     * Subscribe to myEvents event
     * 
     * @param  string $message
     * @param  float $salary
     * @param  boolean $isApprovedAccount
     */
    public function handle(string $message, float $salary, bool $isApprovedAccount)
    {
        
    }
}
```


`SomeClass.php`
```php
$value = $events->trigger('myEvent', 'welcome', 200, false); 

echo $value; // Yay!
```

As the order in `myEvent` event is calling `ClassA::handle` then `ClassB::handle` then `ClassC::handle`, the event dispatcher will check if the `ClassA::handle` method returns a value, if so it will capture and keep it internally, if not then it will check the second subscriber `ClassB::handle` and so on until last subscriber.

In our previous example, the `ClassA::handle` method return `Thanks` and `ClassB::handle` method returned `Yay!` and the last subscriber `ClassC::handle` didn't return nothing, in that case the final returning value from the trigger will be `Yay!`.
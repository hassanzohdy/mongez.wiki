
# Items
Every item is just a `Fluent` class that is used to dynamically set/get data in the class.

The main purpose for items here is to manage what type of data that you want to send in `json` responses as you may not want to send all fetch columns from the table or even modify some values.

Let's assume we want to list of users that has the following columns in the `users` table:

`id`, `first_name`, `last_name`, `email`, `password`, `image`

For example let's say we want the response of each user be like:

```json
{
    "id": 41,
    "email": "john.doe@example.com",
    "image": "https://mysite.com/public/images/john-doe.jpg",
    "name": {
        "first": "John",
        "last": "Doe",
        "full": "John Doe"
    }
}
```

So we need to do two things here, adjusting the `name` property and setting a full `image url` path for each user.

So our `app/Items/User/User.php` class should look like:

```php

namespace App\Items\User;

use App\Managers\Item;

class User extends Item 
{
    /**
     * Set the data that should be sent in response
     * 
     * @return array
     */
    public function send(): array
    {
        return [
            'id' => $this->id,
            'email' => $this->email,
            'image' => url('images/' . $this->image),
            'name' => [
                'first' => $this->first_name,
                'last' => $this->last_name,
                'full' => $this->first_name . ' ' . $this->last_name,
            ],
        ];
    }  
}
```

Also peer in mind that `Items` should be used in [repositories](#repositories) in the `list` method.

# Contracts

Interfaces play a major role in your application logic as it makes it more easier to implement different kind of usage with same layer.

Most popular use for the `interfaces` are the database example.

> It's always preferable to have a contract when there'd be an integration between modules.

# Creating New Interfaces

By default, the `Contracts` directory is not created, as its not always necessary for a module to create an interface directory for it.

But if the module will provider some internal services for other modules, its `highly recommended to create a contract for it`.
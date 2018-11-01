## Welcome to the JM API Node Boilerplate wiki!

The boilerplate follows an architecture inspired by Domain Driven Design and Clean Architecture. It implies in some patterns and methodologies having to be followed to ensure the separation of concerns and make the codebase more maintainable and designed for flexible architecture.

***

* separate core business logic from implementation details
* be independent of any database, framework or service
* use simple pure functions whenever possible
* make the project easy to scale “horizontally”
* make the project easy to test
* use type system primarily to communicate the “ubiquitous language” of the core domain

### Mental model for storing events
Long story short, a better way to think about event storage is this:
> There are multiple event lists (event streams) and each one contains events that correspond to a different aggregate

### The big picture
Even though “action causes reaction” statement is correct, it doesn’t really tell you much on how a command is created, captured or validated, how invariants (business rules) are ensured or how to deal with coupling and separation of concerns.

For this to explain it’s useful to be aware of the “big picture” upfront:
![big picture diagram components](https://docs.google.com/drawings/d/e/2PACX-1vS3BEYLVrsrNufyp8UhfJ43KNi_QFs8J95C49A4PVud7ZcqnAJF9NLjy91RVts1kEN4eCuqpVMrUjKr/pub?w=960&amp;h=720)

But with so many components in the system, it can be difficult to “see the forest for the trees”.

![Onion architecture](https://docs.google.com/drawings/d/e/2PACX-1vSSs_mGkNqVsoNvyWcJK5zO0KZlaoJH5JGkFkxu-cY7yO0PDK-NNq4RRDXXLGYAUO2AHFfzboqAtA47/pub?w=960&h=720)

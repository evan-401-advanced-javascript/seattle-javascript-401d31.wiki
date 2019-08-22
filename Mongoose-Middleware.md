Mongoose middleware (aka known as pre and post hooks) allows for control to passed to functions while asynchronous code is called. There are four categories of middleware. Document middleware, model middleware, aggregate middleware and query middleware. Each of these middleware types supports pre and post hooks. 

Pre hooks will run sequentially chaining together with the use of next(). Pre hooks can be useful in situations where you want to run complex validation or logging. If there is an error in a pre hook then the next middleware will not be called and an error will be returned.


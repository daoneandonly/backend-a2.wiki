# What is Mongoose

I picked the topic 'Use Mongoose to object model your database' and researched it. Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. Mongoose supports both promises and callbacks.
Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

## Using Mongoose
To use mongoose you must first install it via the terminal.

```
npm install mongoose --save
```

After that we need to make a connection to our database with mongoose.
```
const mongoose = require('mongoose');
mongoose.connect(process.env.DB_URI, {
	useNewUrlParser: true,
	useUnifiedTopology: true

const db = mongoose.connection;
});
```

## Why should I use mongoose?

My feature is login/register and Mongoose makes it easier to interface with your database. By offering additional interface features like MongoDB validation, schema's and constructing better documents. It's an abstraction layer on top of MongoDB. Because you'll get alot of data of the users who are registering I thought it would be a good addition to the team application for a good and clear vision of all the incoming data.


## Mongoose features

Within Mongoose you can use the validator, here's how to set it up

At first, install it.
```
npm install mongoose validator
```

After that

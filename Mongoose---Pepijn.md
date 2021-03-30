![mongoose](https://user-images.githubusercontent.com/59015908/112973010-268bb280-9151-11eb-84c3-ea9672f69545.jpg)
# What is Mongoose

I picked the topic 'Use Mongoose to object model your database' and researched it. Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment. Mongoose supports both promises and callbacks.
Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box.

## Using Mongoose
To use mongoose you must first install it via the terminal.

```
npm install mongoose --save
```

After that we need to make a connection to our database with mongoose.
```javascript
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

After that declare it into your code.
```javascript
const validator = require('validator')
```

You can make different schemas. It can be very nice and clean to make a different folder for all your models and schemas and make them like the following:
```javascript
const emailSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    validate: (value) => {
      return validator.isEmail(value)
    }
  }
})

module.exports = mongoose.model('Email', emailSchema)
```
We can give our schema various options like: type, required, unique, lowercase and now we can validate our email value and it will validate if the email is a real email. The other ones can also be very handy for a login/register feature. With the unique: true, all email's have to be unique and all emails will return in lowercase to the database.

At the end of the code we export this schema which means we can import it into our javascript file like so:
```javascript
const emailSchema = require('./models/emailSchema');
```

After we did this we can see all the incoming data in our database and we are using Mongoose succesfully.

## Sources
Mongoose. (n.d.). Mongoose v5.12.2: Getting Started. Mongoosejs. https://mongoosejs.com/docs/index.html

Nick Karnik. (2019, June 7). Introduction to Mongoose for MongoDB. FreeCodeCamp.Org. https://www.freecodecamp.org/news/introduction-to-mongoose-for-mongodb-d2a7aa593c57/#:%7E:text=by%20Nick%20Karnik-,Introduction%20to%20Mongoose%20for%20MongoDB,of%20those%20objects%20in%20MongoDB.
# Research for using API
I chose the topic **#8 - Fetch a public external API from the server and render that data**.
I was really interested on how you can use API with node & express.

## What is an API
API stands for Application Programming Interface. API is the messenger that takes request and tells a system what you want to do. And then returns a response back to you.

Example:  
You sit at the table to order food in a restaurant you have an menu in front of you with food to choose from. 
And the kitchen is preparing that food for you and deliver it back to you. But the critical thing in between them is the waiter, who is the API in this example. The waiter takes your request tells the kitchen (system) what to do and delivers the response back to you.

## Request NPM package
I've downloaded an NPM package called request. Request is designed to be the simplest way possible to make http calls. It supports HTTPS and follows redirects by default. You can use it with some parameters: **error, response & body** . And it looks something like this:
```javascript
const request = require('request');
request('http://www.google.com', function (error, response, body) {
  console.error('error:', error); // Print the error if one occurred
  console.log('statusCode:', response && response.statusCode); // Print the response status code if a response was received
  console.log('body:', body); // Print the HTML for the Google homepage.
});
```
## Unsplash API

I want to use the Unsplash API to get some nice images to do some inspiration for your next vacation.
So first I read some thing in the documentation about this API.  

You have to get a personal access key to use the API.
And to access the API I have to use the following line:   
https://api.unsplash.com/photos/?client_id=YOUR_ACCESS_KEY. 

  
In combination with the request API it would look something like this:
```javascript
request("https://api.unsplash.com/photos?client_id=MyKeyHere", function (error, response, body){
        if(error){
          console.log("ERROR!!!");
        } else{
          console.log(body);
        }
      });
```

But if you use that API key you have to be very careful with it. It is a personal key so you don't want to upload that key in to you're Github page. And to do that you can add it do your dotenv file like this:
```javascript
API_KEY= your key here
```
And for your app.js to recognise your API key you have to do the following:
```javascript
const api_key = process.env.API_KEY;
```

I've used this Unsplash API to render a new page with images and some data of the creators.
So instead of the example above 
```javascript 
else{ console.log(body)
```

I used it to render the data from the API on a new page 
```javascript 
res.render('pages/bucketlist/imagesGrid', {title: 'images grid', imagesGridData: JSON.parse(body)}); 
```

## JSON formatter chrome extension
To test the data in the browser I've also downloaden a chrome extension called JSON formatter. 
Normally the data get shown like the image shown under and it is a mess and hard to read.
![Screenshot 2021-03-28 at 22 05 11](https://user-images.githubusercontent.com/60734114/112766633-db6b8580-9012-11eb-8f93-cb721c413b61.png)

And this extension shows the data more structured like JSON file:
![Screenshot 2021-03-28 at 22 05 05](https://user-images.githubusercontent.com/60734114/112766631-da3a5880-9012-11eb-8765-333e012d35b1.png)



### Sources:
* https://unsplash.com/documentation#list-photos
* https://www.mulesoft.com/resources/api/what-is-an-api
* https://www.npmjs.com/package/request

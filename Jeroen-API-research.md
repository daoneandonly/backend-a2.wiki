# Research for using API
I chose the topic **#8 - Fetch a public external API from the server and render that data**.
I was really interested on how you can use API with node & express.

## What is an API
API stands for Application Programming Interface. API is the messenger that takes request and tells a system what you want to do. And then returns a response back to you.

Example:  
You sit at the table to order food in a restaurant you have an menu in front of you with food to choose from. 
And the kitchen is preparing that food for you and deliver it back to you. But the critical thing in between them is the waiter, who is the API in this example. The waiter takes your request tells the kitchen (system) what to do and delivers the response back to you.

## NPM packages
I've did some research to some packages that you can use for making HTTP requests.
- **Standard HTTP library** : You can use it without downloading any packages. But the downside of this standard HTTP library is that it isn't that user friendly. You still need a lot of code for your API. But I think there are better alternatives for my usage.


- **Request** : Request makes things a lot easier for the user. You need less code to start using the API. And the code is easier to read for me as an non expert. 

- **Axios** : Axios is a Promise based HTTP client. With promises you have an advantage when you dealing with more complicated code. But my code is not that complicated so I don't think this is the best option for this API. Maybe if the code was more complicated I could have a better use for Axios.

- **SuperAgent** : Superagent is similar to Axios. Some things that you can do with this package is a chain requests like query(). And you dont have to parse the JSON response yourself.


## Request NPM package
I've downloaded an NPM package called request. Request is designed to be the simplest way possible to make http calls. It supports HTTPS and follows redirects by default. I've chose this package because it used by a lot of people so if I run in to any problems there is more information to find on google. And the package is shorter and more simple than the basic HTTP library, so easier to understand for me as a non expert.


```javascript
npm install request
```
and 
```javascript
const request = require('request');
```
 You can use it with some parameters: **error, response & body** . And it looks something like this:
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

To access the data from the API is really simple. I've used EJS before and you can use this to render the data.
```JSON
"urls": {
      "raw": "https://images.unsplash.com/photo-1612831818665-20956fccb5ee?ixid=MnwyMTg2ODN8MXwxfGFsbHwxfHx8fHx8Mnx8MTYxNzAwNzc1MA&ixlib=rb-1.2.1",
      "full": "https://images.unsplash.com/photo-1612831818665-20956fccb5ee?crop=entropy&cs=srgb&fm=jpg&ixid=MnwyMTg2ODN8MXwxfGFsbHwxfHx8fHx8Mnx8MTYxNzAwNzc1MA&ixlib=rb-1.2.1&q=85",
      "regular": "https://images.unsplash.com/photo-1612831818665-20956fccb5ee?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwyMTg2ODN8MXwxfGFsbHwxfHx8fHx8Mnx8MTYxNzAwNzc1MA&ixlib=rb-1.2.1&q=80&w=1080",
      "small": "https://images.unsplash.com/photo-1612831818665-20956fccb5ee?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwyMTg2ODN8MXwxfGFsbHwxfHx8fHx8Mnx8MTYxNzAwNzc1MA&ixlib=rb-1.2.1&q=80&w=400",
      "thumb": "https://images.unsplash.com/photo-1612831818665-20956fccb5ee?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=MnwyMTg2ODN8MXwxfGFsbHwxfHx8fHx8Mnx8MTYxNzAwNzc1MA&ixlib=rb-1.2.1&q=80&w=200"
    }
```
And if I want to get one of the images like the small one I have to use urls.small. And I choose a small sized image so that the page won't have to render that long, the raw image is really big. I use the following line of code with EJS. 
```javascript
<img src="<%=imagesGridData[1].urls.small %>" alt="">
```
And the same you can do for all the other information in a loop so you get all the information and images and the result with some styling looks like this:
<img width="1381" alt="Screenshot 2021-03-29 at 10 54 09" src="https://user-images.githubusercontent.com/60734114/112812256-31751300-907d-11eb-9ea6-168a09c4a501.png">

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
* https://chrome.google.com/webstore/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa
* https://www.twilio.com/blog/2017/08/http-requests-in-node-js.html

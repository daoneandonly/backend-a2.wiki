# Research for using API

NPM to use request
https://www.npmjs.com/package/request

you can use it with some parameters:  
**error, response & body**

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

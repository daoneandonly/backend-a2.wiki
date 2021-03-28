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
To test the data in the browser I've also downloaden a chrome extension called JSON formatter. 
Normally the data get shown like the image shown under and it is a mess and hard to read.
![Screenshot 2021-03-28 at 22 05 11](https://user-images.githubusercontent.com/60734114/112766633-db6b8580-9012-11eb-8f93-cb721c413b61.png)

And this extension shows the data more structured like JSON file:
![Screenshot 2021-03-28 at 22 05 05](https://user-images.githubusercontent.com/60734114/112766631-da3a5880-9012-11eb-8765-333e012d35b1.png)
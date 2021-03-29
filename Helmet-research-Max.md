<img width="216" alt="Screenshot 2021-03-29 at 15 08 01" src="https://user-images.githubusercontent.com/51541543/112841477-ce957300-90a0-11eb-9c6b-73fe0a4517a2.png">

# Helmet 

## What is helmet?

According to helmet themselves, is helmet a connect-style middleware which is compatible with frameworks like express. Connect is a HTTP server framework that glues various middleware together that handle requests. Helmet contains 11 smaller middle-wares within it. 

``` 
// This
app.use(helmet());

// Is the same as this
app.use(helmet.contentSecurityPolicy());
app.use(helmet.dnsPrefetchControl());
app.use(helmet.expectCt());
app.use(helmet.frameguard());
app.use(helmet.hidePoweredBy());
app.use(helmet.hsts());
app.use(helmet.ieNoOpen());
app.use(helmet.noSniff());
app.use(helmet.permittedCrossDomainPolicies());
app.use(helmet.referrerPolicy());
app.use(helmet.xssFilter());
```

Helmet helps to make your application more secure and safe for your users. It achieves this by setting various HTTP headers. There is a lot of info in HTTP headers that hackers can use. For example in the header it says "X-Powered-By: Express" that lets everyone know that express is used. By knowing that express is used hackers can look for vulnerabilities that are specific to express. 

## Using helmet

To use helmet you must first install it via the terminal.

``` 
npm install helmet
``` 

After that you gotta write the following in your server to make sure it runs.

``` 
const express = require("express");
const helmet = require("helmet");

const app = express();

app.use(helmet());
```



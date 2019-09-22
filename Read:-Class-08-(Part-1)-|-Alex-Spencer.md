# Read: Class 08 (Part 1) | Alex Spencer

## Video: Express JS Crash Course

### Material(s): https://www.youtube.com/watch?v=L72fhGm1tfE

#### Express.js: 
- Express is a backend framework for Node.js. It is fast, unopinionated, and minimalist. Compared to Django for PHP/Python. It is not comparable to client-side frameworks such as React, Vue, Angular, etc. You can use Express to call APIs from the front-end, and then get a JSON output. Then manipulate on the front-end to render whatever you want to the page. 
- When using Express, you have to require express in server.js, then init express by `const app = express();` Then you create your endpoints. `app.get(‘/‘, function (req, res) { then manipulate your req and res }`. Then you must install a listener for PORT. `app.listen(5000)`. The request and response function is a callback function. Lastly, there is a body parser that comes with Express, which can be very useful. 
- `app.use();` is middleware.
- Anywhere in any file, if you do `module.exports = [name of object or something]`, you can then IMPORT that into your backend server using `const [name] = require(‘path’);` 
- When building routes, by using “:id”, which we used a bunch of times.. that’s just a URL PARAMETER. You can use REQ to get whatever is in there. THIS IS COOL. You can access by using `req.params.[whatever]`, he used id in the video. 
- `req.body` = whatever type of object you’re POSTING in your POST route. 
- Routes: 
   * `app.get();`
   * `app.post();` 
   * `app.put();` 
   * `app.delete();` 
   * Etc! 
- Request: 
   * Includes params, query strings, url parts, etc. 
- Response: 
   * Use this object to send back JSON data, render a template, etc. 
   * `res.[anything]` returns that specific thing. There are many methods. For example, there is res.send, and what we have used most is the res.json. Then that provides json. 
- req is an object containing information about the HTTP request that raised the event. In response to req, you use res to send back the desired HTTP response.

## Article: Using middleware

### Material(s): https://expressjs.com/en/guide/using-middleware.html

#### Express.js: 

- An express application is basically a series of middleware function calls. 
- "Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. The next middleware function is commonly denoted by a variable named next."

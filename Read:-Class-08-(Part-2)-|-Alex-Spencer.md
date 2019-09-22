# Read: Class 08 (Part 2) | Alex Spencer

## Article 1: Routing

### Material(s): https://expressjs.com/en/guide/routing.html

#### Express Middleware and Routing: 
- "Routing refers to how an application’s endpoints (URIs) respond to client requests."
- Route requests are the bits of code that correspond to HTTP requests: app.get(), app.post(), etc. the verb describes the route. 
- app.use() describes which bit of middleware to use. 
- CRUD = 
   * C: Create (**post**)
   * R: Read (**get**)
   * U: Update (**put**)
   * D: Delete (**delete**)
- Route Paths: The path defined in the route function call. i.e. `app.get('/insertthinghere')`
- Route Parameters: The URL components that can be called using `req.params`. i.e. `app.get('/thing/:id')`
- Route Handlers: Route handlers are important in that they provide multiple callback functions that behave like middleware to handle route requests. They are simple. They are functions that go into the Route Parameters section like so: `app.get('/example/a', function (req, res) {res.send('Hello from A!')})`
- Response Methods: these are the methods of which you can apply to req and res. 
   * res.download(): Prompt a file to be downloaded.
   * res.end(): End the response process.
   * res.json(): Send a JSON response.
   * res.jsonp(): Send a JSON response with JSONP support.
   * res.redirect(): Redirect a request.
   * res.render(): Render a view template.
   * res.send(): Send a response of various types.
   * res.sendFile(): Send a file as an octet stream.
   * res.sendStatus(): Set the response status code and send its string representation as the response body.
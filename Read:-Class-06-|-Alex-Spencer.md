# Read: Class 06 | Alex Spencer

## Article 1: HTTP: The Protocol Every Web Developer Must Know - Part 1

### Material(s): https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177

#### HTTP Request Basics:

- What does HTTP stand for? Hypertext Transfer Protocol. "It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web."
- HTTP allows for communication between hosts and clients, typically over TCP/IP, and it makes very little assumptions about configuration. As a result, this is why HTTP is a stateless protocol. 
- Communication takes the form of a **request/response pair**. 
- Web requests messages are are the heart of web communication, and take the form of URL (Uniform Resource Locators). 
- "URLs reveal the _identity of the particular host with which we want to communicate_, but the _action that should be performed on the host is specified via HTTP verbs_."
- Request Verbs: 
   * "GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource."
   * "POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource."
   * "PUT: update an existing resource. The payload may contain the updated data for the resource.
   * "DELETE: delete an existing resource."
- Some lesser used Request Verbs: 
   * "HEAD: this is similar to GET, but without the message body. It's used to retrieve the server headers for a particular resource, generally to check if the resource has changed, via timestamps."
   * "TRACE: used to retrieve the hops that a request takes to round trip from the server. Each intermediate proxy or gateway would inject its IP or DNS name into the Via header field. This can be used for diagnostic purposes."
   * "OPTIONS: used to retrieve the server capabilities. On the client-side, it can be used to modify the request based on what the server can support."
- Status Codes: 
   * 200 codes are successful HTTP requests. 
   * 300 codes are redirections. 
   * 400 codes are client errors. 
   * 500 codes are server errors. 
- What makes up a fundamental HTTP Request? **URLs, Verbs, and Status Codes.**
- Request or Response messages must have the following structure: 
   `message = <start-line>`
          `*(<message-header>)`
          `CRLF`
          `[<message-body>]`
`<start-line> = Request-Line | Status-Line`
`<message-header> = Field-Name ':' Field-Value`

#### HTTP Requests and ExpressJS: 
- When dealing with HTTP messages in ExpressJS (likely as part of nodeJS): 
   * Read URL fragments and request headers.
   * Write response headers and body. 
- ExpressJS request-related API: 
   * "req.body: get the request body.
   * req.query: get the query fragment of the URL.
   * req.originalUrl
   * req.host: reads the Host header field.
   * req.accepts: reads the acceptable MIME-types on the client side.
   * req.get OR req.header: read any header field passed as argument."
- ExpressJS response-related API: 
   * "res.status: set an explicit status code.
   * res.set: set a specific response header.
   * res.send: send HTML, JSON or an octet-stream.
   * res.sendFile: transfer a file to the client.
   * res.render: render an express view template.
   * res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302."
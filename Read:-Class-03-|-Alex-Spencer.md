# Read: Class 03 | Alex Spencer

## Video: What The Heck Is An Event Loop Anyway? 

### Material(s) https://www.youtube.com/watch?v=8aGhZQkoFbQ

### What The Heck Is An Event Loop Anyway? 

 - Start by understanding what JavaScript is! JavaScript is a single-threaded, non-blocking, asynchronous, concurrent language. There are call stacks, event loops, callback queues, APIs, and other stuff! So what does V8 have? 
    * V8 has a call stack and a heap. The V8 runtime environment doesn’t have basic Javascript things in its call stack. Web APIs are what provide this. Things like: DOM, Ajax (http requests), setTimeout, etc. THEN, there are event loops and callback queues. 
- Single-threaded languages introduce problems with blocking. Why is this a problem? We use browsers. 
- The solution? Asynchronous callbacks! Concurrency and the event loop.  
- The event loop takes things running in Web APIs, that when they finish, get pushed into a task queue, and then the event loop throws them back into the call stack, which is when they’re executed. 

## Article: The Node.js Way - Understanding Error-First Callbacks

### Material(s): http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/

### What is an error first callback? 
- "The first argument of the callback is reserved for an error object. If an error occurred, it will be returned by the first err argument."
- "The second argument of the callback is reserved for any successful response data. If no error occurred, err will be set to null and any successful data will be returned in the second argument."
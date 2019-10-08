# Read: Class 18 (Part 1) | Alex Spencer

## Node.js event emitter explained

### Material(s): https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a

- Basically, node.js has objects, called emitters, that emit events that call listener objects to be called. 
- EventEmitter Class: `eventEmitter.on()`, which allows one or more function to be attached to named events emitted by the object. 

## Event-Driven Programming in Node.js

### Material(s): https://alligator.io/nodejs/event-driven-programming/

- Event-Driven Programming makes use of some basic concepts: event handlers (callback functions that are called when the event is triggered), and the main loop, which listens for events triggered by event handlers.
- Event Emitter: a node module that facilitates event-driven programming. 
- A basic example of using an event emitter is when somebody joins a chatroom and you wish to notify those already in the chatroom about their arrival. 
- There are on and emit methods, so in the chatroom example, you'd emit when the user logs in, and use on to notify those in the chatroom of their arrival. 
# Read: Class 18 (Part 3) | Alex Spencer

## Article: Namespaces & Rooms & Default Rooms

### Material(s): https://socket.io/docs/rooms-and-namespaces/

#### Namespaces
- Socket.io allows devs to 'namespace' our sockets. Basically, assigning different endpoints or paths (to paraphrase the socket.io docs). 
- The default is '/', and can be identified by either `io.sockets` or simply `io`. 
- To custom create a namespace, you have to use certain code syntax, calling on the `of` function on the server-side. then on the client-side, you tell your Socket.io to connect to that namespace. 
   * `const nsp = io.of('/my-namespace');
nsp.on('connection', function(socket){
  console.log('someone connected');
});
nsp.emit('hi', 'everyone!');`

- Which looks like this on the client-side: 
   * `const socket = io('/my-namespace');`

#### Rooms
- Rooms are arbitrary channels that sockets can either `join` or `leave`. 
- Join looks as follows: 
   * `io.on('connection', function(socket){
  socket.join('some room');
});'

- And then you can use either `to` or `in` when broadcasting or emitting: 
   * `io.to('some room').emit('some event');` 

#### Default Rooms
- Each socket has one of the following identifications: random, unguessable, unique `Socket#id`. 
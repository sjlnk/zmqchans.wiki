## Core principles

Creating ZMQ sockets can often be performed with just one `socket` function call.



Every `Socket` object has four channels associated with it: `:in`, `:out`, `:ctl-in` and `:ctl-out`.

`:in` and `:ctl-in` are the way to communicate with the underlying ZMQ sockets. Those channels are meant only for outgoing commands and messages. You shall only send data to them.

`:out` and `:ctl-out` are the way to get information out of the underlying ZMQ sockets. Those channels are meant only for incoming status replies and messages. You shall only receive from them.

### :in

Sending messages to `:in` delivers them to the underlying ZMQ socket for sending out. You can send byte-arrays, strings or collections of them by default (without transducers).

### :out

Incoming messages from ZMQ sockets are delivered to :out channels. Data is 







It's recommended that you use the API using `utils` tools but if you want to operate on `core.async` channel level, you are free to do so, of course.
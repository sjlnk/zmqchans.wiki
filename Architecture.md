For each context there is one injector thread (`injector-thread`), one ZMQ socket polling (`zmq-thread`) thread and arbitrary number of ZeroMQ sockets. In ordinary circumstances one context is enough for an application.

`injector-thread` polls the input channels of each socket in the particular context and injects those messages to the `zmq-thread` using an internal signal only ZMQ socket. Injection data is passed by a `core.async` channel.

`zmq-thread` polls the ZMQ sockets, including the injection signaler socket. `zmq-thread` is the only way to access ZMQ sockets, ensuring thread-safety. `zmq-thread` executes functions passed in to `ctl-in` channel and injected via `injector-thread`. This allows user to have arbitrary access to control socket's state. Return values are forwarded to `ctl-out` channel. `zmq-thread` forwards messages coming to `in` channel, injected via `injector-thread`, to the underlying ZMQ socket. Incoming messages coming to ZMQ socket are forwarded to `out` socket.

The has access only to the socket's `:in`, `:out`, `ctl-in` and `ctl-out` channels.
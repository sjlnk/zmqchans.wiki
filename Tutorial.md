## Core principles

Creating ZMQ sockets can often be performed with just one `socket` function call.

Every `Socket` object has four channels associated with it: `:in`, `:out`, `:ctl-in` and `:ctl-out`.

`:in` and `:ctl-in` are the way to communicate with the underlying ZMQ sockets. Those channels are meant only for outgoing commands and messages. You shall only send data to them.

`:out` and `:ctl-out` are the way to get information out of the underlying ZMQ sockets. Those channels are meant only for incoming status replies and messages. You shall only receive from them.

#### :in

Sending messages to `:in` delivers them to the underlying ZMQ socket for sending out. You can send byte-arrays, strings or collections of them by default (without transducers). If you send a collection it shall be considered as a multi-frame message.

#### :out

Incoming messages from ZMQ sockets are delivered to :out channels. Received data is byte-array for single-frame messages and collection of byte-arrays for multi-frame messages by default (without transducers).

#### :ctl-in

You can send arbitrary JZMQ socket manipulating functions with one parameter: the underlying `org.zeromq.ZMQ$Socket`. Those functions shall be executed in the ZMQ looping thread. Whenever you send a message to `:ctl-in`, you shall retrieve the return value from the `:ctl-out` socket.

#### :ctl-out

Output of the commands sent to `:ctl-in` is delivered here. It can be anything. :nil means nil.

### Utility functions

While you can do everything using `:in`, `:out`, `:ctl-in` and `:ctl-out` channels, it is often more convenient to make use of some of the utility functions from the `utils` namespace. Access to underlying channels is extremely important when you want to use `core.async` functionality directly.

The utility functions have self-explanatory names and documentation is written in the source code, accessible with common development tools.

### Resource management and performance

All the sockets you create without specifying a `Context` object will be associated with the default `Context`: `*context*`. That is most likely sufficient unless you need finely grained control over IO resources and CPU scheduling. Each Context has own set of `injector-thread`, `zmq-thread` and underlying ZMQ context and sockets managed by it. If you have one socket dealing with huge messages while others are just passing small messages, it might be a good idea to move the big message passing socket to another `Context` to give the small sockets more CPU time.

When you close (or terminate) a `Context`, it will close all the associated sockets automatically, so it can be used as an object lifetime management tool. Sockets don't need to be individually closed if their `Context` will be closed soon after.

## Examples

### req-rep

```clojure
(let [rep (socket :rep "@tcp://*:*") ; bind to a random tcp port
      req (doto (socket :req) (connect! rep))] ; connect to rep socket
  (send! req "ping?")
  (println (String. (recv! rep)))
  (send! rep "pong!")
  (println (String. (recv! req))))
```

`connect!` here gets the last endpoint of the :rep socket and connects to it.

### pub-sub

```clojure
(let [pub (socket :pub "@tcp://*:*")
      sub (doto (socket :sub) (connect! pub) (subscribe! ""))]
  (send! pub "broadcast")
  (String. (recv! sub)))
```

`subscribe!` with arg "" subscribes to all messages.

### xsub-xpub

```clojure
(let [xsub (socket :xsub "@tcp://*:*")
        xpub (doto (socket :xpub "@tcp://*:*") (proxy! xsub))
        pubs (vec (for [_ (range 5)]
                    (doto (socket :pub) (connect! xsub))))
        subs (vec (for [_ (range 10)]
                    (doto (socket :sub)
                      (connect! xpub)
                      (subscribe! ""))))]
    (doseq [[i s] (map-indexed vector pubs)] (send! s (str i)))
    (Thread/sleep 100) ; give enough time for messages to pass
    (let [msgs-s1 (vec (map #(String. %) (recv-all-messages! (first subs))))]
      (doseq [s (rest subs)]
        (assert (= (vec (map #(String. %) (recv-all-messages! s)))
                   msgs-s1)))))
```

`proxy!` here emulates ZMQ_PROXY functionality using a pair of `core.async` pipes.

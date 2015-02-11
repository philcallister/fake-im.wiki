## Fake IM Wiki
Welcome to the Fake IM Wiki. This wiki includes information about the IM server's design along with thoughts on what can be done to improve this simple example.

#### What It Is
Fake IM Server is a simple, example IM server written in Ruby. It employs both [Celluloid](https://github.com/celluloid/celluloid) + [Celluloid::IO](https://github.com/celluloid/celluloid-io) for its server engine. The server uses Celluloid Actors to create compartmentalized, threaded container actors for handling server requests and storing client IMs. These actors run independently from one another and share information by passing messages as [Celluloid Notifications](https://github.com/celluloid/celluloid/wiki/Notifications). Notifications in Celluloid follow a publish/subscribe model, and messages are published to any number of other Celluloid Actors provided they've subscribed to a message topic. By using this powerful publish/subscribe model, the IM server is able to provide both client-to-client messaging as well as client-to-group messaging.

#### What It Is Not
Fake IM Server is NOT a robust IM server that follows any standards. It's simply written as a fun exercise and to show some decent design patterns that can be used within a Celluloid server.

#### Server Design
The following figure represents a simple PIN diagram of the Fake IM Server architecture.

![Fake IM Server Design](https://github.com/philcallister/fake-im/blob/master/Docs/FakeIM.png)

Taking a walk through the diagram, here's how client message requests flow through the system and ultimately get delivered to other clients connected to the server:
* The client connects to the server, making a standard TCP Socket `connect` request to `ConnectionServer`
* `ConnectionServer` handles the connection request by issuing an `accept` of the connection, creating a new socket.
* `ConnectionServer` is running as a `Celluloid::Actor` within its own thread, so it now creates a new `Celluloid::Actor Connection`, passing the newly created socket to the new `Connection` initializer.
* Since the newly created `Connection` object is also a `Celluloid::Actor`, this `Connection` object is now running on its own thread and begins its event loop, reading messages from the client's socket connection. As an aside here, because the socket was created as a `Celluloid::IO` socket, the socket operations are **non-blocking**. This means that published Celluloid Notification messages, being broadcast to this Actor from other Celluloid Actors, are still processed by the single-threaded `Celluloid::Actor Connection` object, even though its event loop is reading requests from the client! **WHOO-HOO! Awesome!**
* When a `Connection` object reads a request from the client, it uses its `CommandFactory (BaseCommand)` to parse and create an appropriate `Command` object.
* The newly created `Command` object is then executed to perform its tasks. These completed tasks are then communicated back through the `ActorFacade` interface, implemented in the `Connection` Actor object.
* At this point, the implementation within the `ActorFacade`, among other things, performs the necessary publish/subscribe operations against the `Connection` Actor. This allows the `Connection` Actor to publish messages to other Actors, and it also allows it to subscribe to messages that other Actors might broadcast to it.
* During a publish operation, the `StorageManager` is also notified of any messages that have been created. This is accomplished with an asynchronous call to it.
* The `StorageManager` receives all IM messages, even those that don't reach their intended destinations. This allows messages to be saved, even when the recipient of the message wasn't available.
* Upon receiving a message, the 'StorageManager' invokes the appropriate storage `Plugin` through a `BasePlugin` interface. The `StorageManager` object creates the configured `Plugin` during its initialization.
* This storage 'Plugin' architecture allows for various storage plugins to be utilized. Just for example, Fake IM Server provides two storage 'Plugin' implementations: `FilePlugin' and 'NullPlugin'. Either can be used on the CLI startup for the `bin/fake_im_server' using the `--storage=file` or `--storage=null` option.  
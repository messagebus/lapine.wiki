Lapine decouples Publisher from Consumer configuration. When using Lapine, messages will be produced synchronously, using the [[bunny gem|https://github.com/ruby-amqp/bunny]]. A consumer process uses the [[amqp gem|https://github.com/ruby-amqp/amqp]] to pull messages out of exchange and dispatch them to your own worker classes.

## Publisher Configuration

Before sending messages using a producer class, connections and exchanges must be registered with Lapine. Your producer class will use an exchange, which in turn will use a registered connection.

Connections are lazily instantiated, so they will not actually connect to your RabbitMQ broker until needed.

```ruby
Lapine.add_connection 'my-connection', {
  host: 'my-rabbitmq.mine.com',
  port: 5672,
  user: 'rabbit',
  password: 'meow',
  heartbeat: 30
}
```

The second argument is a hash that is passed to the Bunny gem when a connection to RabbitMQ is lazily instantiated.

The first argument is an arbitrary name, which is used when registering an exchange:

```ruby
Lapine.add_exchange 'efrafa.topic', 
  durable: true, 
  connection: 'my-connection',
  type: 'topic'
```

This can be added in a Rails initializer, for instance `config/initializers/lapine.rb`.

See [[Creating a Publisher]] for information on creating publisher classes.

## Consumer Configuration

The Lapine consumer process is a stand-alone process that registers queues, receives messages pushed to those queues and then dispatches the messages to your own classes. This consumer is configured using a YAML configuration file as well as through command-line options.

```yaml
connection:
  host: '127.0.0.1'
  port: 5672
  ssl: false
  vhost: '/'
  username: 'guest'
  password: 'guest'

require:
 - lib/my_handler

topics:
 - efrafa.topic

queues:
 - q: my-handler
   topic: efrafa.topic
   routing_key: *
   handlers:
     - MyHandler
```

Connection properties all have basic defaults, and are overridden by options passed on the command line.

If Rails is present in the application bundle, Lapine will attempt to load Rails. If not, you may use the optional `require` key in your configuration file to require necessary files.

See [[Creating a Consumer]] for information on how to create consumer handlers.

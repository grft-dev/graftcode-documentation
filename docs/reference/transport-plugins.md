---
title: "Transport plugins"
description: "The 18 communication plugins that carry Graft calls over brokers and sockets, and how Gateway loads one with --config."
---

# Transport plugins

A transport plugin carries Graft calls over an external channel instead of Gateway's built-in
WebSocket, TCP, and HTTP/2 servers. The official plugins are in the
[graftcode-extensions repository](https://github.com/grft-dev/graftcode-extensions); there are 18
communication plugins. Choose one when you already run that broker, or when the deployment is already
on Azure, AWS, or Google Cloud. For the built-in transports, see
[Ports and protocols](ports-and-protocols-reference.md).

## Available plugins

| Plugin | Channel | Modes | Config `name` |
| --- | --- | --- | --- |
| [rabbitmq](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/rabbitmq/Readme.md) | RabbitMQ (AMQP 0-9-1) | request/reply | `RabbitmqPlugin` |
| [servicebus](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/servicebus/Readme.md) | Azure Service Bus (AMQP 1.0) | request/reply and one-way | `ServiceBusPlugin` |
| [kafka](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/kafka/Readme.md) | Apache Kafka (Redpanda uses this plugin) | request/reply | `KafkaPlugin` |
| [sqs](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/sqs/Readme.md) | Amazon SQS | request/reply and one-way | `SqsPlugin` |
| [pubsub](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/pubsub/Readme.md) | Google Cloud Pub/Sub | request/reply and one-way | `PubSubPlugin` |
| [beanstalk](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/beanstalk/Readme.md) | beanstalkd | request/reply | `BeanstalkPlugin` |
| [activemq](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/activemq/Readme.md) | ActiveMQ (STOMP 1.2) | request/reply | `ActivemqPlugin` |
| [bull](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/bull/Readme.md) | Redis lists (Bull names) | request/reply | `BullPlugin` |
| [crossbar](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/crossbar/Readme.md) | Crossbar.io (WAMP JSON) | request/reply | `CrossbarPlugin` |
| [malamute](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/malamute/Readme.md) | Malamute (ZeroMQ MLP) | request/reply | `MalamutePlugin` |
| [nats](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/nats/Readme.md) | NATS | request/reply | `NatsPlugin` |
| [nsq](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/nsq/Readme.md) | NSQ | request/reply | `NsqPlugin` |
| [mosquitto](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/mosquitto/Readme.md) | Mosquitto (MQTT 5.0) | request/reply | `MosquittoPlugin` |
| [pulsar](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/pulsar/Readme.md) | Apache Pulsar | request/reply | `PulsarPlugin` |
| [zeromq](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/zeromq/Readme.md) | ZeroMQ (ROUTER/DEALER) | request/reply | `ZeromqPlugin` |
| [rocketmq](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/rocketmq/Readme.md) | Apache RocketMQ 5 (gRPC proxy) | request/reply | `RocketmqPlugin` |
| [wire](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/wire/Readme.md) | Wire (raw TCP) | request/reply | `WirePlugin` |
| [aeron](https://github.com/grft-dev/graftcode-extensions/blob/main/communication-plugins/aeron/Readme.md) | Aeron (UDP unicast) | request/reply | `AeronPlugin` |

ZeroMQ, Wire, and Aeron need no broker: the Gateway process itself binds the port or subscribes to the
channel. Each plugin's Readme lists its configuration fields.

## Select a plugin

Start Gateway with `--config`, passing the path to a JSON file or inline JSON. The file is the plugin
object, and `name` selects the plugin library:

```bash
gg ./MyApp.dll --config ./plugin-config.json
```

```json
{
  "name": "RabbitmqPlugin",
  "host": "localhost",
  "port": 5672,
  "queue": "myqueue",
  "user": "guest",
  "password": "guest",
  "vhost": "/",
  "rpcTimeoutMs": 30000
}
```

- `name` is the base library name, the same on every platform. Gateway loads `<name>.dll` on Windows,
  `lib<name>.so` on Linux, and `lib<name>.dylib` on macOS. Do not add the `lib` prefix yourself.
- Gateway looks for the plugin library in the config file's directory, then the working directory,
  then its own installation directory. Release archives contain the plugin library for one platform.
- Linux Kafka also needs `libsasl2.so.2` and `libsasl2.so.2.0.25` from the same archive next to
  `libKafkaPlugin.so`.
- Verified local Docker setups for every plugin are in the repository's
  [communication-plugin-samples](https://github.com/grft-dev/graftcode-extensions/tree/main/communication-plugin-samples).

The caller side is documented in the plugins repository for .NET with the Hypertube SDK: the client
configuration wraps the same plugin object in `configurations`, then the package name, then `plugin`.

## Related plugins that are not transports

- Payment provider plugins for paid MCP tools (`payment-plugins/zevio`) are loaded with
  `--paymentConfig`, not `--config`.
- The OpenTelemetry and Application Insights connector is a .NET library; see
  [Logging, metrics, and tracing](../operations/logging-metrics-and-tracing.md).

## Next steps

- [Ports and protocols reference](ports-and-protocols-reference.md)
- [Gateway CLI reference](gateway-cli-reference.md)
- [Networking and ports](../operations/networking-and-ports.md)

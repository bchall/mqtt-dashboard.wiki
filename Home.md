Welcome to the mqtt-dashboard wiki!

## Prerequisite

* RabbitMQ 3.7.x
* rabbitmq_web_mqtt
* Eclipse Paho JavaScript Client

## Recipe

* Raspberry PI 3 B+
* RabbitMQ 3.7.x
* rabbitmq_web_mqtt
* Eclipse Paho JavaScript Client
* BASH
* Python (future use for historical data)

## Installation



## Configuration

**rabbitmq.conf**

listeners.tcp.default = 5672

mqtt.default_user     = 

mqtt.default_pass     = 

mqtt.allow_anonymous  = true

mqtt.vhost            = /

mqtt.exchange         = amq.topic

mqtt.subscription_ttl = 86400000

mqtt.prefetch         = 10

mqtt.listeners.ssl    = none

mqtt.listeners.tcp.default = 1883

mqtt.tcp_listen_options.backlog = 128

mqtt.tcp_listen_options.nodelay = true


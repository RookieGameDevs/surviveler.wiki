Surviveler wiki
===============

# Surviveler protocol

The surviveler protocol is based on TCP transport.

## General packet structure

The following one is the general structure of the surviveler protocol structure
both in client->server communication and in server->client communication.

    +---------+
    | msgtype |
    +---------+
    | size    |
    +---------+
    | payload |
    +---------+

 * **msgtype** (2 bytes unsigned short): the type of the message: a
 comprehensive list of msgtypes is available in client/src/message.py
 (MessageType enum) in network-byte-order.

 * **size** (4 bytes unsigned int): the size in bytes of the payload in
 network-byte-order.

 * **payload** (N bytes): the msgpack-encoded message payload containing the
 whole information needed for the message (examples below).

--------------------------------------------------------------------------------

## Message types

* [Time syncing messages](./Time%20syncing%20directives)
* [Handshake on connection messages](./Handshake%20on%20connection%20protocol)
* [Gamestate and action messages](./Gamestate%20and%20actions%20messages)
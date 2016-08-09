### `JOIN` message (type 2)
This message is sent only by clients right after a connection is established. It *may not* be the first message to be sent, packets which do not represent player actions can be exchanged (`PING`, for example). However, after a successful join, sending another `JOIN` message is considered a protocol error.

The payload contains the following data:

```javascript
{
    "Name": "John Doe",
    "Type": 0
}
```
With fields being:

* `Name` (UTF-8 encoded string): chosen player name, must be non empty string with a length of at least 3 characters.
* `Type` (1 byte unsigned integer): Player type.

### `JOINED` message (type 3)
Message broadcasted to all clients by the server when a successful join was accomplished. Contains the ID-Name association, which uniquely identifies the joined party.

The payload contains the following data:

```javascript
{
    "Id": 4,
    "Name": "John Doe",
    "Type": 0
}
```

With fields being:

* `Id` (1 byte unsigned integer): Party (and player) identifier.
* `Name` (UTF-8 encoded string): Player name.
* `Type` (1 byte unsigned integer): Player type.

### `STAY` message (type 4)
Response to a `JOIN` message, sent only by server to the client which requested to join. The message is sent only once, and contains an ID assigned to the client by server.

The payload contains the following data:

```javascript
{
    "Id": 4,
    "Players": {
        1: "Batman",
        3: "Jason Bourne",
        5: "Chuck Norris"
    }
}
```

With fields being:

* `Id` (1 byte unsigned integer): Assigned identifier, which is the actual player Id.
* `Players` (map): A map of the names of players already in play, indexed on the player Id.


### `LEAVE` message (type 5)
Response to a bad `JOIN` request *OR* broadcast message sent at any point during play. In the first case, the message is sent only to the party which join request was refused because other parties have no knowledge of it yet. In the second case it communicates a in-game disconnection of any party. In both cases, an immediate disconnection from the game will follow.

The payload contains the following data:

```javascript
{
    "Id": 4,
    "Reason": "Max number of players reached"
}
```

With fields being:

* `Id` (1 byte unsigned integer): Party identifier or 0, for `JOIN` request denial, where no Id is assigned yet.
* `Reason` (UTF-8 encoded string): A string indicating the reason. 
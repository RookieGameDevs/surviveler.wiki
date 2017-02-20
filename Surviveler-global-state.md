# Surviveler global state

## Rationale

Remove the application state from the `global context` and use the `state
manager library` to handle it. The `context`, if still required, will contain
the `internal state manager` instead of the state itself.

The use a of a **[redux](http://redux.js.org)-like** `internal state manager`
will help handling the interaction between the user interface and the game
itself. Having an `internal state manager` implemented in this way will also
help extending the game and adding features (**even modding**, *in the
future*!).

## Revived

To manage the `internal global state` we will use the in-house made library
**[revived](https://github.com/RookieGameDevs/revived)** (you can find the
[documentation here](https://revived.readthedocs.io/en/latest/)). We have
**complete control** of this package.

## Details

Things that can change the state:

* gamestate updates arriving from the server
* user input
* errors

### Gamestate updates

The server broadcasts the whole gamestate with a constant time interval. Every
time the client receives a new gamestate, the appropriate `action` will be
dispatched. Then the appropriate `reducers` will take the gamestate sent by the
server and produce the relevant pieces of `internal global state`.

### User input

There are two types of user inputs:

* **self-resolvable**: user input that results in local modifications that do
  not affect the game state for the other clients. For example:
  * change of game mode (building, normal)
  * ...
* **to-be-forwarded** user input that results in action to be validated and
  computed by the server and potentially forwarded to the other clients. For
  example:
  * start building something
  * attack an enemy
  * ...

In case of **self-resolvable** input, an `action` is going to be dispatched. The
`reducers` responsible for this action will *immediately* modify the `global
state`. Example: the player clicks on the *building mode button* or hits the
*building mode keyboard shortcut*, the game enters *building mode* without
having to communicate it to the server.

In case of **to-be-forwarded** input, the client will generate immediately a
request to the server, but the state is going to be updated only when the next
gamestate is delivered. *We can think about adding sort of **middleware**
machinery in **revived** at some point*.

### Errors

Errors (like the *server disconnecting*) are going to be handled with `actions`
that will push errors in an *error section*. Those errors are going to be
handled by an appropriate `subscriber` in a similar fashion of notifications
(see more below).

### Notifications

Following redux paradigms, only the latest `internal global state` will be
available to subscribers.

In most cases, the state modifications should be powerful enough to properly
draw the gamestate, but there can be few things that cannot just be inferred by
the state itself. To handle this, we are just going to add a *notification
section* in the `internal global state`.

Such `notifications` can be used to compute one-time operations, log something,
or as hooks for game extensions and new features.

Few examples of good usage of `notifications`:
* Play a sound when the a player successfully attacks a zombie.
* Stop the building noise when the building is completed.
* Change the music *if needed for some reasons*.
* Display a notification for a player that just joined the game.
* Dismiss a notification for a player that just joined the game.
* Start a cutscene.
* ...

A few contstraints:
* The *notifiction section* should be populated by the various `reducers` after
  a gamestate update.
* Only a `subscriber` of the store should handle the notifications (and then it
  should empty the section).
* Such a `subscriber` is most likely going to be an extensible
  surviveler-specific object.

## Example of surviveler `internal global state`

Here we have the infamous player **TheLegend27** planning where to build the
next tower, while **hordes of zombies** are arriving to eat her brain.

```python
{
    'is_connected': True,
    'notifications': [
        {
            'type': 'zombie_spawned',
            # more info about the zombie that spawned
        }
    ],
    'errors': [],
    'game': {
        'game_mode': {
            'current': 'building',
            'building_mode': {
                'selected_blueprint': 'turret',
            },
            'normal_mode': {},
        },
        'player': {  # denormalized info about the local player
          'name': 'TheLegend27',
          'id': '12345',  # references the entity in the players subtree
          'type': 'engineer',
          # more info about TheLegend27
        },
        'inventory': {
            'objects': [],
            'materials': 12,
        }
        'players': {
            '12345': {
              'name': 'TheLegend27',
              'type': 'engineer',
              # more info about TheLegend27
            },
        },
        'buildings': {
            '11111': {
              'type': 'turret',
              # info about the turret
            }
            # more turrets
        },
        'enemies': {
            # hordes of zombies here
        },
    },
}
```
# Surviveler global state

## Rationale

Remove the application state from the `global context` and use the `state manager library` to handle it. The `context`, if still required, will contain the `global state manager` instead of the state itself.

The use a of a **[redux](http://redux.js.org)-like** `state manager` will help handling the interaction between the user interface and the game itself. Having a `global state manager` implemented in this way will also help extending the game and adding features (**even modding**, *in the future*!).

## Revived

To manage the **global state** we will use the in-house made library **[revived](https://github.com/RookieGameDevs/revived)** (you can find the [documentation here](https://revived.readthedocs.io/en/latest/)). We have **complete control** of that package.

## Details

Things that can change the state:

* gamestate updates arriving from the server
* user input
* errors

### Gamestate updates

The server broadcasts the whole gamestate with a constant time interval. Every time the client receives a new gamestate, the appropriate action will be dispatched. Then the appropriate reducers will take the gamestate sent by the server and produce the relevant pieces of internal global state.

### User input

There are two types of user inputs:

* **self-resolvable**: user input that results in local modifications that do not affect the game state for the other clients. For example:
  * change of game mode (building, normal)
  * ...
* **to-be-forwarded** user input that results in action to be validated and computed by the server and potentially forwarded to the other clients. For example:
  * start building something
  * attack an enemy
  * ...

### Errors
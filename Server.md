# Server - Basics
Game, game creation and joining a game is completely under control of the server, meaning everything client wants to do, he first must ask the server.

Same goes for the **win condition checking**, each time player places a symbol, server will be given the **coordinates of the currently places symbol**, not with the entire grid, so it **does not** have to sent the whole grid everytime a move is made.

## Game connection
The whole in-game connection is made with WebSockets, meaning that every request for a check that server has to make during the game is done with **emitting a certain signal**. 

For instance when player wants to place a symbol:
```ts
ws.to(gameId).emit('placeSymbol', cordX, cordY)
```
Server then has to check few things:
- whether the player has his turn
- whether the place is not already occupied (differs in certain [game mode]())
- then, server client checks whether the grid as it is right now does not contain any winning combinations.
 - if yes, then emitts a signal a special signal to the winner and also to the looser

```ts
// WIP: show off pieces of code when emitting signals
```
## No-socket connections
All the other requests (creating a game, trying to join random game, etc.) are the basic **fetch** method.
### Creating a game
At the end of the creation of the game a POST request is sent with the game parameters (name and password is optional). 

Additionaly when the request is successfull, server sends back the game page with proper arguments (game data)

### WIP: Joining random game

### WIP: Join a game via Game ID
# Server - Basics
Play logic, game creation and joining a game is completely under control of the server, meaning everything client wants to do, he must confront the server.

Same goes for the game at runtime, server has to verify every placement, anything that player does during the game.

## Game connection
The whole in-game connection is made with WebSockets, meaning that every request for a check that server has to make during the game is done with **emitting a certain signal**.

For instance when player wants to place a symbol:
```Typescript
// src/public/script/gamecontrol.ts - 23 line
ws.emit("place-symbol", gameId, x, y)
```
As you can see the signal is emitted with the game ID. Game ID is needed for **all** the signals.

Server then has to check the following:
- whether the game has started
- whether the player has his turn
- whether the place is not already occupied (differs in certain [game modes](https://github.com/Trup10ka/TicTacToe/wiki/Game-Modes))
- after that, symbol is placed, clients are notified about the move
- then, checks whether the move is a winning move, if yes, emit additional a signal to the winner and also to the looser

```Typescript
/* src/tictactoe/session/session.ts - 26 line in #place() method */

/* These two are the first two checks that server is doing when "place-symbol" is received */
/* Check whether the symbol can be placed at given coords, is handled by game mode */

public place(socket: Socket, x: number, y: number): PlaceTileResult 
{
    if (this.sessionState === SessionState.NOT_STARTED) return SessionState.NOT_STARTED
    else if (this.currentPlayer!.playerSocket.id !== socket.id) return PlaceTileResult.NOT_YOUR_TURN
    
    const canPlaceTile = this.gameMode.canPlaceTile(this.playground[x][y])

    if (canPlaceTile !== PlaceTileResult.SUCCESS)
        return canPlaceTile

    // ...
}
```
*[Session class](https://github.com/Trup10ka/TicTacToe/blob/main/src/tictactoe/session/session.ts)*

## Non-in-game connection
All the other do-ins (creating a game, trying to join random game, etc.) are without the WS connection.

**There are currently 5 routes**:
***
- GET / - serves the lobby page
- GET /create - serves the create game page
- GET /game?id=*gameId* - serves the game page on the given game ID
- GET /join - is used when trying to connect to already existing game, when found, redirects to the game page with the game ID
- POST /create-session - creates a game with given parameters

### Lobby
The root, default page is the lobby of the tic-tac-toe game.

From this page client can: 
- join random game (password is not set)
- join a game with a unique ID
- proceed to the create game page

This page also server as a default page when game is over, or some error occurred.

### Creating a game
Player has an option to create a game with his own parameters.

Player can set games :
- **name** *(optional)*
- **password** *(optional)*
- **grid size** *(mandatory)*
- **game mode** *(mandatory)*

Note that, when player decides to not set password, his game will be marked as "public" and random players can join it.

All the parameters are sent to the server via POST request to the /create-session route.

```Typescript
appInstance.post('/create-session', (req, res) => {
            const gameData = GameData.fromJSON(req.body)
            const session = createSession(gameData)
            res.append('gameId', session.id)
            res.end()
        }
    )
```
*Express app configuration on POST /create-session*

When the request is successful, client is redirected to the game page with the game ID.

### Joining a game
Player can join a game with a unique ID. If the game has a password, player has to provide it.

The password input is handled by separate page.

Also, at the start of the game, player has to provide his name.

```Typescript
appInstance.get('/join', (req, res) => {
            const gameId = req.query.id!.toString()
            if (!activeGames.has(gameId))
            {
                logger.warn("Game not found")
                res.sendStatus(464)
                return;
            }
            res.append('gameId', gameId)
            res.end()
        }
    )
```
### Joining random game
Player can join a random game, if the game is flagged as "public" (password is not set).

The game is selected randomly by the server.

## Game creation
When the `create-session` request is received, server creates proceeds as:

First off, **game ID** is generated. Game parameters are received in the form of `JSON`, and then parsed into the 
[GameData class](https://github.com/Trup10ka/TicTacToe/blob/main/src/tictactoe/data/game-data.ts), thus when server is creating a new game, 
it is working with the GameData object, not the actual JSON.

This is due to the fact that when creating a GameData object, it goes through the parsing process, which can prevent working with invalid data or missing data.

```Typescript
export function createSession(gameData: GameData) : Session
{
    const gameId = generateGameId()
    logger.log("Creating session with game id: " + gameId)
    const session = new Session(
        io,
        gameId,
        gameData.gameName,
        gameData.password,
        gameData.gameMode,
        initializeEmptyPlayground(gameData.playground),
        SessionState.NOT_STARTED
    )
    activeGames.set(gameId, session)

    return session
}
```
*This is an express app method for creating session*

GameData object has these crucial methods:
```Typescript
public static fromJSON(json: any) : GameData
{
     return new GameData(
          this.determineGameMode(json.gameMode),
          json.gameName,
          json.password,
          json.gameSize
     )
}

private static determineGameMode(gameMode: string) : GameMode
{
    switch (gameMode)
    {
        case "CLASSIC": return new ClassicGamemode()
        case "WAR": return new WarGamemode()
        case "JESTER": return new JesterGamemode()
        case "ETERNITY": return new EternityGamemode()
        default: {
            logger.error("Invalid game mode: " + gameMode)
            throw new Error();
        }
    }
}
```

After the creation of the game, client is notified with the game ID, and then he is redirected to the game page.

## Game Deletion
WIP

## Pathing
The paths might seem a bit confusing, but it is in fact really simple.

```Typescript
const projectPath = path.join(__dirname, '..')
```
The server app has defined the project path as so, because of the subdirectory in which are the HTML files stored.

When calling the `path.join` method, the `..` is used to go one directory up *(meaning the project root dir)*.

If you go through the [Project Structure](https://github.com/Trup10ka/TicTacToe/wiki/Project-structure)
you can see that all the HTML files are stored inside the `views` subdirectory, which is located in the project directory.

The app however, is located in the `dist` directory, which means when using the `__dirname` variable, it will point to the `tictactoe/dist` directory, 
meaning when serving the HTML files, the `options` parameter of the `res.sendFile` method cannot be set to `__dirname + '/views'`.

That is why the `projectPath` is used, because it is the project root directory, and then the `views` directory is appended to it.

```Typescript
res.sendFile('views/lobby.html', { root: projectPath } )
```
*like so*

## Logger
Server app has a custom simply colored logger.

It has special colors for `INFO`, `SUCCESS`,`WARN` and `ERROR` logs.

More about it in the [Logger]() section.

## Console input
Server app has custom simple CLI, which is used for mostly speeding up the development process.

You can read more about it in the [CLI]() section.

```Typescript
// cli is initialized in the app.ts file as the last process ...
startCLI()

function startCLI()
{
    CLIClient
        .initialize(activeGames)
        .configureReaderListener()
    logger.log("CLI online, listening for commands")
}
```

## Server setup
The server basics are much like any other server setups. 

Server variables:
```Typescript
const port = process.env.PORT || 8000
const app = express()
const server = http.createServer(app)
const io = new Server()
```

There are only 2 of the server variables that are unique for this server:
```Typescript
export const logger = new Logger()
const activeGames: Map<string, Session> = new Map()
```

The `logger` is commented [few lines above](#logger), and the `activeGames` is a map that holds all the active games.
**Sessions in the map are stored with their game ID as the key.**

## App configuration
In the app configuration, there are only two simple things to accomplish:
- setting up the static directory
- setting up proper handling of parsing json from the request body

```Typescript
function configureApp(appInstance: express.Express)
{
    logger.log("Configuring app...")
    appInstance.use(express.static(path.join(__dirname, 'public')))
    appInstance.use(express.json())
    logger.log("App has been configured")
}
```

## Routing and WebSocket configuration
In the Routing config, there are only 2 routes that are more complex than sending a file and those are:
- POST /create-session
- GET /join

```Typescript
appInstance.get('/join', (req, res) => {
        const gameId = req.query.id!.toString()
        if (!activeGames.has(gameId))
        {
            logger.warn("Game not found")
            res.sendStatus(464)
            return;
        }
        res.append('gameId', gameId)
        res.end()
    }
)
```
*When trying to join server takes the input from the client from the header since ID is not sensitive data*

```Typescript
appInstance.post('/create-session', (req, res) => {
        const gameData = GameData.fromJSON(req.body)
        const session = createSession(gameData)
        res.append('gameId', session.id)
        res.end()
    }
)
```
*When creating a session, data are sent via POST body as JSON, parsed into GameData, which are provided for the `createSesion()`. After the game is created and 
inserted into the active games, gameID is appended to client response*

***

WebSocket configuration is simple as well.

Each of the #on() methods are properly documented in the code.

Logic behind this is that when server detects a new connection, the connection is then equipped with
defined listeners for the signals that are emitted.

```Typescript
ioSocket.on('connection', (socket) => {
        /* Just an piece of the configuration to see the logic */
        socket.on('find-room', (gameId) => {
                if (activeGames.has(gameId))
                    ioSocket.to(socket.id).emit('room-found')
            }
        )
        // ... 
}
```
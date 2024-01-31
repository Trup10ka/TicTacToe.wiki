# Partitioning
Project is divided into two main parts,

1. **One stays at the server, meaning is never served by request**
2. **Other files are served with requests, client side scripts, images, fonts, etc.**

## Static directory
Project has a defined directory for public content in the `dist` directory, called `public`

Everything that is in the `public` directory can be accessed by client.
Also, there is a `views` directory which contains all the HTML files, that are also considered *public*.

The structure looks something like this:
```
tic-tac-toe
 |_ dist
  |_ public
   |_ assets
   |_ fonts
   |_ scripts
   |_ style
  |_ tictactoe
  |_ util
 |_ src
  |_ public
   |_ scripts
  |_ tictactoe
  |_ util
 |_ views
```

In the `src` folder we also have the `public` directory because Typescript compiler keeps the
**rootDir** structured as it is, and because we need for certain scripts to be available for 
clients, **we have** to put them into the `public` directory, because that is the one 
directory which is **statically** served.

### Client side scripts
Client side scripts are located in the `public/scripts` directory.

*There are 3 scripts:*
- **gamecontrols** - script that is served to the client when he joins or creates a game. 
This script is responsible for handling the websocket connection and rendering the grid.
- **lobby** - script that is served to the client when he is in the lobby page.
This script is responsible for joining a game with a unique ID, joining a random game or moving to **create page**.
- **gamecreate** - script that is served to the client when he is in the create page. This script is responsible for
sending a request with parameters to create a new game with provided requirements.

### Server side scripts
All the other directories are server side scripts (modules).

**The directories are:**

#### cli
***
CLI is a module that is responsible for handling the **console input**. It is used for handling the server commands.
Currently, is directly linked to the `app.ts` file, which makes the console unable to use when 
the server is running continuously, thus terminal is required to be open forever too and when closed
, server stops due missing the standard input. *WIP making a separate client*

Contains:
- **commands** - contains all the commands *(classes implementing interface 'Command')* that can be used in the console
- **client** - class that handles the console input

#### tictactoe
***
Is also divided into three parts:
- **data** - contains all data classes and enums for the game
- **gamemode** - contains game mode interface and all game modes classes
- **session** - contains session class and its states 

`Session.ts` is the main class handling the whole game session. More about it in the [Game Modes]() section.

#### util
***
Contains all the utility classes and functions, for example:
- **UUID** - custom (very simple) unique ID generator
- **immutable collections** - functions for creating copies of collections which are immutable
- **Logger** - simple custom logger with colored log levels


## Typescript compilation
Typescript is compiled into the `dist` directory and Typescript source is `src`
```json
"outDir": "dist"
"rootDir": "src"
```
If you decide to change the `outDir` or `rootDir` you **may** have to change some of the paths in the code. It is designed 
to work dynamically with the current directory, however if you move something linked to the `dist` directory, you **might** encounter some problems.

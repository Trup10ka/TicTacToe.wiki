# Project structure
Project is divided into two main parts,

1. **One stays at the server, meaning is never served by request**
2. **Other files are served with requests, client side scripts, images, fonts, etc.**

## Typescript compilation
Typescript is compiled into the `dist` directory and Typescript source is `src`
```json
"outDir": "dist",
"rootDir": "src",
```
### Static directory
Project has a defined directory for public content in the `dist` directory, called `public`

Everything that is in the `public` directory can be accessed by client.

The structure looks like this:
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

In the `src` folder we also have the `public` directory because Typescript compiler keeps the **sourceRoot** structured as it is, and because we need for certain scripts to be available for clients, **we have** to put them into the `public` directory.

## Other directories
- <ins>tictactoe directory</ins> -
Contains all scripts for the logic of the game (game mode enums, game grid checks)
- <ins>utils</ins> -
Contains all the utility needed (generating unique game id's, etc.)
# Welcome to the TicTacToe wiki!

## Table of contents
- [Project structure]()
- [Server]()
- [Client]()
- [Game Modes]()

## Short description
Server side app is written in Typescript (JS) with usage of Node.js and it is a web game.

Project contains three main pages:
- Lobby page
- Create game page
- Game grid page

There is also a joining page (WIP; when trying to join to a random game)

Also the client side are written in Typescript

Player has an option to join a game with unique ID if he has one. He also has a choice to join a random game if the creator of that session allowed random people to join his session.

On the other hand, client can also create his own game, in which as I mentioned few moments before he can set up several conditions:
- Game Mode
- Whether random players can join
- Grid size
- Game name
- Game password

Rules and Win conditions are defined in the README.md of this project.
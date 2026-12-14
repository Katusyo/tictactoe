# Tic Tac Toe

A two-player Tic Tac Toe game in the browser, built with vanilla JavaScript following The Odin Project's JavaScript course. The code is organized with factory functions and the module pattern instead of classes or global variables.

**Live demo:**
https://katusyo.github.io/tictactoe/

## Features

- Two players take turns placing X and O on a 3x3 board
- Win detection across all rows, columns and diagonals, with a draw when the board fills up
- Restart button to clear the board and play again

- ## Built with

- JavaScript (factory functions and the module pattern)
- HTML and CSS

## How it works

The game is split into small pieces with single responsibilities. a player factory create player objects, a gameboard module holds the board state, a game controller module managed turns and checks for a winner, and a display controller renders the board to the DOM. Keeping the state inside modules means the only things exposed to the rest of the code are the methods each piece chooses to share.

## Run it locally

```bash
git clone
htps://github.com/Katusyo/tictactoe.git
cd tictactoe
```

Then open `index.html` in a browser -- or just play the live demo.

## What I learned

- The module pattern: using IIFEs and closures to keep state private
- Factory functions as an alternative to constructors and classes
- Separating game state from DOM rendering so each part stays simple

## About

Built as part of the Odin Project's JavaScript course (Tic Tac Toe project).

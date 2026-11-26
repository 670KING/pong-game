# Pong Game

A browser-based Pong game implemented in JavaScript using the HTML Canvas 2D API.

## Overview

The game logic in `script.js` draws the playfield, paddles, ball, and score updates. It includes a player-controlled paddle, a computer-controlled opponent, ball and paddle collisions, score tracking, and paddle-hit spin.

## Controls

- Move the player paddle with the **mouse** over the game canvas or the **Up/Down arrow keys**.
- Press **Space** to start or pause play.
- After a point, press **Space** to resume.

## Current repository contents

This repository currently contains the game logic (`script.js`) only. To run it in a browser, provide an HTML page containing a canvas with the ID `pongCanvas` and score elements with the IDs `playerScore` and `computerScore`, then load `script.js` after those elements. No build tooling or external dependencies are used by the JavaScript file.

## Implementation highlights

- Canvas rendering with the browser's `requestAnimationFrame` loop.
- Keyboard and mouse input handling.
- Basic opponent paddle tracking and game-state management.

## Privacy and security

The current game script has no network requests, analytics, or data collection. This is a description of the checked-in JavaScript, not a formal security audit. Avoid adding secrets or personal information to the repository.

# SpaceShip War

SpaceShip War is a browser-based arcade shooter. Pilot a ship, dodge incoming
fire, and shoot enemy formations to build your score. Play as a guest or use
the demo registration and login screens.

## Play

Live demo: [Play SpaceShip War](https://nofarbaron.github.io/SpaceShipWar/)

From the welcome screen, choose **Play as Guest**, sign up, or log in. Before a
round, set the game duration and ship color. Space is the default shooting key;
you can change it in the preferences.

During play:

- Use the arrow keys to move.
- Press Space (or your selected shooting key) to fire.
- At the end of a round, choose **Play Again** or **Exit to Home**.

## Architecture

This is a static, single-page web application. It runs in the browser without a
server-side application or database.

- `index.html` contains the page sections, forms, game canvas, and score table.
- `js_files/game.js` controls navigation, demo registration and login, guest
  sessions, preferences, score history, timers, and gameplay.
- The game is drawn on an HTML Canvas. JavaScript updates the player, enemies,
  projectiles, collisions, score, and round state.
- `css_files/` contains styles organized by page area: shared layout, welcome,
  registration, login, and preferences.
- `media/` and `audio/` contain the visual and sound assets used by the game.

jQuery is used for some DOM interactions and form validation. Google Fonts
provide the Orbitron and Rajdhani typefaces, with system font fallbacks.

## Local preview

Open the project folder in VS Code and use Live Server to serve `index.html`.
The game uses relative asset paths, so serve it over HTTP rather than opening
the HTML file directly.

## Demo account limitations

Registration and login are client-side demos: the sample users, new accounts,
and score history are held in memory in the browser. They are not securely
stored and reset when the page is reloaded. Guest scores are also temporary.

<div align="center">

<a href="#play-it"><picture><source media="(max-width: 640px)" srcset=".github/assets/banner-mobile.svg"><img src=".github/assets/banner.svg" width="100%" alt="BuzzParty: trivia night on one big screen, where everyone plays from their own phone"></picture></a>

<a href="#play-it"><img src=".github/assets/btn-play.svg" width="160" alt="Play it"></a>
<a href="#scoring"><img src=".github/assets/btn-rules.svg" width="160" alt="Scoring"></a>
<a href="#tests"><img src=".github/assets/btn-tests.svg" width="160" alt="Tests"></a>

Put the game on a TV or laptop. Friends scan a QR code and their phones become buzzers.<br>
No accounts and nothing to install.

<img src="https://img.shields.io/badge/Node.js-161F2D?style=flat-square&logo=nodedotjs&logoColor=DCE9F7" height="24" alt="Node.js"> <img src="https://img.shields.io/badge/Express-161F2D?style=flat-square&logo=express&logoColor=DCE9F7" height="24" alt="Express"> <img src="https://img.shields.io/badge/JavaScript-161F2D?style=flat-square&logo=javascript&logoColor=DCE9F7" height="24" alt="JavaScript"> <img src="https://img.shields.io/badge/Netlify-161F2D?style=flat-square&logo=netlify&logoColor=DCE9F7" height="24" alt="Netlify">

</div>

<div align="center">

<img src=".github/assets/demo.webp" width="880" alt="The host screen and a player's phone side by side: players join, answer a question and see the scores">

</div>

## How it works

<div align="center">

<a href="#how-it-works"><picture><source media="(max-width: 640px)" srcset=".github/assets/flow-mobile.svg"><img src=".github/assets/flow.svg" width="100%" alt="Host the game on a big screen, join by QR or 4-letter code, answer quiz and buzzer rounds, score points, then see the podium"></picture></a>

</div>

- **Quiz rounds:** four options, and faster answers earn more.
- **Buzzer rounds:** the first player to hit the buzzer gets to answer.
- **Reactions:** players send emoji that float across the big screen.
- **Sound:** every chime and fanfare is generated in the browser, with no audio files.

## Play it

```bash
git clone https://github.com/vedumeena01/buzzparty-multiplayer.git
cd buzzparty-multiplayer
npm install
npm start
```

| Screen | Address |
| :-- | :-- |
| Host, on the big screen | http://localhost:3000 |
| Player, on a phone | Scan the QR code, or open `/player.html` and type the code |

<details>
<summary><b>Play with friends who are somewhere else</b></summary>
<br>

**Quick tunnel.** With the game running, open a second terminal and share the address it prints:

```bash
npx localtunnel --port 3000
```

**Netlify.** The repository includes a [`netlify.toml`](netlify.toml), so you can import it as a new site.

**Any Node.js host.** Use `npm install` to build and `npm start` to run. The port comes from the `PORT` variable.

</details>

## Scoring

| Event | Points |
| :-- | --: |
| Correct quiz answer | 500 |
| Speed bonus | 50 to 500 |
| Correct buzzer answer | 1,000 |
| Streak bonus | 50 for each earlier correct answer in a row, up to 250 |
| Wrong buzzer answer | −200 |

A game has three questions, picked from a small built-in set. To add your own, edit `questionsData` in [`lib/triviaEngine.js`](lib/triviaEngine.js).

## Tests

Start the server with `npm start`, then run these in a second terminal:

```bash
node test_game.js          # two players join, answer and sync
node test_three_rounds.js  # a full game up to the podium
```

<details>
<summary><b>Under the hood</b></summary>
<br>

The host and player pages ask the server for the game state every 800 ms through `/.netlify/functions/game`. The same endpoint works on Netlify and in the local Express server.

`server.js` also has a Socket.IO version of the game with its own questions in `questions.json`. The two test scripts play against that version, not the pages.

</details>

## License

MIT, as declared in [package.json](package.json).

<div align="center">

<a href="https://github.com/vedumeena01"><img src=".github/assets/footer.svg" width="100%" alt="More projects by Vedprakash Meena"></a>

Built by [Vedprakash Meena](https://github.com/vedumeena01) &nbsp;·&nbsp; [Portfolio](https://vedumeena01.github.io) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/vedprakash-meena-58a427309)

</div>

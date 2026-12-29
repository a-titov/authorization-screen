# Authorization Screen

Guess the password in a retro terminal. A free browser game for a phone or a computer.

**[Play the game](https://a-titov.github.io/authorization-screen/)**

![The game screen with amber words on a dark curved monitor](screenshot.png)

## How to play

One of the words on the screen is the password, and you have three tries. After each try the log shows how many letters are in the right place. If the password is TRUST and you pick TRAIN, then T and R match and the log shows 2 of 5.

Strings of random letters are noise. The password is always a real word.

When a word no longer fits, you can circle it. Right-click it on a computer, or press and hold it on a phone.

If you know Mastermind or Bulls and Cows, you will feel at home.

## Levels

| Level | Words on the screen | Rounds won by a careful player |
| --- | --- | --- |
| I | 12 | about 87% |
| II | 17 to 23 | about 74% |
| III | 23 to 33 | about 64% |
| IV | 33 or 38 | about 52% |

The careful player is a script. It crosses out every word that no longer fits and picks at random from the rest. A better choice of words wins more often.

## Good to know

- Words are in English and have from 7 to 10 letters.
- There is no account. Settings and statistics are stored in your browser on this device.
- The game is one file and works without an internet connection once the page is open.
- Visits are counted with [GoatCounter](https://www.goatcounter.com), without cookies.
- The terminal can be amber, blue or green.
- On a computer the "hide HUD" button hides the score, the statistics and the settings.

## How it was made

The idea, the design decisions and the testing are mine. Claude wrote the code, and I played every version and decided what stays and what changes.

Two things took the most work.

**Difficulty.** At first you could choose the number of words and their length, and the hardest combination was not the one that looked hardest. Short words turned out to be harder than long ones. We ran thousands of simulated rounds and built four levels from the results. The game now picks the number of words to match their length, so a level stays about equally hard.

**The curved glass.** The first version bent the whole picture on every mouse move and was slow on my laptop. Now the bent screen is drawn once and redrawn only when something on it changes place.

## Feedback

If something does not work or a word looks wrong, please [open an issue](https://github.com/a-titov/authorization-screen/issues).

## Who made it

Idea and testing by Artem Titov. Built with Claude.

## Support

The game is free. If you enjoy it, you can [buy me a coffee](https://ko-fi.com/sychsupport).

## License

The code is under the MIT license. You can use, change and share it. Please keep the copyright line from the [LICENSE](LICENSE) file.

The fonts inside the page are under the SIL Open Font License, see [FONTS-LICENSE.txt](FONTS-LICENSE.txt).

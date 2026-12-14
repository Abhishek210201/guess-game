# Guess the Number 🎯

A browser-based number guessing game. A secret number is hidden between **1 and 100**, and every guess gets a hint: **higher** or **lower**. Try to find it in as few attempts as you can.

**🔗 Live demo:** https://abhishek210201.github.io/guess-game/

## Features

- Live range display that narrows after every guess
- Hot / cold meter showing how close your guess is
- Guess history with direction arrows
- Attempt counter and best score
- Win celebration with confetti
- Responsive, desktop-first layout
- Light and dark mode (follows system setting)
- Respects reduced-motion preferences

## Versions

| File | Description |
|------|-------------|
| `index.html` / `guess-desktop-en.html` | Desktop two-column UI with animated background (English) |
| `guess-desktop.html` | Desktop UI with Hinglish text |
| `guess-arcade.html` | Neon arcade style |
| `guess-terminal.html` | Retro amber terminal style |

## How to Play

1. Enter a number between 1 and 100.
2. Click **Guess** or press **Enter**.
3. Follow the hint: *Higher* means the number is bigger, *Lower* means it is smaller.
4. Keep narrowing it down until you find the secret number.

## Run Locally

No build step or dependencies are needed. Just open any HTML file in your browser:

```bash
git clone https://github.com/Abhishek210201/guess-game.git
cd guess-game
# open index.html in your browser
```

Fonts are loaded from Google Fonts, so an internet connection is needed for the intended typography. The game still works offline with fallback fonts.

## Built With

- HTML5
- CSS3 (custom properties, animations, backdrop filters)
- Vanilla JavaScript

No frameworks or libraries.

## Original Idea

This started as a simple Python console game:

```python
import random
n = random.randint(1, 100)
...
```

The web version keeps the same higher/lower logic and adds a graphical interface.

## Author

**Abhishek** — [@Abhishek210201](https://github.com/Abhishek210201)

## License

Free to use for learning. Add a license file if you want to set specific terms.

# ♻️ RECYFUN

A small web app, in French, that teaches children how to sort their waste through lessons, a drag-and-drop game and a quiz.

## Features

| Section | What it does |
|---|---|
| **Accueil** (Home) | Introduces the app and how it works |
| **Jeu de Tri** (Sorting game) | Drag six waste items into the matching bins, with feedback on each drop |
| **Apprendre** (Learn) | Explains the four waste categories and includes a video |
| **Quiz** | Four multiple-choice questions with a running score |
| **Récompenses** (Rewards) | Displays four badges (one shown as unlocked) |

## Sorting guide used in the app

| Bin | Color | Examples |
|---|---|---|
| Plastique | Yellow | Bottles, containers, plastic packaging |
| Papier | Blue | Newspapers, magazines, cardboard |
| Verre | Green | Glass bottles and jars |
| Organique | Brown | Food scraps, peelings, garden waste |

Sorting rules and bin colors vary by country and town, so check your local ones.

## Built with

HTML, CSS and plain JavaScript. There are no dependencies and no build step.

## Project structure

```
.
├── index.html   # Page content and the five sections
├── style.css    # Layout, colors, animations, responsive rules
├── script.js    # Navigation, sorting game, quiz, confetti, touch support
└── vid.mp4      # Video shown in the "Apprendre" section
```

## Getting started

1. Download or clone the project.
2. Keep all four files in the same folder.
3. Open `index.html` in a web browser.

To test on a phone, serve the folder from your computer:

```bash
python -m http.server 8000
```

Then open `http://<your-computer-ip>:8000` on a phone connected to the same network.

## How to use

- Use the top menu to switch between sections.
- In the sorting game, drag an item onto a bin with a mouse or a finger. **Recommencer** restarts the game.
- In the quiz, pick an answer, then click **Question suivante** for the next one.

## Customizing

- **Quiz questions:** edit the `questions` array in `script.js`. Each question needs four options and the index of the correct one (starting at 0).
- **Waste items:** add a `.waste-item` element in `index.html` with a `data-type` of `plastique`, `papier`, `verre` or `organique`.
- **Colors:** change the variables in `:root` at the top of `style.css`.

## Known limitations

- Badges are static and do not unlock as you play.
- Progress and score are lost when the page is reloaded.
- The quiz total goes up each time a question is shown, even if it is skipped or repeated.
- On touch screens, the page can scroll while dragging, and an item can land in the wrong place or stay there after a drop or restart.
- The footer links are placeholders.
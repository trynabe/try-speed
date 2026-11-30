# Try-Speed 1.1.0

Try-Speed is a browser-based typing practice app for English and Thai. Practice with timed or unlimited sessions, see your speed and accuracy as you type, and track personal bests across languages, difficulties, and durations.

Choose a 30-, 60-, or 120-second session, enter a custom duration, or keep typing in unlimited mode. Your language, themes, and practice records are saved in the browser.

## Key Features

- **English and Thai practice** — Switch between `EN` and `TH`, with three difficulty levels for each language.
- **Timed and unlimited sessions** — Set a whole-number duration from 1 to 3,600 seconds or choose `inf` to keep practicing without a time limit. Select **Finish & Save** to record an unlimited session.
- **Real-time typing feedback** — See correct characters, mistakes, and mistyped spaces as you type. The sliding caret tracks input and scrolls with the text.
- **Live scoring** — View net WPM, raw WPM, CPM, accuracy, and character counts. Scores update as you correct input.
- **Session history and personal bests** — Review or clear the latest 100 sessions. Personal bests are tracked by language, difficulty, and duration and can retain older scores.
- **Appearance settings** — Choose a preset theme or set your own accent, caret, and background colors.
- **Typing sounds** — Use built-in switch sounds or upload a custom audio file, with volume and mute controls.
- **Keyboard shortcuts** — Restart a session, generate new practice text, or erase characters and words without leaving the keyboard.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript ES modules |
| Fonts | JetBrains Mono, IBM Plex Sans Thai, Noto Sans Thai |
| Browser storage | Web Storage API |
| Typing audio | Web Audio API |
| Testing and CI | Node.js 22+, Node.js test runner, GitHub Actions |

## Project Structure

```text
try-speed/
├── index.html       Application and controls
├── css/             Layout, typing interface, and component styles
├── js/              Typing engine, timer, text generation, storage, audio, and UI
├── tests/           Unit and regression tests
├── reports/         Project audit notes
├── .github/         GitHub Actions workflow
└── package.json     Node.js requirement and test command
```

## Related Documentation

- [Project audit report](reports/project-audit-2026-09-20.md)
- [Test workflow](.github/workflows/test.yml)

### Running Locally

Serve the project over HTTP so the browser can load its JavaScript modules. Run either command from the repository root.

```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve . -l 8080
```

Open [localhost:8080](http://localhost:8080) in your browser.

### Running Tests

Use Node.js 22 or newer. The test suite runs without installing npm dependencies.

```bash
npm test
```

The suite covers session deadlines and completion, exact elapsed-time scoring, unlimited text continuation, input composition, storage recovery, modal focus, custom audio, Thai dictionaries and rendering, and compatibility with older records.

### Practice Settings

| Difficulty | English | Thai |
| --- | --- | --- |
| Easy | Common lowercase words | Short common words |
| Medium | Randomized words with punctuation and capitals | Upper and lower vowels and all four tone marks |
| Hard | Complex vocabulary, numbers, dates, quotes, parentheses, and punctuation | Specialist vocabulary, longer words, numbers, and punctuation |

Thai words are separated by single spaces for spacebar practice. Switch your keyboard to Thai before starting. Combining vowels and tone marks share a visual group, and each typed character receives immediate correctness feedback and can be erased independently during input method editor (IME) composition.

JetBrains Mono is used for the interface and English text. Thai text uses IBM Plex Sans Thai with Noto Sans Thai, Leelawadee UI, and Tahoma as fallbacks. The caret slides as you type, blinks while idle, and glows during use.

Available themes include Matrix Green, Dracula, Cyberpunk Neon, Nord, Monokai, Catppuccin Mocha, Clean Light, and Default Dark. The chosen theme and custom colors are saved in `localStorage`.

History entries show the language and CPM. Records saved before Thai support are kept as English records.

### Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Tab` then `Enter` or `Ctrl` + `Enter` | Restart with the same text |
| `Esc` | Generate new practice text |
| `Backspace` | Erase the previous character |
| `Ctrl` + `Backspace` | Erase the previous word |

### How Scores Are Calculated

- **CPM** — Correct characters still present divided by elapsed minutes.
- **Net WPM** — Correct characters still present divided by five, then divided by elapsed minutes.
- **Raw WPM** — All typed keystrokes divided by five, then divided by elapsed minutes.
- **Accuracy** — Correct keystrokes divided by all keystrokes, including mistakes that were later erased.

The same formulas apply to both practice languages. Spaces, Thai vowels, and tone marks each count as one character. WPM uses a standard five-character unit. For example, 150 correct characters in 30 seconds gives 300 CPM and 60 WPM. The final results use the same elapsed time as the live scoring, and each displayed metric is rounded independently.

### Custom Typing Sounds

Custom files must be smaller than 3.5 MiB and fit within the available browser storage. If an upload fails, the previous sound is kept. Each keystroke plays up to the first 0.25 seconds of the file, with up to 16 overlapping sounds. Muting stops active custom sounds, and changing the volume also affects sounds that are already playing.

## Project Status

**Version 1.1.0**

English and Thai practice, timed and unlimited sessions, local records, and customization are implemented. GitHub Actions runs the test suite on pushes and pull requests targeting `main`.

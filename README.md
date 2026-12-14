# POPFINITY

**Pop. Match. Conquer.**  
A colourful HTML5 bubble-shooter puzzle game developed by **SOMA Labs**.

## About the Game

POPFINITY is a browser-based bubble puzzle game. Aim and shoot bubbles, match colours, clear formations, complete levels, and earn stars and coins.

## Game Modes

- **Classic Mode** — Progress through a 120-level campaign.
- **Challenge Mode** — Take on special targets and limited-shot challenges.
- **Endless Mode** — Keep playing as bubbles descend and try to beat your high score.
- **Time Attack** — Play against a 90-second timer.
- **Daily Challenge** — Try the daily puzzle for a bonus reward.

## Features

- 120-level progression and chapter-based level selection
- Bubble aiming, shooting, matching, and swapping
- Score, stars, coins, and player progress
- Daily login rewards and missions
- Achievements and statistics
- Power-up shop and gameplay power-ups:
  - Bomb
  - Rainbow
  - Fire
  - Lightning
  - Colour Changer
  - Extra Shots
- Player avatars and settings
- Sound effects, background music, volume, and aim-guide settings
- Local high-score board
- Responsive interface with touch controls for mobile devices

## Technology

- HTML5
- CSS3
- JavaScript
- HTML Canvas
- Web Audio API

The game is contained in a single `index.html` file and does not require a package installation or build step.

## How to Run

1. Download or clone this project.
2. Open the project folder.
3. Open `index.html` in a modern web browser.
4. Start playing.

For local testing, you can also serve the folder with any simple static web server and open the local address in your browser.

## Controls

### Mouse and Touch

- Move or drag to aim.
- Click or release your touch to shoot.
- Tap/click the next-bubble area to swap bubbles.
- Use the on-screen buttons to pause or activate power-ups.

### Keyboard

| Key | Action |
| --- | --- |
| `←` / `→` | Adjust aim |
| `Enter` / `↑` | Shoot |
| `Space` or `S` | Swap the current and next bubbles |
| `Esc` | Pause or resume |

## Saving Progress

The game saves player progress in the browser's `localStorage` on the current device and browser.

**Note:** This is local device storage, not an online account or cloud-save system. Progress may not transfer to another browser or device, and clearing browser data may erase it.

## Compatibility

Designed as a browser-based HTML5 game with responsive layout and touch input. It can be played with a mouse/keyboard on desktop and touch controls on supported mobile browsers.

Actual performance and compatibility can vary by browser and device; test the release build on your target platforms before publishing.

## Project Structure

```text
POPFINITY/
└── index.html
```

## Developer

**SOMA Labs**  
Game: **POPFINITY**  
Tagline: **Pop. Match. Conquer.**

## Credits

Created and developed by SOMA Labs.

## License

No license file or reuse permissions are specified in this project. Add a `LICENSE` file if you intend to grant others permission to use, modify, or distribute the code.

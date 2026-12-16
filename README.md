# Azul round scorer

A single-page score keeper for the board game [Azul](https://www.planbgames.com/en/games/azul), for 2 to 4 players. You tap the tiles each player adds to their wall during the Wall-tiling phase, and it works out the adjacency points, floor-line penalties and end-game bonuses. Every wall and score is saved between rounds.

It's one self-contained `index.html` file, with no build step and no dependencies.

## Features

- **Tap-to-score walls:** each player gets a 5×5 wall in the standard colour layout. Tap the spot where a new tile goes, and its points appear on the tile straight away.
- **Correct placement order:** tiles placed in the same round are scored from the top row down, as the rules require. A new tile only links to tiles already on the wall or to ones placed higher up that round.
- **Floor line:** a stepper sets how many tiles landed on the floor, with the −1, −1, −2, −2, −2, −3, −3 penalties applied. A score never drops below 0.
- **Up to 4 players:** tabs show each player's score, and one button scores the whole table at once.
- **End-game bonus:** a running tally of the bonuses for complete rows (+2 each), columns (+7 each) and colours (+10 each). The page flags the end of the game once anyone completes a row.
- **History and undo:** a round-by-round log for each player, and an undo for the last scoring.
- **Fixes:** rename players, set a score by hand, and edit a wall directly if something was entered wrong.
- **Saved automatically:** state is kept in the browser's `localStorage`, so closing the tab doesn't lose the game.
- **Light and dark mode:** follows the system setting.

## Usage

### Run it locally

Download `index.html` and open it in any modern browser. No server is needed.

### Host it with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick your main branch and the `/ (root)` folder, then save.
4. The scorer will be live at `https://<your-username>.github.io/<repo-name>/`.

Open that link on your phone at the table, and add it to your home screen for quick access.

## How scoring works

During the Wall-tiling phase, each newly placed tile scores straight away:

- **No neighbours:** if no tile touches it horizontally or vertically, it scores 1 point.
- **Row links:** if it touches tiles in its row, count every tile in that unbroken horizontal line, including the new one.
- **Column links:** if it touches tiles in its column, count every tile in that unbroken vertical line, including the new one.
- **Both directions:** if it links both ways, add the two counts. The new tile is counted twice.

Tiles already on the wall never score again on their own. They only add to the count when a new tile links to them.

End-game bonuses: +2 for each complete horizontal row, +7 for each complete vertical column, and +10 for each colour with all 5 tiles placed.

See the [official rulebook](https://www.dover.nh.gov/Assets/government/city-operations/library/borrow/library-of-things/azul-rulebook.pdf) for the full rules.

## Storage notes

- **Per browser:** data is saved in `localStorage` under the key `azul-scorer-v2`. It stays in the browser and device you use, and isn't synced anywhere.
- **Clearing data:** clearing your browser's site data resets the scorer.
- **Older saves:** a save from the earlier single-player version (`azul-scorer-v1`) is imported automatically as Player 1.

## Fonts

The page loads [Cinzel](https://fonts.google.com/specimen/Cinzel) and [Figtree](https://fonts.google.com/specimen/Figtree) from Google Fonts. Offline, it falls back to system fonts and everything else still works.

## Disclaimer

This is an unofficial, fan-made tool. Azul is a trademark of Plan B Games / Next Move Games, and this project is not affiliated with or endorsed by them.

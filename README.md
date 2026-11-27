# Games I Made

GitHub Pages builds this site with Jekyll every time you push to `main`. You don't need to install anything or run a build.

## Adding a game

1. Put the cover image in `covers/` and any screenshots in `games/media/`.
2. Copy `_game-template.md` to `_games/<game-name>.md` and fill it in.
3. Commit and push. After a minute or two, the new page and its home-page card appear.

## How it fits together

| Path | What it is |
| --- | --- |
| `_games/*.md` | One file per game. This is the "database". |
| `_layouts/game.html` | The layout used to draw every game page |
| `_includes/card.html` | One card on the home page |
| `index.html` | The home page. It lists favorites (`featured:`), then all games, newest `number` first. |
| `style.css`, `games/style.css` | Home page and game page styles |

If a push doesn't show up on the site, check the **Actions** tab on GitHub. A typo in a game file (usually an unquoted `#` or `:`) makes the build fail, and the error message names the file.

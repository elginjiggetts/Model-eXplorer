# Model eXplorer

Public Windows downloads of [Model eXplorer](https://github.com/elginjiggetts/Model-eXplorer/releases).

## Latest release: v1.8.6

**[Download the one-click installer (Model_eXplorer_Setup.exe)](https://github.com/elginjiggetts/Model-eXplorer/releases/latest/download/Model_eXplorer_Setup.exe)**

Run it and it downloads everything, installs Model eXplorer, and adds Start menu and Desktop shortcuts. No 7-Zip needed. Windows may show a blue "Windows protected your PC" screen because the installer is not code-signed: click **More info**, then **Run anyway**.

**Release page:** https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.6

### Manual download (split parts)

The build is split into 6 parts because of GitHub's 2 GB per-file limit. Download **every part** (and optionally `SHA256SUMS.txt`) into the same folder:

- [Model_eXplorer_v1.8.6.7z.001](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.001) (1,992,294,400 bytes)
- [Model_eXplorer_v1.8.6.7z.002](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.002) (1,992,294,400 bytes)
- [Model_eXplorer_v1.8.6.7z.003](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.003) (1,992,294,400 bytes)
- [Model_eXplorer_v1.8.6.7z.004](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.004) (1,992,294,400 bytes)
- [Model_eXplorer_v1.8.6.7z.005](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.005) (1,992,294,400 bytes)
- [Model_eXplorer_v1.8.6.7z.006](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/Model_eXplorer_v1.8.6.7z.006) (1,692,156,953 bytes)
- [SHA256SUMS.txt](https://github.com/elginjiggetts/Model-eXplorer/releases/download/v1.8.6/SHA256SUMS.txt)

### Extract and run

1. Install [7-Zip](https://www.7-zip.org/) (or WinRAR) if you do not already have it.
2. Keep all six parts in the same folder. Do not rename them.
3. Right-click `Model_eXplorer_v1.8.6.7z.001` and choose **7-Zip -> Extract Here** (or run `7z x Model_eXplorer_v1.8.6.7z.001`).
4. Run `Windows\Model_eXplorer_v1.8.6.exe`.

### SHA256 checksums

```
2780dc11a8d8f7de19ba1cac796512ee145a499ad2f0910f53700808d2848282  Model_eXplorer_v1.8.6.7z.001
d15c25bff1777403349fc02115e63e84a13a9f15f536e13cecb02cb30b057122  Model_eXplorer_v1.8.6.7z.002
f94d825ee1151207166ddc1da922deed24c102084b584e0b60451fa8419796fc  Model_eXplorer_v1.8.6.7z.003
042d9225c9be23ed7a8f63eb9e18dd7019aa75151228213fc74e0bd8e55b14a9  Model_eXplorer_v1.8.6.7z.004
142fe2409099d3d024b0dd69ce6a940f470886002a835e916826c407a841d61b  Model_eXplorer_v1.8.6.7z.005
6bb80b8748ffcdb10245091886a206eb67b03b2c9b41d4504ebfaa38087b19d7  Model_eXplorer_v1.8.6.7z.006
```

## What's new in v1.8.6 (since v1.8.5b)

- **Games tab:** new Games tab on Select Model, with a GAME badge on game tiles. Demo Drop and Pulled Over ship with every install and are free to play.
- **Game posters:** game tiles show their real posters and the short names "Demo Drop" and "Pulled Over". A VIEW button opens the poster full screen, and a HIGH SCORE button opens the top-20 list and your total.
- **Scoring:** scores are saved locally (Documents\ModelExplorer\Scores\scores.json) and online. Runs played offline are queued and sent later. Character Select shows your total points in the upper right.
- **Edit Model on games** opens the real 3D level editor. Saving updates the game and Play reloads it.
- **Reachability check** at run time moves pieces the player can't reach (up to 20 m).
- **Sidewalk crowd** near roads in the games (superheroes and rappers excluded).
- **Pulled Over driving:** a single readable speedometer that uses the real speed, a minimap with the venue, a bigger direction arrow and a venue beacon. The car freezes on Busted, Game Over and a win, is blocked by walls, and sets itself upright after a flip. Helper pieces are hidden during play.
- **5 new cars now drive and steer** (Lamborghini, Limo, Sprinter, Cybertruck, Range Rover).
- **Pac's 7/8/9 social moves fixed** (talking and kissing now line up with the other person).
- **Two editions:** free "Model eXplorer" (play the shipped games and explore models) and "Model eXplorer PLUS" (trial or subscription: create, import and edit). Locked features show a "Requires Model eXplorer PLUS" prompt.
- **UI fixes:** 8 tabs fit on Select Model, tile names are no longer cut off, and black game thumbnails are fixed.

Known rough edges: Pulled Over has no roadblocks yet; game pieces use simple shapes for now.

See the [v1.8.6 release notes](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.6) for details.

## Earlier releases

- [v1.8.5b](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.5b)
- [v1.8.4](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.4)
- [v1.8.2](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8.2)
- [v1.8](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.8)
- [v1.7.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.7.1)
- [v1.6.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.6.1)
- [v1.5.7](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.5.7)
- [v1.5.1](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.5.1)
- [v1.4](https://github.com/elginjiggetts/Model-eXplorer/releases/tag/v1.4)

# G-Mang HUD MattFor Edition

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A very, VERY old HUD that I still use and have updated over the years for my own deranged spy main needs.

![The HUD in four views: the main menu, the scoreboard on Badlands, the class menu on joining a server, and a Spy's HUD mid-run with the speedometer at 319](docs/images/showcase.png)

## Features

The quintessential spy main hud. I've been using it for over 15 years. Implemented fixes other people have made over the years, included some of my own, like the speedometer f.e, moved to the side as to not obscure the cloaks. Also, fixed the scoreboard, as it was trash on all of the other versions.

- A speedometer above the cloak meter, placed so the Spy-cicle meter still fits.
- A scoreboard with streak, dominations, score, class and ping for every player.
- Objective, payload and disguise panels moved out of the way of the net graph and the disguised Spy's HUD.
- The HUD version in the corner of the main menu, so you can tell which copy is installed.
- 42 alternate layouts in `customizations/`: health, ammo, charge meters, target ID, quick switch, main menu, spectator and more.

## Install

1. Download the .zip from GitHub (Code, then Download ZIP) and unzip it.
2. Put the folder in your TF2 install dir here: `tf/custom/`. `info.vdf` must sit directly in it, for example `tf/custom/g-mang-hud-mattfor-edition/info.vdf`.
3. Start the game.

And that's it!

The speedometer reads a material that is not in this repo: `vgui/replay/thumbnails/speedometer` with its `numbers` texture, from [speedometer in any hud](https://www.tf.gg/61625/speedometer-in-any-hud). Put those files in `tf/materials/vgui/replay/thumbnails/`. The rest of the HUD works without them.

## Customizing

Every file in `customizations/` is a variant of one HUD element. Its first line names the file it replaces, for example `"Resource/UI/HudPlayerHealth.res"`. Copy the variant over that file in `resource/ui/` under the plain name (`HudPlayerHealth__CROSS.res` becomes `HudPlayerHealth.res`). Then type `hud_reloadscheme` in the console, or restart the game.

## License

MIT, see [LICENSE](LICENSE). By [MattFor](https://github.com/MattFor).

Based on [G-Mang HUD](https://github.com/TF2HUDsArchive/G-Mang-Hud). The fonts in `resource/` belong to their respective owners.

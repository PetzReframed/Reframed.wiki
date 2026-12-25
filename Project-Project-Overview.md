# Reframed

[Documentation](Home) | [Project](Project)

Reframed brings PF.Magic’s virtual pet games to modern browsers and desktops.

## The games

[Petz 5](Petz) recreates the behavior of the original pets, toys and playscenes. Players can bring their original `.pet`, `.dog` and `.cat` files into the game. The [original-game bug index](Petz-Original-Game#bugs-of-the-original-game) records deliberate fixes to the original behavior.

[Oddballz](Oddballz) covers the seven retail creatures and six downloadable eggs. Its [scope and assets](Oddballz-Scope-And-Assets#scope) explain which editions and features the port covers.

[Babyz](Babyz) offers all seven rooms of the house in the browser and in desktop apps, with single, twin and imported `.baby` adoptions, group play for up to three babies, voice controls, records and Baby Books.

## Petz compatibility

Simulation, drawing and saves run on the player’s device. The compatibility target includes the original timing and random choices, all 157 Petz 5 toy modules and the twelve [earlier-game toys](Petz-World-Toy-Families#earlier-game-toys). Checks follow normal player actions in both the worker and main-thread runtimes, including taking out a toy, changing rooms, reloading and putting it away.

## Run locally

See [local setup](Setup-Assets-And-Running) for the server and game resources. The [game chooser](https://reframed.petzonline.party/games/) offers browser play for Petz 5, Oddballz and Babyz (with desktop download links for Petz 5 and Oddballz on the chooser page), and Windows, macOS and Linux desktop installers for all three games are published on [GitHub Releases](https://github.com/PetzReframed/Reframed/releases).

## Project structure

Game-specific code lives under `petz/`, `oddballz/` or `babyz/` in the source, resource, tool and test directories. The games share their web server, file management and parts of their interface. See [architecture and deployment](Project-Architecture) for the browser and server responsibilities.

## Development

The [testing guide](Testing) explains how to run checks and compare game behavior with the originals. [GitHub Issues](https://github.com/PetzReframed/Reframed/issues) holds bug investigations and feature requests. The maintainers organize this work on the [roadmap](https://github.com/orgs/PetzReframed/projects/1).

## Original resources and attribution

See the [asset conversion policy](Setup-Assets-And-Running#asset-conversion-policy) for the formats Reframed uses and the [source catalog](Research-References) for external references.

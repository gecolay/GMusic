# [GMusic](https://github.com/gecolay/GMusic) - [GPlugin](https://discord.gg/Cy2P4AU)

## Overview

This repository contains the GMusic project!

- Download: [GMusic - Modrinth](https://modrinth.com/plugin/gmusic)
- Download: [GMusic - Spigot](https://www.spigotmc.org/resources/GMusic.84004)
- Download: [GMusic - PaperMC Hanger](https://hangar.papermc.io/gecolay/GMusic)
- GitHub: [GMusic - GitHub](https://github.com/gecolay/GMusic)
- Discord: [GPlugins - Discord](https://discord.gg/Cy2P4AU)

## Local development

### Local project

Clone the repository:
```bash
git clone https://github.com/gecolay/GMusic.git
```

### Build

Run the `gradlew build` command.

The final `GMusic-x.x-x.jar` file will be in the [`build/libs`](./build/libs) folder.

The first build sets up a Minecraft server for every supported version, which takes a while. Later builds reuse them.

### Project structure

- [`core`](./core): the plugin and its API
- [`mcv`](./mcv): the server-internal (NMS) code, one module per Minecraft version range
- [`resources`](./resources): `plugin.yml`, config, language files and the resource pack

Each version module in `mcv` only holds the files that changed since the previous version and inherits all other files
from the versions before it, with the package names rewritten. Every version is still compiled against its own server.
The `gradle.properties` of a module sets the server it is compiled against.

To add a Minecraft version, create `mcv/vX_Y` with a `gradle.properties` and add it to `VersionService`. To change a
file for one version only, copy it from the module's `build/generated/sources/inherited` folder into the module's own
sources and edit it there.

## Pull requests

You can create a pull request to submit your code to this repository: [Pull requests](https://github.com/gecolay/GMusic/pulls)

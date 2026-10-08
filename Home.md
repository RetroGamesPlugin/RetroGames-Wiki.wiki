# Welcome to the RetroGames Wiki!

## About

RetroGames is a Bukkit plugin that allows you to play various retro games on the Minecraft server.

What started as a proof-of-concept project for the [Sprites](https://github.com/blablubbabc/Sprites) plugin, quickly grew into a full suite of retro game replications and a surrounding framework. The games are either played on a 2D screen in front of the player, or use a combination of 2D sprites and Minecraft [item models](https://minecraft.wiki/w/Model#Item_models) to render a 3D level. The Minecraft movement inputs are used as the controller.

You can play the built-in games, or, as a developer, write add-on plugins that integrate your own games.

As a demonstration of what can be achieved, the plugin contains the following modules:
- `nes`: A Java [NES](https://de.wikipedia.org/wiki/Nintendo_Entertainment_System) emulator that can play arbitrary NES ROMs with support for up to two players. Results may vary and not all ROMs may actually work.
- `nes-smb`: A tuned module for importing and emulating the NES [Super Mario Bros.](https://de.wikipedia.org/wiki/Super_Mario_Bros.).
- `mario`: A Java re-implementation of the first level of the NES Super Mario Bros., using the same imported NES assets.
- `lf2`: A Java re-implementation of [Little Fighter 2](https://www.lf2.net/index_en.html) that uses the original game files.
- `doom`: A Java port of the [DOOM engine](https://github.com/id-Software/DOOM) that can import and play the original DOOM, but also various other games and extensions that were created for the same engine (results may vary). The games are rendered either as 2D screen in the original resolution, or as a 3D level using either sprites or a mix of sprites and Minecraft item models (best performance).

## Performance

All games run with playable frames per second, between 20-400+ FPS, depending on the game, how it is rendered, and your PC specs. Performance is primarily limited by how many text glyphs and item models the Minecraft client can render on your PC and how often this data changes and must be resent (bandwidth between the server and client).

During testing on vanilla Minecraft 1.21.4 and a [Spigot](https://www.spigotmc.org/) server without other plugins, we were able to play DOOM deathmatch with 4 players in the `models` render mode on a small shared Minecraft hoster (8 GB RAM, 4 shared CPU cores) with 60-400 FPS and stable 20 server TPS.

However, don't expect this plugin to be a safe addition to your vanilla Minecraft server: In its current state, this is primarily an experimental proof-of-concept and fun side project. **Expect the worst:** Bugs, crashes, and corruption of your server's world data.

## Copyrighted Game Assets

The plugin does not bundle copyrighted game ROMs or assets. Server admins have to provide these assets themselves and place them in the plugin's data folder. The plugin then imports these assets, processes them and generates resource packs that contain the required resources, i.e. the font textures, model textures, and sound files. These resource packs are distributed to players when they start a game.

Server operators are solely responsible for ensuring that any ROMs and game assets supplied to the plugin and any resulting resource packs are used and distributed in accordance with applicable law and licenses. Adding copyrighted ROMs or game assets and letting the plugin distribute them via the generated Minecraft resource packs to players on a public server is likely problematic.

## AI Disclosure

Although lots of the code was created manually, I probably wouldn't have been able to get this plugin to its current state within the limited amount of time I have available without the help of an AI agent. Especially the integrated NES emulator, the [Little Fighter 2](https://www.lf2.net/index_en.html) re-implementation and the [DOOM engine](https://github.com/id-Software/DOOM) port and level importer would likely not have been feasible.

## The Future and Getting Involved

In its current state, this project is primarily a demonstration of what is possible with Minecraft server side modding and the [Sprites](https://github.com/blablubbabc/Sprites) plugin. But one can easily see how this plugin could be extended in all kinds of ways: New games, fixes and feature additions to the current example games, additions to the surrounding framework, etc. The possibilities seem endless.

However, the plugin is already quite large and my time is limited. So I will be working on this project from time to time, update it, extend it, as I find time and motivation, but don't expect a continuous flow of updates.

If you are a developer and want to contribute:
- Prefer small focused PRs for bug fixes and general framework additions. Large PRs, additions that increase the maintenance effort during Minecraft updates, or things that are either of limited general use or could be achieved via a separate add-on plugin, are unlikely to get merged.
- Prefer to implement your game ideas as separate add-on plugins.

Everyone is invited to share their ideas and game creations in the [forum](https://github.com/RetroGamesPlugin/RetroGames-Wiki/discussions)!

## Technical Background: The Sprites Plugin

[Sprites](https://github.com/blablubbabc/Sprites) is a Bukkit plugin that allows the Minecraft server to render arbitrary (but predefined) 2D sprites in Minecraft. The plugin converts sprite sheets into custom Minecraft [fonts](https://minecraft.wiki/w/Font) that can be sent to clients via [resource packs](https://minecraft.wiki/w/Resource_pack) and then rendered in-game via [Text Displays](https://minecraft.wiki/w/Display#Text_Displays). By altering the text of these text displays, we can play sprite animations in-game with up to 20 frames per second (the server's tick rate).

The text displays can be configured to either always face the player, or be placed stationary in the world. The latter can be used to construct a 3D scenery based on flat 2D sprites.

Text displays can be moved around and their movement can be interpolated smoothly by the client.

The generated resource packs are sent by the server and automatically installed by players, so no client-side modifications are required.

The only limits are:
- Font glypyhs can be at most 256x256 pixels large. To display larger images, on has to either split them into multiple glyphs, or scale the image down to 256x256 and then scale up the text display in-game.
- The server can dynamically update the resource packs of players. However, each update shows a loading screen on the client.
- Individual resource packs cannot be greater than ~250MB. However, the resources can be split into multiple resource packs sent by the server and are merged locally by the client. However, the client may crash if the size of the extracted resources exceeds their memory or VRAM limits.
- At some point, the number of text displays, rendered glyphs and updates affect the Minecraft server performance, network bandwidth, and the client-side rendering performance.


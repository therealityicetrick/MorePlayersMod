# MorePlayersMod
A host-side MelonLoader/HarmonyX mod for Dumb Ways to Build that removes the 4-player lobby limit.
# MorePlayersMod

An open-source MelonLoader/HarmonyX mod for ***Dumb Ways to Build*** that bypasses the default 4-player lobby limit, allowing up to 7–8 players in a single multiplayer session.

- **Nexus Mods Page (~600 downloads, 4,000+ views):** [MorePlayers on Nexus Mods](https://www.nexusmods.com/dumbwaystobuild/mods/1)

## Features
- **Host-Side Only:** Only the lobby host needs this mod installed—other players can join expanded lobbies with an unmodified game.
- **Seamless Lobby Expansion:** Removes the hardcoded 4-player cap without breaking standard matchmaking or lobby flow.

## How It Works
Using HarmonyX, the mod hooks into `Fusion.NetworkRunner.StartGame` at runtime and modifies the session's `PlayerCount` parameter before the Photon Fusion network session initializes.

## Installation
1. Install [MelonLoader](https://melonwiki.xyz/) (IL2CPP) for *Dumb Ways to Build*.
2. Download the latest compiled `.dll` release from the [Nexus Mods page](https://www.nexusmods.com/dumbwaystobuild/mods/1).
3. Place `MorePlayersMod.dll` inside your game's `Mods/` folder.
4. Launch the game and host a lobby.

## Building from Source
1. Clone this repository.
2. Reference `MelonLoader.dll`, `0Harmony.dll`, and the game's IL2CPP assemblies (`Assembly-CSharp.dll`, `Fusion.Runtime.dll`, `Il2CppInterop.Runtime.dll`) from your local MelonLoader directory.
3. Build the project targeting **.NET 6.0**.

## License
This project is open-source and licensed under the [MIT License](LICENSE).

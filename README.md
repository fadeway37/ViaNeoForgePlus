<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
  <img src="src/main/resources/assets/viafabricplus/icon.png" width="150" alt="ViaNeoForgePlus logo">
  <h1>ViaNeoForgePlus</h1>
  <a href="https://neoforged.net"><img src="https://img.shields.io/badge/Mod%20Loader-NeoForge-orange" alt="Mod Loader: NeoForge"></a>
  <img src="https://img.shields.io/badge/Environment-Client-purple" alt="Environment: Client">
  <a href="https://github.com/ViaVersion/ViaFabricPlus"><img src="https://img.shields.io/badge/Port%20of-ViaFabricPlus-blue" alt="Port of ViaFabricPlus"></a><br/>
  <a href="https://modrinth.com/mod/vianeoforgeplus"><img src="https://img.shields.io/badge/dynamic/json?color=158000&label=downloads&prefix=+%20&query=downloads&url=https://api.modrinth.com/v2/project/PMtL44Ny&logo=modrinth" alt="Modrinth Downloads"></a>
  <a href="https://github.com/fadeway37/ViaNeoForgePlus/actions/workflows/build.yml"><img src="https://github.com/fadeway37/ViaNeoForgePlus/actions/workflows/build.yml/badge.svg" alt="Build Status"></a>

  <p><strong>Join older Minecraft Java servers from a NeoForge client.</strong></p>
</div>

**ViaNeoForgePlus** ports [ViaFabricPlus](https://github.com/ViaVersion/ViaFabricPlus) to
[NeoForge](https://neoforged.net/). It uses [ViaVersion](https://github.com/ViaVersion/ViaVersion) to translate
network traffic and adjusts movement, interactions and rendering to match the selected server version.

## How to use

- [Step-by-step installation and usage guide](docs/USAGE.md)
- Found a bug? Please report it on the [issue tracker](https://github.com/fadeway37/ViaNeoForgePlus/issues)

## Compatibility

Install the mod on the client only. Protocol selection applies to multiplayer and does not convert singleplayer
worlds or resource packs. Use resource packs made for your client version.

### Supported client versions

Each build targets one Minecraft version. For older clients, use a build for the matching branch.

| Minecraft client | Feature updates | Bug fixes |
| --- | --- | --- |
| 26.3 | Yes | Yes |
| 26.2 | No | Yes |
| 26.1.x and older | No | No |

### Supported server versions

- Release: 1.0.0–26.3
- Beta: b1.0–b1.8.1
- Alpha: a1.0.15–a1.2.6
- Classic: c0.0.15–c0.30, including Classic Protocol Extensions (CPE)
- April Fools: 3D Shareware, 20w14infinite and 25w14craftmine
- Combat snapshots: Combat Test 8c

See [ViaVersion's snapshot policy](https://github.com/ViaVersion/ViaVersion#snapshot-support) for new releases.

## Bedrock Edition

Bedrock servers and Realms require the separate
[ViaNeoForgePlus Bedrock](https://github.com/fadeway37/viafabricplus-bedrock) addon.
Check its Minecraft and core version requirements before installing. **Addon 1.0.0 targets Minecraft 26.2**
and cannot be used with this 26.3 build.

## For developers and contributors

- [Contribution guide and development setup](CONTRIBUTING.md)
- [API and integration examples](docs/DEVELOPER_API.md)
- [Maintenance and release checks](docs/MAINTAINING.md)

## Credits

Thanks to the [ViaFabricPlus contributors](https://github.com/ViaVersion/ViaFabricPlus/graphs/contributors).
The Bedrock addon ports [ViaFabricPlus Bedrock](https://github.com/florianreuth/viafabricplus-bedrock),
which uses [ViaBedrock](https://github.com/RaphiMC/ViaBedrock).

## Server rules

Check the server's rules before joining. Some servers restrict protocol translation or flag it in anti-cheat checks.

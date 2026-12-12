# ViaNeoForgePlus usage

## Install and migrate

1. Set up a **Minecraft Java 26.3** instance with **NeoForge 26.3.0.38-beta** and **Java 25**.
2. Get the matching mod JAR from the [build artifacts](https://github.com/fadeway37/ViaNeoForgePlus/actions/workflows/build.yml)
   or [build it locally](../CONTRIBUTING.md#setting-up-a-workspace). Extract the artifact ZIP if needed.
3. Put `ViaNeoForgePlus-5.1.4.jar` in the instance's `mods/` folder. Remove older copies. Skip the sources JAR,
   Fabric Loader and Fabric API.
4. Start the NeoForge profile. Open **Multiplayer** and click **ViaNeoForgePlus** in the top right.
   You can also open **Mods → ViaNeoForgePlus → Config**.

Upgrading from 4.x? Back up `config/vianeoforgeplus/` first, remove the separate visuals module and review the
migrated settings. Visual features are included in the core. For Bedrock, check [addon compatibility](../README.md#bedrock-edition).

![The ViaNeoForgePlus button in the top right of the Multiplayer screen](preview/multiplayer.png)

## Protocol selection

While disconnected, select the version your server runs. Click **Back**, select the server and click **Join Server**.
This version applies to all servers unless you [set a version for a single server](#per-server-versions).

Browse by era or search all tabs by version or update name. For example, searching for `1.7.9` also finds the
`1.7.6-1.7.10` range. To use the version a server reports when you join, choose **Modern → Auto Detect (1.7+ servers)**.
If the server reports the wrong version, select it manually.

![The Modern tab with Auto Detect above the version list and 26.2 selected](preview/protocol_selection.png)

Click the **star** next to a version to add it to **Favorites** or remove it without changing your selection.
If you star the client's own version, that favorite follows the client when you upgrade.

![The Favorites tab with the 26.1–26.1.2 version range selected](preview/favorites.png)

### Per-server versions

Click **Add Server**, or select a saved server and click **Edit**. Click **Set version** in the top right.

![Set version on the Edit Server Info screen](preview/set_version_for_server.png)

Pick a version, or click **Reset** to use the global version again. Click **Back**, then **Done** to save the server.
Minecraft stores the override in `servers.dat` and uses it for both pinging and joining.

![The per-server version picker with Reset at the bottom](preview/force_version.png)

**Direct Connection → ViaNeoForgePlus** changes the global version. It does not save a version for the address.

## Server lists

While disconnected, open **ViaNeoForgePlus → Server lists**.

![The Server lists menu with ClassiCube and BetaCraft buttons](preview/classicube_servers.png)

### BetaCraft

Browse by era or search by server name or version. ViaNeoForgePlus selects the server's version when you join.
For **Online Mode** servers, sign in to Minecraft and enable **Settings → General → BetaCraft authentication**.

![BetaCraft servers with their versions, player counts and Online Mode labels](preview/betacraft_servers.png)

### ClassiCube

Sign in with a [ClassiCube account](https://www.classicube.net/) to see the server list. Enter the email code if
prompted. The mod saves your login in `classicube.json` and signs in again after a restart. Use **Logout** to remove it.

![The ClassiCube login screen with empty name and password fields](preview/classicube_login.png)

## Settings and commands

Open **Settings** to search across **General**, **Visual** and **Advanced**. In **General**, you can move the
buttons on the Multiplayer, Add Server and Direct Connection screens. Turn off **Save selected protocol version**
to start each session on the client's own version. Settings with a version range apply only inside that range.
**Advanced** options are for debugging.

![General settings for button positions, saving the selected version and BetaCraft authentication](preview/settings_selection.png)

| Client command | Effect |
| --- | --- |
| `/vianeoforgeplus settings` | Open settings. |
| `/vianeoforgeplus settime <time>` | Set local world time on Alpha a1.0.16.2 and older. |
| `/vianeoforgeplus listextensions` | List the server's Classic Protocol Extensions on c0.30 CPE. |

`/viafabricplus` is an alias for `/vianeoforgeplus`. Review diagnostic data before using commands that upload a dump.

## Configuration

The current instance stores these files under `config/vianeoforgeplus/`:

- `settings.json`: settings, selected protocol, favorites and the native version used to update favorites.
- `classicube.json`: saved ClassiCube login. Keep this file private.
- `viaversion.yml`, `viabackwards.yml`, `vialegacy.yml` and `viaaprilfools.yml`: protocol library settings.

NeoForge ignores library overrides in `config/vianeoforgeplus/jars/` and logs a warning. To change a bundled
library, [update the dependency and rebuild](MAINTAINING.md#update-dependencies).

## Troubleshooting

After joining a server, press **F3**. Look for `[ViaFabricPlus]` on the right. The line below the mod version shows
the client protocol (`C`) and server protocol (`S`). If the server version is wrong, check its saved override first.

![F3 showing ViaNeoForgePlus 5.1.4 on a NeoForge 26.3 client connected to a 26.1.2 server](preview/debug_hud.png)

Reproduce crashes with just the core mod and check `logs/latest.log` and
`crash-reports/`. Include the client, NeoForge, Java, mod and server versions in your
[bug report](https://github.com/fadeway37/ViaNeoForgePlus/issues). Remove private information from logs and never
attach account files.

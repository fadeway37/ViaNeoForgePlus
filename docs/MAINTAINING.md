# Maintaining ViaNeoForgePlus

## Update dependencies

Start from the [exact ViaFabricPlus release](UPSTREAM_REFS.md) on the matching `ver/<minecraft-version>` branch.
Use the [upstream update guide](https://github.com/ViaVersion/ViaFabricPlus/blob/5.1.4/docs/MAINTAINING.md)
for game changes. The NeoForge port uses these build files:

- [gradle.properties](../gradle.properties): set `project_version`, `minecraft_version`, `neoforge_version` and
  `project_jvm_version`. The [mod metadata](../src/main/resources/META-INF/neoforge.mods.toml) requires the exact
  Minecraft version. Check its Java and loader requirements when changing the toolchain.
- [build.gradle.kts](../build.gradle.kts): update ModDevGradle and the embedded Via libraries. Keep the public
  API in the main source set. Merge libraries targeted by Mixins into the mod output so NeoForge can transform
  them. Leave Minecraft-provided libraries external and preserve service descriptors and license notices.
- Update the [CI JDK](../.github/workflows/build.yml) and [standalone launcher](../scripts/launch-standalone-test.ps1)
  when their versions, manifest paths or JAR names change.

## Port a Minecraft version

1. Set `ProtocolTranslationImpl.NATIVE_VERSION` and update the packet types in `ViaFabricPlusProtocol`.
   Add the release date and a distinct vanilla icon to [version-metadata.json](../src/main/resources/assets/viafabricplus/data/version-metadata.json).
2. Run `./gradlew createMinecraftArtifacts`. Compare the old and new game code, then check NeoForge's patched
   method signatures and call sites. Review movement, fluids, interactions, inventory, rendering and packets.
   Keep [protocol fixes](../CONTRIBUTING.md#adding-protocol-fixes) in `features/` and `injection/mixin/features/`.
3. Check [Mixin registration](../src/main/resources/viafabricplus.mixins.json) and
   [access transformers](../src/main/resources/META-INF/accesstransformer.cfg). Verify injection targets and
   ordinals against the NeoForge client, especially where NeoForge adds event hooks.
4. Review `versioned-registries.json`, `resource-pack-headers.json` and `entity-dimensions.json` in the
   [data directory](../src/main/resources/assets/viafabricplus/data). Check entity dimensions manually.

## NeoForge lifecycle

[Entrypoints](../src/main/java/com/viaversion/vianeoforgeplus/Entrypoints.java) discovers all providers at the
start of `Main.main`. Keep the core first: it installs the API and invokes settings callbacks during its own
`onPreLoading()`. Addons must be discoverable before those callbacks run.

Run registry-dependent features after registry freeze. Start protocol loading there and wait for it before
finishing game initialization. Keep client ticks, particles, payload registration and the mod configuration
screen on NeoForge's hooks. Check for a live level and connection before accessing them.

## Build and checks

Run from the repository root with the wrapper. On Windows use `.\gradlew.bat` instead of `./gradlew`.

~~~sh
./gradlew build
./gradlew -Pupdating_minecraft=true test --tests '*OrientationTest'
~~~

`build` runs [verifyDistribution](../gradle/verify-distribution.gradle.kts) through `check`. It checks metadata,
Mixin classes, duplicate entries, the public API and dependency isolation. JUnit is disabled by default.

The unfiltered `-Pupdating_minecraft=true test` also runs `UpdateTaskTest`, which writes registry and resource
pack data. Its bootstrap requires NeoForge to initialize `FMLPaths.CONFIGDIR`. If plain JUnit fails at bootstrap,
review the data manually before releasing.

## Runtime release checks

1. Run `./gradlew runClient` for development. Check the mod configuration screen, search, favorites after a
   restart, per-server overrides and reset.
2. Install the built JAR in a clean instance of the matching official NeoForge client. Join an older Java server.
   Check rendering, movement and inventory, then confirm block placement and breaking on the server. Some Mixins
   load only when entering a world.
3. For an addon release, build the matching core with `./gradlew build publishToMavenLocal`. Check the addon's
   Minecraft version and core dependency, then build it in its own repository. Keep ViaBedrock and WebRTC in the
   addon and avoid split packages. Test both JARs together in a second instance, including provider discovery,
   protocol registration and resource loading.
4. Record the exact versions, artifact checksums, tested scenarios and gaps. Verify authenticated servers,
   Bedrock gameplay and Realms separately. Keep accounts and private logs out of Git.

On Windows, [launch-standalone-test.ps1](../scripts/launch-standalone-test.ps1) uses 64-bit PowerShell 7, Java 25
and an existing official NeoForge installation. Set `JAVA_HOME` or pass `-JavaHome`. Point `-InstalledClient` to the
installation root containing `versions/`. The script uses an offline identity and accepts only loopback servers:

~~~powershell
.\scripts\launch-standalone-test.ps1 -InstalledClient 'C:\MinecraftTest' -Profile core -Server '127.0.0.1:25565'
~~~

Omit `-Server` to start at the menu. Use `-Profile bedrock -BedrockJar <path>` only with a matching addon.
The launcher copies JARs into `instances/<profile>/mods/` and leaves existing mods in place.

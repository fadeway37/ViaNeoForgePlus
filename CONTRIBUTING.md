# Contributing to ViaNeoForgePlus

## Setting up a workspace

Use **JDK 25** and the checked-in Gradle wrapper. [gradle.properties](gradle.properties) pins the JDK,
Minecraft and NeoForge versions for each branch. On Windows, replace `./gradlew` with `.\gradlew.bat`.

~~~sh
git clone --branch ver/26.3 https://github.com/fadeway37/ViaNeoForgePlus.git
cd ViaNeoForgePlus
./gradlew createMinecraftArtifacts
~~~

Import the project as a Gradle project in your IDE and select the same JDK for Gradle.

- `./gradlew runClient` starts the NeoForge development client.
- `./gradlew build` builds and verifies the mod. Install `build/libs/ViaNeoForgePlus-5.1.4.jar` to test the packaged mod.
- `./gradlew publishToMavenLocal` makes the core available to [local integrations](docs/DEVELOPER_API.md).

For the optional tests and production client checks, see [Maintaining ViaNeoForgePlus](docs/MAINTAINING.md#build-and-checks).

## Updating translation files

Contribute shared translations through [ViaFabricPlus on Crowdin](https://crowdin.com/project/viafabricplus).
Keep the `viafabricplus` translation keys in the NeoForge port.

## Adding a new feature or fixing a bug

1. Branch from the active `ver/<minecraft-version>` branch and target that branch in your pull request.
2. Follow the existing code style and [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).
   For public API changes, preserve compatibility where possible and update the Javadocs and [API guide](docs/DEVELOPER_API.md).
3. Run the build and test the affected scenario. Include reproduction steps, the client and server versions,
   and the expected and observed behavior in your pull request.

## Adding protocol fixes

Show how the original game handled the interaction, preferably with a source diff. Check whether ViaVersion already
handles the protocol difference. Keep client fixes focused on historical gameplay, rendering or network behavior.
Test both the affected version and a version outside the fix's range.

## Maintaining the mod

See the [update and release instructions](docs/MAINTAINING.md) for upstream merges and NeoForge checks.

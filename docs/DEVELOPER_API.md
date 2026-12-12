# Developer API

## Adding as a dependency

Use a NeoForge ModDevGradle project with the Minecraft, NeoForge and JDK versions in
[gradle.properties](../gradle.properties). Run `./gradlew publishToMavenLocal` in the ViaNeoForgePlus checkout
(`.\gradlew.bat publishToMavenLocal` on Windows). The core artifact includes the public API and protocol libraries.

Use the version you published locally in your mod's build:

### Kotlin (Gradle)

~~~kotlin
repositories { mavenLocal() }

dependencies {
    implementation("com.viaversion:vianeoforgeplus:5.1.4") { isTransitive = false }
}
~~~

### Groovy (Gradle)

~~~groovy
repositories { mavenLocal() }

dependencies {
    implementation('com.viaversion:vianeoforgeplus:5.1.4') { transitive = false }
}
~~~

If your mod requires ViaNeoForgePlus, declare `vianeoforgeplus` as a required client dependency in
`META-INF/neoforge.mods.toml`. Players install the core alongside your mod. Do not bundle it inside your JAR.

## Using the API

The NeoForge mod ID is `vianeoforgeplus`, but the public Java packages still use `com.viaversion.viafabricplus`.
Use `ViaFabricPlus.api()`. The old `ViaFabricPlus.getImpl()` and `ViaFabricPlusBase` have been removed.

[ViaFabricPlusAPI](../vianeoforgeplus-api/src/main/java/com/viaversion/viafabricplus/api/ViaFabricPlusAPI.java)
exposes mod metadata, `apiVersion()` and these interfaces:

| Accessor | Use |
| --- | --- |
| `protocolTranslation()` | Read global and connection targets, access the ViaVersion connection or listen for changes. |
| `conversions()` | Convert items between Minecraft and ViaVersion or create dummy connections. |
| `limitations()` | Check whether an item, enchantment, effect or banner pattern exists in a version. |
| `screens()` | Open the mod's screens. |
| `settings()` | Access built-in settings and register groups. |

Read `api.targetVersion()` after connecting to get the resolved target for **Auto Detect**.
`api.userConnection()` can return `null` while disconnected.

## Entrypoint

Keep your normal NeoForge `@Mod` class. For early callbacks, implement
[ViaFabricPlusEntrypoint](../vianeoforgeplus-api/src/main/java/com/viaversion/viafabricplus/api/entrypoint/ViaFabricPlusEntrypoint.java)
in a public class with a public no-argument constructor. ViaNeoForgePlus discovers and instantiates it through
`ServiceLoader`. All callbacks are optional.

~~~java
package com.example;

import com.viaversion.viafabricplus.ViaFabricPlus;
import com.viaversion.viafabricplus.api.ViaFabricPlusAPI;
import com.viaversion.viafabricplus.api.entrypoint.ViaFabricPlusEntrypoint;
import com.viaversion.viafabricplus.api.settings.base.SettingGroup;
import com.viaversion.viafabricplus.api.settings.base.VersionedBooleanSetting;

import static com.viaversion.viaversion.api.protocol.version.ProtocolVersion.v1_12_2;
import static com.viaversion.viaversion.api.protocol.version.ProtocolVersionRange.andOlder;

public final class ExampleEntrypoint implements ViaFabricPlusEntrypoint {
    private VersionedBooleanSetting legacyOnly;

    @Override
    public void onPreSettingsLoading() {
        SettingGroup group = ViaFabricPlus.api().settings().register("example");
        legacyOnly = group.registerVersionedBoolean("legacy_only", andOlder(v1_12_2), false);
    }

    @Override
    public void onPostGameLoading() {
        ViaFabricPlusAPI api = ViaFabricPlus.api();
        api.addChangeProtocolVersionListener((previous, current) -> {
            if (legacyOnly.isActive(current)) {
                api.logger().info("Legacy mode enabled for {}", current.getName());
            }
        });
    }
}
~~~

Create `src/main/resources/META-INF/services/com.viaversion.viafabricplus.api.entrypoint.ViaFabricPlusEntrypoint`
with this line:

~~~text
com.example.ExampleEntrypoint
~~~

Use `onPostGameLoading()` for client UI setup. `onPostProtocolTranslationLoading()` runs on a worker thread.
By `onPostRegistryLoading()` the registries are frozen. Register game content on the NeoForge mod bus instead.

## Custom settings

Register groups in `onPreSettingsLoading()`, before the core reads saved values. Pass a unique group ID such as
`example`. The core builds the translation keys from that ID. Add the following to your mod's `en_us.json`:

~~~json
{
  "example_settings.viafabricplus": "Example",
  "example_settings.viafabricplus.legacy_only": "Legacy mode"
}
~~~

`legacyOnly.value()` reads the saved toggle. `legacyOnly.isActive()` also checks the current protocol range. In this
example the setting only takes effect when enabled on 1.12.2 or older.

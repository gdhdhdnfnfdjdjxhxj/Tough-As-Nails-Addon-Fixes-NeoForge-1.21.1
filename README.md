# Tough As Nails Addon & Fixes — NeoForge 1.21.1

This folder is the NeoForge 1.21.1 port of the addon. The separate `fabric` folder is not used by this build.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Tough As Nails 10.1.0.13 for NeoForge 1.21.1
- GlitchCore 2.1.0.0 or newer for NeoForge 1.21.1
- Java 21

## Ported behavior

- Netherite (tier 5) canteens are made fire resistant in `EmptyCanteenItem`'s constructor.
- Filled canteens are purified by finding the exact ticking stack in the player's inventory instead of writing to a slot index.
- The client thermometer property caches its result per entity, position and game tick to avoid recalculating it on every model query.
- The existing data tags and optional Terralith/Incendium/Nullscape biome entries are retained.

## Port-specific notes

- The NeoForge mod ID is `tan_addon`; NeoForge does not allow the hyphen used by the Fabric ID `tan-addon`.
- Metadata lives in `src/main/resources/META-INF/neoforge.mods.toml`.
- The temperature cache targets TAN 1.21.1's anonymous thermometer property (`toughasnails.init.ModClient$1`), because `TemperatureProperty` only exists in newer TAN versions.

## Local development

From this directory:

```bat
gradlew.bat runClient
```

To build the mod JAR:

```bat
gradlew.bat build
```

> Gradle 9 removed the `-b` / `--build-file` option. Run the wrapper from this
> `forge` directory (or pass `-p forge` from the repository root) instead of
> using `gradlew -b forge/build.gradle build`. Using `-b` produces
> `Unknown command-line option '-b'.` before the build starts.

## Maven network workaround

`maven.neoforged.net` can fail with connection timeouts because of polluted DNS or
network filtering. The build therefore redirects ModDevGradle's NeoForged Maven
repositories (`/releases` and `/mojang-meta`) to the equivalent Forge CDN mirror,
`https://neoforged.forgecdn.net`. To use the official host instead, change
`neoforged_mirror_url` in `gradle.properties` to `https://maven.neoforged.net`.

If `createMinecraftArtifacts` reports a `Configuration cache state could not be
cached` error, look at the nested `Could not resolve` section first: the cache error
is usually a consequence of the failed dependency download.

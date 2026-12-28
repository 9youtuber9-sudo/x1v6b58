# Minecraft Java version profiles

This repository publishes four launcher-ready **version descriptors**:

| Minecraft | Profile | Descriptor |
|---|---|---|
| 26.4.1 | Vanilla | [26.4.1/vanilla.json](versions/26.4.1/vanilla.json) |
| 26.4.1 | Fabric | [26.4.1/fabric.json](versions/26.4.1/fabric.json) |
| 26.3 | Vanilla | [26.3/vanilla.json](versions/26.3/vanilla.json) |
| 26.3 | Fabric | [26.3/fabric.json](versions/26.3/fabric.json) |

## Download behavior

- Vanilla client files are resolved from Mojang's official version manifest:
  https://piston-meta.mojang.com/mc/game/version_manifest_v2.json
- Fabric profiles are resolved from Fabric's official Metadata API:
  https://meta.fabricmc.net/
- For Fabric, select the newest stable loader returned for the requested Minecraft version, then request its launcher profile JSON.
- The Minecraft client JAR, libraries, and assets are downloaded by the launcher from their official providers. They are not mirrored in this repository.

## Java runtime

Minecraft 26.4.1 and 26.3 require Java 25. A launcher should verify the runtime before starting either profile.

## Important

This repository contains metadata and profile descriptors, not redistributed Minecraft game binaries. A valid Minecraft account and the official game files are still required. Use the official Minecraft Launcher or a launcher that complies with Mojang's terms.

# Anonymouzz — Fabric 1.21.11 build workspace

This repository is prepared to compile a Fabric mod for **Minecraft 1.21.11** with **Java 21** and **Yarn mappings**.

## Where to upload the source

Put Java source files in:

`src/main/java/`

Preserve the package folder structure. For example, a file declaring `package com.example.mod;` belongs at:

`src/main/java/com/example/mod/YourClass.java`

Put mod resources in `src/main/resources/` (for example `fabric.mod.json`, mixin configuration JSON files, textures, models, and language files). If you have a complete existing Fabric source project, include its relevant resource files too.

**Do not upload a prebuilt JAR in place of the source.** Upload the extracted source files so the build can compile them.

## Automatic JAR build

Every push starts the GitHub Actions build. You can also start it manually from the **Actions** tab using **Build Anonymouzz JAR → Run workflow**.

A successful build uploads the remapped mod JAR as an Actions artifact named `anonymouzz-fabric-1.21.11`. The Gradle output is written to `build/libs/`.

## Build configuration

- Minecraft: 1.21.11
- Java: 21
- Fabric Loader: 0.20.1
- Fabric API: 0.141.7+1.21.11
- Yarn mappings: 1.21.11+build.6
- Fabric Loom: 1.20-SNAPSHOT
- Gradle: 9.9.4

The starter `fabric.mod.json` is only a placeholder. Once the actual source is uploaded, check its initializer, mixins, dependencies, and metadata and update that file before producing the final playable JAR.

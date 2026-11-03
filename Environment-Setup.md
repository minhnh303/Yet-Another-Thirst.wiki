# Environment Setup

Guidance for compiling Yet-Another-Thirst or integrating it into your developer environment.

## Project Architecture

Yet-Another-Thirst is a multi-loader project targeting **Forge**, **NeoForge**, and **Fabric** on **Minecraft 1.20.1 (Java 17)** and **Minecraft 1.21 / 1.21.1 (Java 21)**.

```
Yet-Another-Thirst/
├── common/    # Loader-agnostic game logic, events, mixins, registries, API
├── forge/     # Forge entry point, capabilities, and platform service implementation
├── neoforge/  # NeoForge entry point, attachments, and platform service implementation
├── fabric/    # Fabric entry point, fluid storage, screens, and platform service implementation
└── buildSrc/  # Shared Gradle convention plugin (multiloader-common.gradle)
```

Platform abstraction utilizes Java `ServiceLoader`: `common` defines `IPlatformHelper` in `platform/services/`, resolved through `Services.PLATFORM`.

---

## Compiling Yet-Another-Thirst

### Requirements
- **JDK 17** (for 1.20.1 branches) or **JDK 21** (for 1.21 branches)
- Active internet connection for Gradle dependencies and Minecraft assets

### Gradle Build Commands

```bash
# Build all subprojects (generates jars for all supported loaders)
./gradlew build

# Build a specific loader jar
./gradlew :forge:build
./gradlew :neoforge:build
./gradlew :fabric:build

# Clean build artifacts
./gradlew clean
```

### Running Test Clients Locally

```bash
# Run client environment
./gradlew :forge:runClient
./gradlew :neoforge:runClient
./gradlew :fabric:runClient

# Run dedicated test server
./gradlew :forge:runServer
./gradlew :neoforge:runServer
./gradlew :fabric:runServer
```

---

## CurseMaven Integration

To add Yet-Another-Thirst as a dependency in your mod:

### 1. Declare the Repository

```groovy
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```

### 2. Declare the Dependency

```groovy
dependencies {
    // Replace FILE_ID with the target CurseForge build file ID
    implementation fg.deobf("curse.maven:yet-another-thirst-679270:FILE_ID")
}
```

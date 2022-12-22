Godle works well with custom engine modules, as you no longer need to care about the related download.

# Supported binaries
## Official

```kotlin
configure<GodleExtension> {
    version = godot("<Godot version, defaults to 3.5.1>")
    asGodot("<Godot version, defaults to 3.5.1>")
}
```

## Mono

```kotlin
configure<GodleExtension> {
    version = mono("<version>")
    asMono("<version>")
}
```

## Godot 4 beta

This will configure Godot 4.0-beta<beta version>! You only need the beta number, not the full version number (eg "9", and "9" alone!).

```kotlin
configure<GodleExtension> {
    version = godot4Beta("<beta version>")
    asMono("<beta version>")
}
```
## Godot 3 kotlin/jvm

Downloads the binaries for the Kotlin/JVM module.

Versions can be found at https://github.com/utopia-rise/godot-kotlin-jvm/releases.

By default it will detect the JVM currently used by gradle, and set the `JAVA_HOME` for godot to that path.

```kotlin
configure<GodleExtension> {
    version = `kotlin-jvm`("<full version>")
    //disabled jvm detection
    version = kotlinJvm("<full version>",false)
    `asKotlin-jvm`("<full version>")
}
```

# Custom builds

Godle supports custom builds, by allowing you to create your own version configuration.

The `io.github.frontrider.godle.dsl.versioning.GodotVersion` class is the one that stores the version information.
It is currently only available for linux, windows and mac as realistically those are the platforms where Gradle can run.

`os` and `bit` are from the `io.github.frontrider.godle` package, they store the current os and the current platform. Those 2 are also set by default so don't set them unless you want to force a different setting.

```kotlin
//For the official build.
GodotVersion(
    os = os,
    bit = bit,
    version = "3.5.1",
    cacheName = "v%version%-%bit%",
    linuxDownloadURL = "https://downloads.tuxfamily.org/godotengine/%version%/Godot_v%version%-stable_x11.%bit%.zip",
    windowsDownloadURL = "https://downloads.tuxfamily.org/godotengine/%version%/Godot_v%version%-stable_win%bit%.exe.zip",
    macDownloadURL = "https://downloads.tuxfamily.org/godotengine/%version%/Godot_v%version%-stable_osx.universal.zip",
    linuxBinary = "Godot_v%version%-stable_x11.%bit%",
    windowsBinary = "Godot_v%version%-stable_win%bit%.exe",
    macBinary = "Godot_v%version%-stable_osx.universal", 
    majorVersion = MajorVersion.Godot3,

    //you can also configure the default download and exec tasks from the version configuration. 
    downloadTask = {},
    execTask = {},
)
```

The `execTask` helper is internally used by the kotlin/jvm version configuration to set the java home.

`majorVersion` is included to bridge the API differences between major releases, while still allowing for "arbitrary" versions to be set in the `version` field. It toggles tooling support, like api generation. 



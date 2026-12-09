# Pyric Kotlin & Android Maven Repository

Read-only public Maven repository for the Pyric Kotlin and Android clients, mirrored automatically from [davideast/pyric](https://github.com/davideast/pyric).

Do not open issues or pull requests here. Report issues and contribute in [https://github.com/davideast/pyric](https://github.com/davideast/pyric).

## Gradle Setup

```kotlin
repositories {
    maven { url = uri("https://davideast.github.io/pyric-kt/maven") }
    google()
    mavenCentral()
}
```

Artifacts are published on the `maven` branch and served via GitHub Pages (zero authentication required):

- `dev.pyric:pyric-android:<version>` — Android AAR compiled against `play-services-tasks` (JVM 17, Kotlin 2.0 metadata)
- `dev.pyric:pyric-debug-compose:<version>` — AndroidX Jetpack Compose debug sheet & local sign-in picker AAR
- `dev.pyric:pyric-kt:<version>` — Pure-JVM client JAR for JVM unit tests

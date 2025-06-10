## Nitrogen


Nitrogen is a simple mod made by Nitron, for Nitron's mods but available to the public!

---
> Please do not request anything for this mod, I will add things whenever I feel like it needs it.


### Getting Started
Before making anything with Nitrogen, you need to add it to your project first!

<details open>
<summary> build.gradle </summary>

Add these into your `build.gradle`. Your project wont work without it.

```
repositories {
  maven {
    name = "Modrinth"
    url = "https://api.modrinth.com/maven"
  }
}

// Add Nitrogen as a dependency in your environment
dependencies {
  modImplementation("maven.modrinth:nitrogen_rbn:${project.nitrogen_version}")
}
```

Don't forget to add `nitrogen_version:LATEST_VERSION` into your `gradle.properties` too! Otherwise it also won't work!

</details>
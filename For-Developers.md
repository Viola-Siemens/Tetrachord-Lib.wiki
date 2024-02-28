# Quick Start
To begin with, add tetrachord lib to dependencies in `build.gradle`. You can use cursemaven, modrinth maven or github packages.

## Examples:
**CurseMaven**:

```
repositories {
//...
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
//...
}
```

```
dependencies {
//...
    implementation fg.deobf("curse.maven:tetrachordlib-980149:5139938")   //v1.18+1.0.0
//...
}
```

**Modrinth**:

```
repositories {
//...
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
//...
}
```

```
dependencies {
//...
    implementation fg.deobf("maven.modrinth:tetrachordlib:1.18+1.0.0")
//...
}
```

**GitHub Packages**:

```
repositories {
//...
    maven {
        name = "Github Packages"
        url = uri("https://maven.pkg.github.com/Viola-Siemens/Tetrachord-Lib")
        credentials {
            username System.getenv("GITHUB_USERNAME")
            password System.getenv("GITHUB_TOKEN")
        }
    }
//...
}
```

```
dependencies {
//...
    implementation fg.deobf("com.hexagram2021.tetrachordlib:tetrachordlib:1.18+1.0.1")
//...
}
```

# Use a data structure in your mod

This page is unfinished yet :(
# Set Up & Getting Started

## What is This?

This is the common codebase for [FRC team 862's](http://lightningrobotics.com/wordpress/) robots.

Javadocs for this project can be found [here](https://frc-862.github.io/lightning/).

## Installation & Dependencies

To use this project in a WPILib command-based robot project, walk through the following steps.

1. Make sure the project has all the necessary files in `vendordeps/` as seen [here](https://github.com/frc-862/lightning/tree/master/vendordeps).

2. You must also set up the following dependency repository in your `build.gradle`.

```groovy
repositories {
    maven {
        name = "GitHubPackages"
        url = "https://maven.pkg.github.com/frc-862/lightning"
        credentials {
            username = project.findProperty("gpr.user")
            password = project.findProperty("gpr.key")
        }
    }
}
```

3. You should set your `~/.gradle/gradle.properties` (Unix) or `%HOMEPATH%\.gradle\gradle.properties` (Windows) file to contain your username as well as a GitHub Personal Access Token.\
See [this](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) article for creating a PAT.

```groovy
gpr.user=<your-username>
gpr.key=<your-personal-access-token>
```

Note that you do not need to be a member of the [@frc-862](https://github.com/frc-862) organization to have access to this project.

4. Add the library as a dependency as shown below

```groovy
dependencies {
    implementation 'com.lightningrobotics:common:<version>'
}
```

The latest version of this repository (for `<version>` above) is [![Latest Version](https://img.shields.io/github/release/frc-862/lightning.svg?label=version&color=blue)](https://github.com/frc-862/lightning/packages/1123041).
# Maven Repository

CodeMC hosts a public Maven repository at [repo.codemc.io](https://repo.codemc.io), powered by
[Reposilite](https://reposilite.com). Every project gets its own repository,
`https://repo.codemc.io/repository/{username}/`, which its Jenkins jobs deploy to, so that others can
use the project in their own builds.

## Using artifacts

Anyone can download artifacts, no account needed. The `maven-public` repository includes the
artifacts of every project:

/// tab | :simple-apachemaven: pom.xml
```xml { title="pom.xml" }
<repositories>
    <repository>
        <id>codemc</id>
        <url>https://repo.codemc.io/repository/maven-public/</url>
    </repository>
</repositories>
```
///

/// tab | :simple-kotlin: build.gradle.kts
```kotlin { title="build.gradle.kts" }
repositories {
    maven("https://repo.codemc.io/repository/maven-public/")
}
```
///

Spigot/NMS artifacts are in a repository of their own: see
[Using the NMS repository](../../faq/using-nms-repository.md).

## Deploying

Read [Deploy to the repository](deploy.md) to set up automatic deploys from your Jenkins jobs.

/// note | Moved from Nexus
The repository moved from Nexus to Reposilite in December 2026. Every
`https://repo.codemc.io/repository/...` URL keeps working, for downloads and deploys, and the
Jenkins credential is still called `nexus-repository`.
///

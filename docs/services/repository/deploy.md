# Deploy to the repository
When joining the CodeMC Project, your project gets its own repository on our [Maven repository](index.md), and your Jenkins folder gets a credential to deploy to it. The repository allows you to distribute your project for others to integrate into their own projects as a library, using their build management tools.

We will explain how you can set up automatic deployments to the repository within this page.

/// warning | Important!
Remember to follow our [Usage Guidelines](../../usage-guidelines.md) on how to use our services to not be punished.
///

## Prerequisites
Before you can deploy your project to the repository, you will first need to do some preparations to ensure that everything will work as expected.

### Login
You first need to login to your CodeMC Account and head towards the project you own that should have automatic deployments set up.

### Configure Project
How you configure your project is slightly different depending on the build manager you use.

/// tab | :simple-gradle: Gradle (Freestyle Project)
1.  Press the :jenkins-settings: **Configure** button on the left-hand side.
2.  Scroll to the :jenkins-environment: **Environment** Section and press **Use secret text(s) or file(s)**.
3.  In the appearing sub-menu, press **Add** and select **Username and password (separated)**
4.  For the **Username Variable** and **Password Variable** text boxes, set a fitting name to use.
    
    //// warning | Important
    These text boxes are NOT for your actual username and password. They are used to set the Environment Variable names that jenkins should use to get the respective values.
    ////
    
5.  Set **Credentials** to **nexus-repository** if it isn't selected already. (The credential kept its name from our previous Nexus repository.)
6.  Move to the :jenkins-settings: **Build** Section.
    - Should you not have any Build settings yet, follow these steps:
        - Press **Add build step** and select **Invoke Gradle script**.
        - Press **Use Gradle Wrapper** and make sure that **Make gradlew executable** is checked.
        - Set `clean publish` as the value for the **Tasks** field. You may add additional tasks if needed.
    - Should you already have Build settings, update them to execute the `publish` task.
7. Save your changes.
///

/// tab | :simple-apachemaven: Maven
Unlike Gradle, Maven needs no particular preparation: Jenkins automatically injects the username and password for your repository from its global Maven settings.

Should you not have a Build task yet in your :jenkins-settings: **Build** section, follow these steps:

1. Change **Maven Version** to that of your project's and set **Root POM** to the path to your main `pom.xml` file (Usually just `pom.xml`).
2. In the **Goals and options** field, put `clean install deploy`. You may add additional tasks if needed.
3. Save your project.

In case you already have a Build task, make sure that **Goals and options** includes `deploy`.
///

## Configure your Build files
Once your Jenkins Project is ready, update your `pom.xml`, `build.gradle` or `build.gradle.kts`, depending on the tool used.

/// warning | Deprecated: shared repositories
The shared repositories `maven-releases` and `maven-snapshots` (server ids `codemc-releases` and `codemc-snapshots`) are deprecated: projects should deploy only to their own repository, `https://repo.codemc.io/repository/{username}/`, as shown below.

Deployments to the shared repositories are redirected to the personal repository that owns the package's group id, so existing builds keep working. Deploying a new group id to the shared repositories is no longer supported: use your own repository.
///

/// tab | :simple-apachemaven: pom.xml
Add or update the following section to your `pom.xml` file:
```xml { .annotate title="pom.xml" }
<distributionManagement>
    <repository>
        <id>{username}</id> <!-- (1) -->
        <url>https://repo.codemc.io/repository/{username}/</url> <!-- (2) -->
    </repository>
</distributionManagement>
```

1. Replace `{username}` with your **lowercased** GitHub Username used to login to CodeMC.
2. Replace `{username}` with your **lowercased** GitHub Username used to login to CodeMC.
///

/// tab | :simple-gradle: build.gradle
[:octicons-file-code-16: Source](https://docs.gradle.org/current/userguide/publishing_maven.html#publishing_maven:complete_example){ target="_blank" rel="nofollow" }

//// info |
Press the :material-plus-circle: icon for extra info.
////

Add or update the following parts:
```groovy { .annotate title="build.gradle" }
plugins {
    // Other plugins
    id 'maven-publish'
}

// Other content (Group, version, ...)

publishing {
    publications {
        mavenJava(MavenPublication) {
            groupId = project.group
            artifactId = "projectname"
            version = project.version
            
            from components.java
        }
    }
    
    repositories {
        maven {
            url = "https://repo.codemc.io/repository/{username}/" // (1)
            
            // (2)
            def mavenUsername = System.getenv("GRADLE_PROJECT_MAVEN_USERNAME")
            def mavenPassword = System.getenv("GRADLE_PROJECT_MAVEN_PASSWORD")
            
            if (mavenUsername != null && mavenPassword != null) {
                credentials {
                    username = mavenUsername
                    password = mavenPassword
                }
            }
        }
    }
}
```

1. Replace `{username}` with your **lowercased** GitHub Username used to login to CodeMC.
2.  Replace `GRADLE_PROJECT_MAVEN_USERNAME` and `GRADLE_PROJECT_MAVEN_PASSWORD` with the variable names you have defined in the [Prerequisites](#prerequisites) section of this page.  
    Do **NOT** directly set the username and password here, as it would allow anyone to take and use it!
///

/// tab | :simple-kotlin: build.gradle.kts
//// info |
Press the :material-plus-circle: icon for extra info.
////

Add or update the following parts:
```kotlin { .annotate title="build.gradle.kts" }
plugins {
    // Other plugins
    `maven-publish`
}

publishing {
    publications {
        create<MavenPublication>("mavenJava") {
            groupId = project.group.toString()
            artifactId = "projectname"
            version = project.version.toString()

            from(components["java"])
        }
    }

    repositories {
        maven("https://repo.codemc.io/repository/{username}/") { // (1)
            // (2)
            val mavenUsername = System.getenv("GRADLE_PROJECT_MAVEN_USERNAME")
            val mavenPassword = System.getenv("GRADLE_PROJECT_MAVEN_PASSWORD")

            if (mavenUsername != null && mavenPassword != null) {
                credentials {
                    username = mavenUsername
                    password = mavenPassword
                }
            }
        }
    }
}
```

1. Replace `{username}` with your **lowercased** GitHub Username used to login to CodeMC.
2.  Replace `GRADLE_PROJECT_MAVEN_USERNAME` and `GRADLE_PROJECT_MAVEN_PASSWORD` with the variable names you have defined in the [Prerequisites](#prerequisites) section of this page.  
    Do **NOT** directly set the username and password here, as it would allow anyone to take and use it!
///

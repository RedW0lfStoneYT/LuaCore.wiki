# Adding the API to your plugin

To add the API to your plugin you must first add it into your 
Gradle or Maven project  
Be sure to shadow/shade the lib into your plugin.

![Latest version](https://repo.selenadevelopment.com/api/badge/latest/releases/dev/selena/lua/LuaCore?name=Latest+Version)

## Maven

```xml
<repository>
  <id>selena-repos-releases</id>
  <name>Selena Repositories</name>
  <url>https://repo.selenadevelopment.com/releases</url>
</repository>
``` 

```xml
<dependency>
  <groupId>dev.selena.lua</groupId>
  <artifactId>LuaCore</artifactId>
  <version>VERSION</version>
</dependency>
```

```xml
<build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.2.4</version>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
    </plugins>
 </build>
```

## Gradle groovy

```gradle
repositories {
// ...
   maven {
      name "selenaReposReleases"
      url "https://repo.selenadevelopment.com/releases"
   }
// ...
}
```

```gradle
dependencies {
// ...
   implementation "dev.selena.lua:LuaCore:VERSION"
// ...
}
```

```gradle
plugins {
    // ...
    id 'com.gradleup.shadow' version '9.0.0-beta4'
    // ...
}
// ...
apply plugin: 'java'
// ...
// Note, This is just the method that works for me
shadowJar {

    dependsOn(jar)
    archiveName = rootProject.name + ".jar"
    dependencies {
        include(dependency('dev.selena.lua:LuaCore'))
    }
    relocate 'dev.selena', 'NEW.LOCATION'

    zip64 true
    subprojects.each { subproject ->
        from subproject.sourceSets.main.output.classesDirs
        from subproject.sourceSets.main.output.resourcesDir
    }

    configurations = [project.configurations.getByName("runtimeClasspath")]
}
```

## Gradle kotlin

```gradle
repositories {
// ...
   maven {
      name = "selenaReposReleases"
      url = uri("https://repo.selenadevelopment.com/releases")
   }
// ...
}
```

```gradle
dependencies {
// ...
   implementation("dev.selena.lua:LuaCore:VERSION")
// ...
}
```

```gradle
// Note, This section is untested. I have not used kotlin for this 
plugins {
    // ...
    id("com.gradleup.shadow") version "9.0.0-beta4"
    // ...
}
// ...
apply(plugin = "java")
// ...
// Note, This is just the method that works for me
shadowJar {

    dependsOn(jar)
    archiveName = rootProject.name + ".jar"
    dependencies {
        include(dependency("dev.selena.lua:LuaCore"))
    }
    relocate "dev.selena", "NEW.LOCATION"

    zip64 true
    subprojects.each { subproject ->
        from subproject.sourceSets.main.output.classesDirs
        from subproject.sourceSets.main.output.resourcesDir
    }

    configurations = listOf(project.configurations.getByName("runtimeClasspath"))
}
```

## Note, at times there seems to be an issue with IridiumColorAPI and NBTApi (working on resolving this)  

for now you may need to add the following

```xml
<repository>
    <id>codemc-repo</id>
    <url>https://repo.codemc.io/repository/maven-public/</url>
    <layout>default</layout>
</repository>
<repository>
    <id>iridium</id>
    <url>https://nexus.iridiumdevelopment.net/repository/maven-releases/</url>
    <layout>default</layout>
</repository>
```

```gradle
maven {
    url "https://repo.codemc.io/repository/maven-public/"
}
maven {
    url "https://nexus.iridiumdevelopment.net/repository/maven-releases/"
}
```

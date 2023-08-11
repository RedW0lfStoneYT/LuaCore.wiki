# Adding the API to your plugin
To add the API to your plugin you must first add it into your 
Gradle or Maven project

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
  <version>1.0-SNAPSHOT</version>
</dependency>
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
   implementation "dev.selena.lua:LuaCore:1.0-SNAPSHOT"
// ...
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
   implementation("dev.selena.lua:LuaCore:1.0-SNAPSHOT")
// ...
}
```
Be sure to shadow/shade the API into your plugin
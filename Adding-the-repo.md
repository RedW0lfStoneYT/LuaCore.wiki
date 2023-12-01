# Adding the API to your plugin
To add the API to your plugin you must first add it into your 
Gradle or Maven project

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
Be sure to shadow/shade the API into your plugin
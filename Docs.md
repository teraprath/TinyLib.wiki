Welcome to the TinyLib wiki!

# Implementation

**Step 1:** Import using maven or gradle
<br>
You can see the latest version [here](https://github.com/teraprath/TinyLib/releases/latest).

## Using Maven

````xml

<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
````

````xml

<dependency>
    <groupId>com.github.teraprath</groupId>
    <artifactId>TinyLib</artifactId>
    <version>VERSION</version>
</dependency>
````

## Using Gradle

````groovy
repositories {
    maven { url 'https://jitpack.io' }
}
````
````
dependencies {
    implementation 'com.github.teraprath:TinyLib:VERSION'
}
````
# TinyConfig
# Multi Language
# MySQL

## Connect to database
## Tables
## Columns
## Insert
## Update
## Query

## Asynchronous Processing
To process tasks asynchronously, use the following method provided by the Bukkit library.

# Utils
## TinyItem
### TinySkull
## TinyText
### Hex Colors
### Placeholder

```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, task -> {
    // do stuff
});
```
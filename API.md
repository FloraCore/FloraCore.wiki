## 使用FloraCore API

要使用这个库，首先将FloraCore添加到你的Java构建路径。然后，像其他插件一样，将 FloraCore 作为依赖或软依赖添加到你的 plugin.yml 文件中。

````yml
depend: [ FloraCore ]
````
### 最新版本

[![JitPack](https://jitpack.io/v/FloraCore/FloraCore.svg)](https://jitpack.io/#FloraCore/FloraCore)

### 您也可以将FloraCore作为Maven的依赖项加入：

下面例举了一些常用的依赖项

````xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
  <!--根API-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>api</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--Bukkit API-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>bukkit-api</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--Bukkit Plugin-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>bukkit</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--Bungee API-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>bungee-api</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--Bungee Plugin-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>bungee</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--Common-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>common</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
````

### 或者使用gradle的maven依赖性：

下面例举了一些常用的依赖项

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    // 根API
    compileOnly 'com.github.floracore.floracore:api:LATEST-VERSION'
    // Bukkit API
    compileOnly 'com.github.floracore.floracore:bukkit-api:LATEST-VERSION'
    // Bukkit Plugin
    compileOnly 'com.github.floracore.floracore:bukkit:LATEST-VERSION'
    // Bungee API
    compileOnly 'com.github.floracore.floracore:bungee-api:LATEST-VERSION'
    // Bungee Plugin
    compileOnly 'com.github.floracore.floracore:bungee:LATEST-VERSION'
    // Common
    compileOnly 'com.github.floracore.floracore:common:LATEST-VERSION'
    ...
}
```
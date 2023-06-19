## 使用FloraCore API

要使用这个库，首先将FloraCore添加到你的Java构建路径。然后，像其他插件一样，将 FloraCore 作为依赖或软依赖添加到你的 plugin.yml 文件中。

````yml
depend: [ FloraCore ]
````
### 最新版本

[![JitPack](https://jitpack.io/v/FloraCore/FloraCore.svg)](https://jitpack.io/#FloraCore/FloraCore)

### 模块列表

- **api**: 根API
- **bukkit-api**: Bukkit API
- **bukkit**: Bukkit插件
- **bungee-api**: Bungee API
- **bungee**: Bungee插件
- **common-loader-utils**: 插件加载器
- **bukkit-loader**: Bukkit 插件编译器
- **bungee-loader**: Bungee 插件编译器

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
    <artifactId>MODULE</artifactId>
    <version>LATEST-VERSION</version>
    <scope>provided</scope>
  </dependency>
  <!--其它模块-->
  <dependency>
    <groupId>com.github.floracore.floracore</groupId>
    <artifactId>MODULE</artifactId>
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
    // 其它模块
    compileOnly 'com.github.floracore.floracore:MODULE:LATEST-VERSION'
    ...
}
```

### 注意

我们只保证API相关模块注释的完整性，其余注释的完整性我们不予保证。还请自行理解。
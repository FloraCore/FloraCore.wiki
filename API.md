## 使用FloraCore API

要使用这个库，首先将FloraCore添加到你的Java构建路径。然后，像其他插件一样，将 FloraCore 作为依赖或软依赖添加到你的 plugin.yml 文件中。

````yml
depend: [ FloraCore ]
````
### 最新版本

[![JitPack](https://jitpack.io/v/FloraCore/FloraCore.svg)](https://jitpack.io/#FloraCore/FloraCore)

### 您也可以将FloraCore作为Maven的依赖项加入：

````xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependencies>
    compileOnly 'com.comphenix.protocol:ProtocolLib:5.0.0'
</dependencies>
````

### 或者使用gradle的maven依赖性：

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    ...
}
```
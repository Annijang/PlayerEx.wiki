玩家属性（PlayerEx）模组是一款建立在Fabric中的我的世界模组，它为我的世界添加了RPG风格的属性，可以从[Curseforge](https://www.curseforge.com/minecraft/mc-mods/playerex)和[Modrinth](https://modrinth.com/mod/playerex)网站上下载。

# 欢迎

本Wiki包含以下内容：

* 将本模组的内容添加到自己的项目中。
* 在计分板里使用本模组的接口。
* TextPlaceholderAPI和占位符。
* 常见问题、游戏示例、部分教程。
* API的内容和使用方式（由于我不会Java，所以本内容无效）

# 模组整合
玩家属性模组有一个[Curseforge](https://www.curseforge.com/minecraft/mc-mods/playerex)和[Modrinth](https://modrinth.com/mod/playerex)页面，如果想将本模组添加到自己的模组项目中，请在“build.gradle”文件中插入以下内容：

## Modrinth
````
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}
````
````
dependencies {
    modImplementation "maven.modrinth:playerex:<version>"
}
````
## Curseforge
````
repositories {
    maven {
        name = "Curseforge"
        url = "https://www.cursemaven.com"
    }
}
````
````
dependencies {
    modImplementation "curse.maven:playerex-409221:<fileId>"
}
````
**注意：本模组有多个依赖模组，所以必须使用`this.build.gradle`适用。**



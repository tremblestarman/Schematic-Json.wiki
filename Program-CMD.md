# CMD Version
## CMD格式
#### 基本格式：
`S2J.exe [schmaticPath] [modes]`  
> 其中多个mode间用空格分隔.
#### ep：
`C:\S2J.exe C:\floating-island.schematic smooth version=1.8 filter_blocks=35_1,40_0 filter_models=Connector`
> "C:\S2J.exe" ：程序路径  
  "C:\floating-island.schematic schematic" ：文件路径  
  "smooth...Connector" ：输出模式  
***
## 模式列表
### smooth - 平滑材质
* 功能

> 固定模型的uv，但使用透明材质的模型（例如玻璃）和colormap材质的模型（例如树叶）例外.  
可以在一定程度上降低输出的模型文件的大小.  

简单来讲，就是让一个模型的材质更加平滑，看下图：
<br><img src="https://public.lightpic.info/image/0EA1_5A3FBE820.jpg" width = "540" height = "300" alt="Smooth-Compare" />

> （可以看到左图的材质十分整齐舒服，而右图的材质很粗糙有质感）
* 详解

对于每个方块的材质，我们只需取一个像素点.
<br>在smooth模式下，所选取的像素点永远是固定的（uv[0,0]）.
<br>而非smooth模式中，所选取的像素点是随机的.
> 详见 - [技术 - 一个方块 - 材质](https://github.com/tremblestarman/Schematic-Json/wiki/Tech#%E6%9D%90%E8%B4%A8)
* 用途

> 对于像素画、logo等来说，smooth模式可以让模型更将规整.  
而对于建筑、地形等来说，非smooth模式可以让模型更真实.
***
### unlimit - 无限制
* 功能

> 即不限制模型大小。  
能够让小型的schematic文件（大小在32\*32\*32内的）转化的模型原汁原味，  
但对于超过这个大小的schematic文件，转化的模型容易产生错误，导入后可能造成游戏崩溃.

* 详情

跳过最终模型缩放的过程，不会对大小在32\*32\*32内的模型有任何影响，同时简化了序列化过程.
* 用途

视情况而定，不限制模型大小
> （但最终导入至Minecraft后，Minecraft仍会自动限制模型大小）
***
### version - 材质版本
* 功能

> 用于修复生成模型文件的材质在版本间的丢失或冲突.

* 详情

材质列表中收录了1.12及1.11的所有材质，但1.12的部分材质（例如床）和1.11冲突.
<br>指定一个游戏版本，以避免这些冲突.
* 用途

`version=x.x`
> 让模型适用于x.x版本.
<br>（由于目前材质列表的局限性，支持的材质版本为1.6-1.12）
***
### filter_blocks - 方块滤器
* 功能

> 过滤掉指定的方块，将它们从模型的待选方块列表中移除.

* 详情

即在待选方块列表中移除指定的方块.
* 用途

> 方块的格式为id_data。

`filter_blocks=1_0,2_0,5_3`
> 过滤掉石头、草方块和丛林木板.
<br>那么在生成的模型中将不会出现这三种方块.
***
### filter_models - 方块滤器
* 功能

> 过滤掉指定的方块模型，将它们从模型的待选方块模型列表中移除。

* 详情

即在待选方块模型列表中移除指定的方块模型。
* 用途

目前包括的方块模型有：
> `Layer - 层级方块。以高度划分，包括所有建筑方块，部分装饰性方块和部分技术性方块。`  
`Connector - 连接体。能够与相邻同种方块连接，包括栅栏、玻璃板、红石线。`  

`filter_models=Connector`
> 过滤掉连接体模型。
<br>那么在生成的模型中将不会出现栅栏、玻璃板、红石线这些拥有连接体模型的方块。
***
### biome - 生物群系
* 功能

> 设置生成模型的生物群系。主要用于定义colormap方块的材质。

* 原理

根据相关算法，让树叶、荷叶等colormap方块材质与其生物群系相关联。
* 用途

设置生物群系
> 详情 [Wiki - 生物群系](http://minecraft.gamepedia.com/Biome)<br>（列表来源于[此处](https://github.com/erich666/Mineways/blob/master/Win/biomes.cpp)）

`biome=Plains`
> 设置生物群系为平原。
<br>那么在生成模型中的树叶、荷叶的材质都为平原风格。（默认生物群系为Void-虚空）
***
### nopause - 直接退出
运行完成直接退出程序
***
## 下载地址
### [(所有版本) - S2J.exe](https://pan.baidu.com/s/1hrJkDNm)
***
# 技术
## Schematic
使用[fnbt](https://github.com/fragmer/fNbt)读取Schematic文件，并将所有方块信息写入一个三维列表中。
<br>要匹配一个方块的模型，我们只需要这个方块的类型，不需要额外的数据。
<br>所以我们只需要使用到方块的`id`和`data`这两个基本的方块信息。
> 详情 - [Wiki - Schematic文件格式](https://minecraft.gamepedia.com/Schematic_file_format)
***
# Json
[Model类](https://github.com/tremblestarman/Schematic-Json/blob/master/Model.cs)，用于定义一个方块的模型。
#### 相关属性
```c#
public class Model
{
    public string __comment;
    public Dictionary<string, string> textures;
    public Element[] elements;

    public class Element
    {
        public float[] from;
        public float[] to;
        public Dictionary<string, Face> faces;

        public class Face
        {
            public string texture;
            public float[] uv;
        }
    }
}
```
> 详情 - [Wiki - 模型](https://minecraft.gamepedia.com/Model)
### Json.NET
通过[Json.NET](https://www.newtonsoft.com/json)将Model类转为Json文件。
***
# 一个方块
方块是模型中的基本单位。
## 模型
尽管方块的材质不尽相同，但方块的模型却很有特点。
<br>依照方块的外观，可以分为：
* **Layer** - 层级方块，以高度划分，底部完整或近似完整，没有特殊行为的方块。例如：石头、箱子、半砖、荷叶...
* **Connector** - 连接体，能够和相邻同类方块连接的方块。例如：栅栏、玻璃板、红石线...
* **Column** - 柱体，以高度划分，底部不完整，没有特殊行为的方块。例如：南瓜梗、小麦、火把...
* **Board** - 板，以高度与朝向划分，竖立的且薄的，没有特殊行为的方块。例如：告示牌、旗帜、门...
* **Wall** - 墙贴，以高度与朝向划分，悬挂的且薄的，没有特殊行为的方块。例如：告示牌、旗帜、可可豆...

目前只制作了层级方块和连接体
### 层级方块
分为8个高度、10种类型：
* **Height=1** - 流体、羊毛、雪层；
* **Height=g** - 压力板、比较器、中继器、陷阱门、荷叶；
* **Height=2** - 流体、床、雪层；
* **Height=3** - 流体、雪层、阳光检测器；
* **Height=b** - 流体、半砖、附魔台、雪层；
* **Height=t** - 半砖；
* **Height=5** - 流体、雪层；
* **Height=6** - 流体、铁砧、雪层；
* **Height=7** - 流体、活塞臂、火、炼药锅、漏斗、雪层；
* **Height=8** - 几乎所有建筑方块、台阶。

`g` - Height=1（不完整）
<br>`b` - Height=4（底部）
<br>`t` - Height=4（顶部）
<br>`真实高度 = Height * 0.125`
### 连接体
分为3个高度、3种类型：
* **Height=1** - 玻璃板、铁栅栏；
* **Height=2** - 栅栏、石墙；
* **Height=3** - 铁轨、红石线。

<br>`真实高度 = Height * 0.5`

## 材质
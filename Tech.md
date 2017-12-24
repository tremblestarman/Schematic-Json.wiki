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

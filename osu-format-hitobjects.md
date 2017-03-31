# HitObjects Section
这个Section用来描述Osu四种模式的地图。

在这个Section中，会出现形如下表的信息：

    317,197,281,6,0,P|328:150|331:86,1,95,4|0,1:0|0:0,0:0:0:0:
    256,241,612,1,2,0:0:0:0:
    357,346,778,1,8,0:0:0:0:
    396,208,944,1,2,0:0:0:0:
    336,268,1109,1,8,0:0:0:0:
    195,197,1275,6,0,P|184:150|181:86,1,95,6|0,0:0|0:0,0:0:0:0:

格式非常乱（有多种分割符），但每种物件的统一格式如下：

    Position_X,Position_Y,StartTime,TypeAndComboOffset,SoundType,Extra

其中，TypeAndComboOffset是一个整型数值，并且：

```C#
TypeAndComboOffset=Type|((ComboOffset&7)<<4)
```

|项           |类型    |功能                                                                                                               |
|-------------|--------|-------------------------------------------------------------------------------------------------------------------|
| Position_X  | int    | 在std模式中表示物件的起始X位置                                                                                    |
| Position_Y  | int    | 在std模式中表示物件的起始Y位置                                                                                    |
| StartTime   | int    | 表示物件的起始时间，单位为毫秒（The time at which the object is to be hit.）                                      |
| Type        | enum   | 物件的类型（The type of this object.）                                                                            |
| ComboOffset | int    | 表示新Combo串中颜色的环移量（If this object has a New Combo marker, how many additional colours do we cycle by?） |
| SoundType   | int    | 物件声音（Hitsound data for this object.）                                                                        |
| Extra       | string | 额外信息                                                                                                          |

## Type Of A HitObject

其中，Type的类型HitObjectType是一个很奇怪的结构，它是一种带Layer概念的Enum。

```C#
public enum HitObjectType
{
    Normal = 1, // 粉饼
    Slider = 2, // 滑条
    NewCombo = 4, // “是否是新Combo开始”的Layer
    NormalNewCombo = 5,
    SliderNewCombo = 6,
    Spinner = 8, // 转盘
    ColourHax = 112, // 这以下是非std模式里的物件
    Hold = 128,
    ManiaLong = 128
};
```

要判断一个物件是否属于一种Type，需要判断是否有公共Layer（对，Osu就是用这么不靠谱的写法）：

```C#
class HitObject
{
    HitObjectType Type;
    public bool IsType(HitObjectType type)
    {
        return (Type & type) > 0;
    }
}
```

## Extra Data Of A HitObject

物件的额外信息（Extra字段）由它的类型决定。分以下类型讨论，注意类型的比较是基于上面给出的IsType函数进行的。

### IsType(Spinner)或IsType(Hold)

    Extra = EndTime,SampleSet:SampleSetAdditions:CustomSampleSet:SampleVolume:SampleFile

其中EndTime是转盘或Hold物件的结束时间。后面几个参数没有研究。

### IsType(Normal)

    Extra = SampleSet:SampleSetAdditions:CustomSampleSet:SampleVolume:SampleFile

或者Extra为空（早期Osu文件），但Extra字段前面那个逗号保留。

### IsType(Slider)

    Extra = SliderCurvePoints,SegmentCount,SpatialLength[,SoundTypeList,SampleSetList,SliderExtra,SampleSet:SampleSetAdditions:CustomSampleSet:SampleVolume:SampleFile]
    
|项                      |类型    |功能                                                             |
|------------------------|--------|-----------------------------------------------------------------|
| SliderCurvePoints      | string | Slider的曲线类型、关键点列表                                    |
| SegmentCount           | int    | 表示该Slider有几个来回段（没有Reverse Arrow时SegmentCount = 1） |
| SpatialLength          | int    | Slider每一段在画面上的长度                                      |
| \[*Others*\] | list  | 在Slider有额外声音时需要这些可选参数，不过它是否存在应该也和osu版本文件的新旧有关   |


注意，如果你需要计算Slider在时间上的长度的话，需要参考[这篇Wiki](osu-format-timingpoints)里的公式。

SliderCurvePoints的格式如下：

    CurveTypeSavable = CurveType|p1_X:p1_Y|p2_X:p2_Y|...|pN_X:pN_Y

其中CurveType是字符类型，有四种可能的取值（C、B、L、P），分别代表Catmull，Bezier，Linear，PerfectCurve。
后面的p1~pN为曲线的关键点。至于这些关键点和曲线绘制算法的用法，那就得慢慢研究了。

### Other Types

没有其他情况了。上面的几种情况已经涵盖了所有的HitObjectType。


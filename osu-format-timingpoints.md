# TimingPoints Section
这个Section规定了osu的节奏信息和滑条速度变化。这部分文件的存储格式比较玄学，如果有什么没有解释清楚的地方，可以查看osu源码（in C#）。

在这个Section中，会出现形如下表的信息：

    24317,952.380952380952,4,2,2,18,1,0
    24317,-66.6666666666667,4,2,2,18,0,8
    24793,975.609756097561,4,2,2,18,1,8
    25280,1000,4,2,2,18,1,0
    25280,-66.6666666666667,4,2,2,18,0,8
    26280,1008.40336134454,4,2,2,18,1,0

每一行表示一个TimingPoint，它由8个由逗号分隔的项组成，格式为：

    Offset,BeatLength,TimeSignature,SampleSet,CustomSamples,Volumn,TimingChange,EffectFlags

但是有的谱面（特别是很久以前的那种）可能会缺失这些项的一些后缀，但至少保留前两个项。比如，以下格式都是合法的TimingPoint：

    Offset,BeatLength
    Offset,BeatLength,TimeSignature,SampleSet,CustomSamples

| 项            | 类型 | 功能                                                            |
|---------------|------| ----------------------------------------------------------------|
|Offset         | double  | TimingPoint的位置，以毫秒为单位。                               |
| BeatLength    | double  | 当值大于0时，表示新的节拍长度。不然表示滑条的速度倍率的相反数。 |
| TimeSignature | int  | 1-9的整数值，缺省为4，表示节拍数（Metre Number）的变更          |
| SampleSet     | int  | 未研究                                                          |
| CustomSamples | int  | 未研究                                                          |
| Volumn        | int  | 未研究                                                          |
| TimingChange  | bool | 一般指BPM是否变更，~~由于BeatLength的存在似乎可以无视~~不可以无视，只有1的时候才算作节拍长度变更，详见[这](https://osu.ppy.sh/beatmapsets/3931#osu/22929)                    |
| EffectFlags    | enum  | 0: 无; 1: Kiai; 8: OmitFirstBarLine                                                          |

其中未研究的参数一般和声音或者画面效果有关有关。EffectFlags也是画面效果，Kiai是指osu! std中粉饼闪烁的那段高潮部分。

## Time Convertion

值得注意的是，Offset是以毫秒为单位的时间，并且在osu中以double来存储和读写，但现实中见到的一般是整数。
Osu源码中采用以下时间/速度换算方法：

```C#
    Position = BeatLength / 1000.0; // Position为两个Beat的间隔秒数
    BPM = BeatLength > 0 ? 60000 / BeatLength : 0;
```

## BeatLength Attribute And Slider Speeds

BeatLength属性的正、负取值意义不同。

* 当BeatLength > 0时，一般表明BPM发生变更，需要重新计算该点之后的BPM以及节拍位点，在Osu中它用变量currentBeatLength来表示，该变量初始化为第一个满足BeatLength > 0的TimingPoint的BeatLength值。
* 当BeatLength < 0时，表明滑条的速度发生变更。在Osu中它用变量double currentSliderSpeedPercent来表示，该变量初值为1。

```C#
    if(timingPoint.BeatLength < 0) 
    {
        currentSliderSpeedPercent = -timingPoint.BeatLength / 100.0;
    }
    else 
    {
        currentSliderSpeedPercent = 1.0;
        currentBeatLength = timingPoint.BeatLength;
    }
```

一个滑条的时间长度由滑条本身的SpatialLength和SegmentCount两个属性，以及地图属性中的SliderMultiplier固定值，以及当前的currentSliderSpeedPercent和currentBeatLength共同决定：

```C#
    slider.VirtualEndTime = (int)Math.Floor(slider.SpatialLength * currentBeatLength * slider.SegmentCount * 0.01 / (beatmap.SliderMultiplier / currentSliderSpeedPercent) + slider.StartTime);
```

值得注意的是，currentSliderSpeedPercent和currentBeatLength指的是**滑条起始时间时的对应数值**。也就是说，在滑条滑动过程中出现的任何TimingPoints对滑条的长度不会再有任何影响。

另外补充说明一点，上述代码在osu源码中有一段注释：we call it virtual,because in some cases the "endtime" != true EndTime，但没有说明原因。问了一个以前写过osu外挂的老司机，老司机说这个公式会在某些特定情况下不成立，但也想不起来是什么情况下了，并且建议先暂且当它成立。所以说，上面那个公式可能有潜在的问题，但在正常情况下它应该还是对的。

## Reconstruction Of Beats And Bars

有了上述信息之后非常容易重构出这首歌的拍位和小节线位置，按照如下准则：

* 从前往后扫描满足BeatLength > 0的TimingPoints（BeatLength < 0的那些对节拍没有影响）；
* 当前TimingPoint的Offset到下一TimingPoint的Offset（或无穷远处）是该TimingPoint的作用域；
* 在该TimingPoint的作用域上，每隔BeatLength毫秒插入一个Beat；
* 从当前TimingPoint的起始Beat开始的第i个Beat，如果满足i>=0，i%TimeSignature==0，那么这个Beat是一个Bar Start（小节线）；
* 在变速曲中，如果两个Beat距离过近，仅保留后面那个。

但是要注意，这种方法存在如下的问题：
* Bar Start的标注可能是错的，即使对于Ranked曲子来说；
* TimeSignature或者BeatDivisor可能是错的，即使对于Ranked曲子来说；
* 由于变速曲频繁出现TimingPoint信息，因此可能会有大量多余的Beat位点被生成，需要人工检查和清除。（例如：[Apocalyptica - Hall of the Mountain King](https://osu.ppy.sh/s/340399)）


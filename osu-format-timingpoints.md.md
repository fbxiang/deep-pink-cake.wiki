Title         : Welcome
Author        : You
Logo          : True

[TITLE]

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

    Offset,BeatLength,TimeSignature,SampleSet,CustomSamples,Volumn,TimingChange,EffectFlag

但是有的谱面（特别是很久以前的那种）可能会缺失这些项的一些后缀，但至少保留前两个项。比如，以下格式都是合法的TimingPoint：

    Offset,BeatLength
    Offset,BeatLength,TimeSignature,SampleSet,CustomSamples


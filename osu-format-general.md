# General, Editor, Metadata, Difficulty Sections

有一些很有用的属性，罗列如下：

| 键               | 类型 | 功能                                                                               |
| :----------------|:-------| :----------------------------------------------------------------------------------|
| AudioFilename    | string | 不解释                                                                             |
| Mode             | enum   | 0: std; 1: takio; 2: ctb; 3: maina                                                 |
| BeatDivisor      | int    | 1-9之间的整数，缺省值为4，表示节拍数（Metre Number）                               |
| Title            | string | 不解释                                                                             |
| Version          | string | 难度标记                                                                           |
| BeatmapID        | int    | 当前osu文件在官网上的id。不保证正确，并且不保证在osu文件中有这个值。               |
| BeatmapSetID     | int    | 这个mapset在官网上的id。不保证正确，并且不保证在osu文件中有这个值。                |
| SliderTickRate   | float  | 描述SliderTick出现的频率。它决定了小圈圈在Slider中出现的频率，但不影响Slider本身的时间长度或滑动速度。 |
| SliderMultiplier | float  | 描述Slider的相对速度变化。详细功能见[TimingPoints页面](osu-format-timingpoints)         |

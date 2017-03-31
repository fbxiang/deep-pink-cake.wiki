# Osu File Format
关于Osu文件格式的Wiki总页面，每个子模块的功能分别在不同的页面中查看。

## overall
Osu文件的格式为类ini格式，由多个Section（被方括号包围）以及每个Section中的键值对构成。
键值对缺失时，键所对应的值由缺省值决定。

## General, Editor, Metadata, Difficulty Sections
这几个Sections定义了谱面文件的一些参数。[Wiki页面](osu_format_general.md)

## Events Section
描述谱面背景变化。并不是很重要。[Wiki页面](osu_format_events.md)

## TimingPoints Section
描述谱面节奏变化信息，以及规定滑条速度变化。[Wiki页面](osu_format_timingpoints.md)

## Colours Section
定义粉饼或者其他物件的颜色常量。[Wiki页面](osu_format_colours.md)

## HitObjects Section
描述谱面中所有的游戏物体（粉饼，滑条，转盘，其他模式的物件等）。[Wiki页面](osu_format_hitobjects.md)
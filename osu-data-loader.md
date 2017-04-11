# OSU Data Loader
This module loads osu data as human readable python objects

## data structures
```
HitObject
{
x: int,
y: int,
type: int,
time: int,
sound: int,
[curve_type: char(string of length 1),
segment_count: int,
spatial_length: int/float]
}
```

`HitObject.x` - x coordinate of the pink cake

`HitObject.y` - y coordinate of the pink cake

`HitObject.type` - cake/slider/spinner/etc.

`HitObject.time` - start time of the pink cake

`HitObject.curve_type` - curve algorithm type.
 
`HitObject.segment_count` - number of slidings back and forth

`HitObject.spatial_length` - length of something that I don't know

More details please [read this wiki](osu-format-hitobjects)

## functions
`osu.load_hit_objects` - load the osu hit objects in the format `[HitObject]`
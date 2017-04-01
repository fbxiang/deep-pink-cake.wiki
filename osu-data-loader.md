# OSU Data Loader
This module loads osu data as human readable python objects

## data structures
`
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
`

## functions
`osu-load_hit_objects` - load the osu hit objects in the format `[HitObject]`
#Sound Slot
Possible Structure
```
{
"midi_note": 60,
"uiname":"C4",
"sources":
[
"x60a.mp3",
"x60b.mp3"
],
"round_robin":1,
"volume": 1.0,
"pan": 0,

"color_even":"EECC44",
"color_odd":"DDAA44",
"edge_even":2,
"edge_odd": 2,

"image":"C60.png",
"image_type":"rgba",

"quad":[0.23,0.1, 0.86,0.15, 0.86,0.63, 0.13,0.71]
}
```

- midi_note: also used for octave determination
- uiname: display name if using names.
- sources: [ list of audio files to round robin ]
- round_robin:
- - 0: just use the first one
- - 1: serial round robin (0 1 0 1 ...)
- - 2: scramble round robin (1 0 0 1 0 1) random choice among the so far unchosen
- - 3: random, anything can follow anything
- volume: 0.0:1.0 can be a quieter version all the time
- pan: -1.0:1.0  left:right
- image: name of an image as an icon
- image_type: a set of space delimited values"
- - "rgba": rgba (png, gif) full color image
- - "rgb": rgb image, no transparency
- - "rgbea": rgb image, a is color of the corners if they match
- - "template": use slot colors with alpha
-  **color and edge data** :
- - "color_even", "color_odd": main colors
- - "edge_even", "edge_odd": edge widths
- - "padding": 0.0:1.0 padding ratio
- **geometry**:
- - "quad": [ZO,ZO, ZO,ZO, ZO,ZO, ZO,ZO] 
- - _drawn in that order. Internally, outer and inner bound boxes are computed._

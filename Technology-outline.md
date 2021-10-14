The AUMI engine itself is:

- a standard for setups [ json] [[Setups object]]
- standards for instruments [[Instruments object]]
- - AUMI Sings-like attack - sustain (loop/grain) - release
- - possible round robining of them
- - compatible with .sfz, might use "all attack" , or "all release" to play one shots
- standards for "layout" [[layout object]]
- - layout is a collection of quads registered with the instrument
- - - a quad has its coordinates, state colors and/or state images, associated sound (but not sample),
 quad code that defines behavior * hard to know if this data should be static or in a configuration script *
- - presets layout quads in that collection, 
- a protocol for trackers. Trackers generate tracker events from cursors and their interaction with quads
 quads can overlay other quads.
- - on screen quads that transmits OSC events like:
- - - entered with speed
- - - exited with speed
- - - inside at ZO uv coordinate [continuous?] 
- - - defined gesture inside quad: uses logic from mouse gesture tracking
- - - - dwell
- - - - Horiz Zig RLR or LRL
- - - - Vert Zag TBT or BTB
- - - - V/H run and stop
- - - - circle
- - - - shake (fast multiple zig-zags) < good for undo
- - - - combos of those
- - - quad code like AUMI Sings was supposed to have
- - - - declares color and image options including state feedback
- - - - declares sound resources
- - - - direct events to the sound engine
- - - - direct events to the control engine

## Sound Engine
- receives events
- - enter event puts a sound in start state
- maintains a list of playing sounds so they can be removed, transposed or otherwise modulated
- runs sounds, MIDI, MPE (?), OSC(?)

## Control Engine
- selector Wizard 
- selector for Instruments
- selector for Layouts
- selector for Trackers
- selector for Timing
- selector for Setups
- selector for Session Control


***
Wiki Links:
[[Technology Philosophy]]

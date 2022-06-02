# Tracker Technology

There are some trackers out there, not much better than my color tracker.
Obviously we want a motion tracker as well, and a purely touch tracker.
Future trackers will include ML recognition like faces and I hope a configurable tracker for gestures. Gestures may not involve motion at first. There may also be a fiducial tracker.

Each tracker takes in a frame from the Camera and returns a list of coherently tracked objects.
the metadata will describe 

- which tracker 
- how many tracked objects
- debugging frame with tracking points, colored areas, labels, and more.

for each tracked object:
- ID (may be different from iota. This is to correlate objects that may disappear) most easy with fiducials, but also for multi faces or multi colors.
- zo XY if possible. Motion tracker will infer this
- relative motion from the last spot (more natural with motion tracker
- angle, size, motion velocity, size velocity
- confidence level?


Each tracker will need specialized parameters, which can change between tracks. This will meed to be sent in a message.

- motion needs number of points, closeness, and sensitivity
- color tracker needs the list of rgb4s of tracked colors, possible parms for cleaning up the image or color fuzziness
- fiducial may need to limit which fiducials to detect
- face may limit number faces (?)
- face might go the other way and recognized faces and assign them IDs
- gesture detect  needs to produce ids and pseudo coordinates. there is no "motion" , but there may be proportions of confidence and the ability to create a pseudo coordinate derived from the coordinate.

Some trackers need a configuration phase (color, gesture, face rec) which is different from realtime processing parameters. 
These configurations should be maintained in a database like the color tracker does. The database needs full CRUD support and may be hosted in the cloud (?) or just locally in the cache. Tracker Configs should be able to be shared and imported/exported.

---
Technology links:

- [Tensorflow in JS](https://www.tensorflow.org/js/tutorials)
- [Optical Flow in JS](https://vaibhaw-vipul.medium.com/tracking-motion-without-neural-networks-6370445e0b27)
- [Face tracking JS](https://justadudewhohacks.github.io/face-api.js/docs/index.html)
- [JS image tools](http://camanjs.com/)
- [Brain.js](https://github.com/BrainJS/brain.js)


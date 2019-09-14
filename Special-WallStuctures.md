These are special Structures hardcoded in the program, which allow cooler and more creative stuff. To use them, use

 `/bw $name -- specialOptions -- $scale $repeatCount ...`

Example: `/bw helix -- 2 1.0 --`
creates a helix with 2 spirals and a radius of 1.0

### Helix
* count= 1, //how many spirals
* radius= 1.9, //how big
* fineTuning = 10, //how many walls
* startRotation = 0.0, //startRotation offset
* rotationCount= 1.0, //how many rotations
* heightOffset= 2.0, //height of the center
* speedChange = 1.0, //speedchange, speed up or slowDown the closer to 0 the more it slows down, the higher the faster it speeds up
* wallDuration = null, //the default duration, overrides the given
* reverse = false //if its reversed

### Stairway
* amount = 4 // how many walls
* start = 0 //start height
* end = 4 //end height

### CyanLine
* degree = 0.0 //degree in dgr
* length = 1.0 //length of the wall to be added on each size
* x=0.0 //x-position of the center
* y=2.0 //y-position of the center
* amount= ? // the amount of walls to be added. Leave empty to automaticly detect a good value

### Line
Draws a Line between 2 points
* x1
* x2
* y1
* y2
* z1=0 //z achse: 1 = 1 beat
* z2=0
* duration=? //overrides the default duration of each wall, leave open for clean line (mostly used for fast Walls)

## more stuff, most is self explaining
* Text -- text -- //prints the text

* RandomNoise -- Intesity -- 

* BroadRandomNoise -- Intesity --

* RandomBlocks -- duration --

* RandomFastBlocks -- duration --

* RandomLines -- amount intensity --

* RandomSideLines -- amount intensity --

* RandomBox -- duration --

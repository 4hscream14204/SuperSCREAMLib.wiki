The Slides class allows you to easily control your robot's slides. It has the option for single or dual motors, and the use of a limit switch.

To tell your slides to go to a position, it will look something like this:

`slides.goToPosition(14204);`

To get a position, you'll need to use the getPosition() method to get the encoder ticks from the slides.
The Slides class allows you to easily control your robot's slides. It has the option for single or dual motors, and the use of a limit switch.

## Creating a Slides object

To create a slides object, there are a few different options. The Slide class requires at least one motor of type DcMotorEx.
```
   slides = new Slides(dcMotorEx_L);
   slides = new Slides(dcMotorEx_L, dcMotorEx_R);
   slides = new Slides(dcMotorEx_L, Slides.LimitSwitchUsage.YES_TRUE_WHEN_PRESSED, digitalChannel);
   slides = new Slides(dcMotorEx_L, dcMotorEx_R, Slides.LimitSwitchUsage.YES_FALSE_WHEN_PRESSED, digitalChannel);
```

The first two options allow you to not use a limit switch. However, we highly recommend using one because it will make your slides far more accurate when resetting.

## Go to Position

To tell your slides to go to a position, it will look something like this:

`slides.goToPosition(14204);`

## Get Position

To get a position, you'll need to use the getPosition() method to get the encoder ticks from the slides.

## Are My Slides Home?

To check if the slides are in the home position,
`slides.areSlidesHome();`
This will return a boolean telling you if the slides are home. This allows you to:

## Reset the Slides position

To reset the position of the slides, you can use this:
`slides.reset();`

To do this automatically, you can use this Trigger.

```
new Trigger(()->slides.areSlidesHome())
     .whenActive(()->CommandScheduler.getInstance.schedule(new InstantCommand(()->slides.reset())));
```
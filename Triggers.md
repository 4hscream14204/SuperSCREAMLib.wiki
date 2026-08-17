## Why use Triggers?

Triggers are a helpful tool for automation. They allow the robot to automatically do something when a condition has been met or not been met.

## Example Use

```
new Trigger(()->slides.areSlidesHome())
     .whenActive(()->CommandScheduler.getInstance().schedule(new InstantCommand(()->slides.reset())));
```
When the `areSlidesHome()` method returns true, the Trigger will schedule the command to reset the position of the slides.

## Types of Triggers

There a couple different ways you can use a trigger. They are:

### whenActive

This is the most common form of Trigger. It will run once when the condition returns true.

### whenInactive

This runs once when the condition returns false.

### whileActiveContinuous

This runs multiple times when the condition is true.

### whileInactiveContinuous

This runs multiple times when the condition is false.

### toggleWhenActive

This will toggle between two different commands given when the condition changes from false to true.
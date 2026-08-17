# GamepadEx

`GamepadEx` is a class that allows an easier combination of commands and a gamepad. To create an object of GamepadEx, follow these steps:

1. Create an object:
`GamepadEx gamepad`

2. Initialize the object:
`gamepad = new GamepadEx(gamepad1);`

This will allow the GamepadEx object to read the button values from gamepad1.

## Using with Commands

To use a button with a command, we will add something into our init() method in our OpMode. It will look something like this:
```
gamepad.getGamepadButton(GamepadKeys.Button.START)
     .whenPressed(()->CommandScheduler.getInstance().schedule(new ToggleAlliance()));
```

In this case, `new ToggleAlliance()` is a command. We schedule it using the CommandScheduler and tie it to the start button.

Another example:
```
gamepad.getGamepadButton(GamepadKeys.Button.START)
     .whenPressed(()->CommandScheduler.getInstance().schedule(new InstantCommand(()->slides.goToPosition(14204)));
```

In this case, `new InstantCommand(()->slides.goToPosition(14204))` is not a specific command group, so we create a new InstantCommand with the method we want to run inside.

## Reading the Gamepad

To read the button states from GamepadEx, add `<Your GamepadEx Object Here>.readButtons()` to your loop method.

## Gamepad Buttons

All of the standard gamepad buttons are in the GamepadEx class. For quality of life, we have added the PlayStation shape buttons (X, •, ▲, and ■) as options that work exactly the same as A, B, X, and Y.
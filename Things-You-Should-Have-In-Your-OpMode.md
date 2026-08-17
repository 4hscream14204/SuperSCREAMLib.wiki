# What Should I Have in My OpMode?

## CommandScheduler
If you are using any commands at all, you need one important line of code in your loop method.

`CommandScheduler.getInstance().run;`

This will actually run the commands you are scheduling. Without this, your commands will sit waiting and eager with excitement to be ran.

## GamepadEx
Add `<Your GamepadEx Object Here>.readButtons();` to your loop method. This allows GamepadEx to get button readings from the standard OpMode gamepads.

Also make sure to initialize your GamepadEx object.
`<Your GamepadEx Object Here> = new GamepadEx(gamepad1);`
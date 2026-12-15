## joystick module

|Name | Parameters | Purpose |
|-----|------------|---------|
|[isPresent](joystick.isPresent) |**joystick**=0 |Check if a joystick or gamepad is connected at the given index (0-7) |
|[name](joystick.name) |**joystick**=0 |Get the name of the given joystick, as the system (or browser) reports it; empty if none is connected |
|[axisCount](joystick.axisCount) |**joystick**=0 |Get the number of axes the given joystick reports (0 if none is connected) |
|[buttonCount](joystick.buttonCount) |**joystick**=0 |Get the number of buttons the given joystick reports (0 if none is connected) |
|[axis](joystick.axis) |**joystick**=0, **axis**=0 |Get the value of one axis of the given joystick, -1 to 1, by its raw index (0 if there is no such axis).  Analog triggers are axes too, usually resting at -1, and so is each D-pad (hat), as an x, y pair of -1, 0 or 1 (up is -1).  Axis order is the platform's, and can differ between desktop and each browser for the same device. |
|[buttonDown](joystick.buttonDown) |**joystick**=0, **button**=0 |Check if a button of the given joystick is being held down, by its raw index |
|[buttonPressed](joystick.buttonPressed) |**joystick**=0, **button**=0 |Check if a button of the given joystick was pressed since the previous frame |
|[buttonReleased](joystick.buttonReleased) |**joystick**=0, **button**=0 |Check if a button of the given joystick was released since the previous frame |


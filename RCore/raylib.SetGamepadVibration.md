Set gamepad vibration: motor strengths (0 to 1) for the given duration in seconds

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|gamepad | 0 | |
|leftMotor | 0.0 | |
|rightMotor | 0.0 | |
|duration | 0.0 | |

## Return value

None.

## Notes

## Example

```miniscript
// Vibrate gamepad 0 at full intensity for 0.5 seconds
raylib.SetGamepadVibration 0, 1.0, 1.0, 0.5
```

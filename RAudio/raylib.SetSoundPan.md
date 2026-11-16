Set pan for a sound (-1.0 left, 0.0 center, 1.0 right)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sound |  | |
|pan | 0.0 | |

## Return value

None.

## Notes

## Example

SetSoundPan controls how loud the sound plays in the left speaker versus the right.  The `pan` parameter ranges from -1.0 (full left) to 1.0 (full right).  A value of 0.0 means balanced (center).

(Note that this changed in November 2025; before that, the sign ranged from 0=right to 1=left.  So be careful when working from older code examples.)

```miniscript
raylib.InitAudioDevice
sound = raylib.LoadSound("resources/beep.wav")
raylib.SetSoundPan sound, -1  // pan fully left
raylib.PlaySound sound
raylib.UnloadSound sound
raylib.CloseAudioDevice
```

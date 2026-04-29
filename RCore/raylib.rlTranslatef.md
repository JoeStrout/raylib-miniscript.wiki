Multiply the current matrix by a translation matrix

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|x | 0 | |
|y | 0 | |
|z | 0 | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.rlPushMatrix
raylib.rlTranslatef 100, 50, 0
// draw object offset by (100, 50)
raylib.rlPopMatrix
```

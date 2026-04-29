Choose the current matrix to be transformed

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|mode |  | |

## Return value

None.

## Notes

## Example

```miniscript
raylib.rlMatrixMode 0x1701  // RL_PROJECTION
raylib.rlLoadIdentity
raylib.rlOrtho 0, 800, 600, 0, -1, 1
raylib.rlMatrixMode 0x1700  // RL_MODELVIEW
```

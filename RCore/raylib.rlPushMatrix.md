Push the current matrix into RLGL.State.stack

## Parameters

None.

## Return value

None.

## Notes

## Example

```miniscript
raylib.rlPushMatrix
raylib.rlTranslatef 50, 50, 0
raylib.rlScalef 2, 2, 1
// draw scaled/translated object
raylib.rlPopMatrix
```

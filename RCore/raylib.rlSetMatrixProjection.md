Set a custom projection matrix (replaces internal projection matrix)

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|proj |  | |

## Return value

None.

## Notes

## Example

```miniscript
savedProj = raylib.rlGetMatrixProjection()
// modify projection...
raylib.rlSetMatrixProjection savedProj  // restore
```

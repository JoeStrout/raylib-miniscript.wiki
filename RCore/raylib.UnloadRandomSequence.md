Does nothing; LoadRandomSequence returns an ordinary list, which needs no unloading

## Parameters

|Parameter | Default Value | Note |
|-----|------------|---------|
|sequence | null | |

## Return value

None.

## Notes

## Example

```miniscript
seq = raylib.LoadRandomSequence(10, 1, 100)
print seq
raylib.UnloadRandomSequence seq
```
